# MinIO Object Storage Architecture

MinIO S3-compatible object storage for the e-commerce platform.

## Overview

```yaml
service: minio
type: S3-compatible object storage
version: RELEASE.2024
deployment: Distributed mode (4+ nodes)
ports:
  api: 9000
  console: 9001

purpose: Enterprise-grade object storage for files, images, and reports
```

## Architecture Diagram

```mermaid
graph TB
    subgraph "Client Services"
        PRODUCT[Product Service<br/>Images & Media]
        ADMIN[Admin Service<br/>File Uploads]
        REPORTING[Reporting Service<br/>Generated Reports]
        USER[User Service<br/>Avatars]
    end
    
    subgraph "MinIO Cluster - Distributed Mode"
        MINIO_LB[MinIO LoadBalancer<br/>Port 9000]
        
        subgraph "MinIO Node 1"
            MINIO_1[MinIO Server 1]
            DISK_1_1[Disk 1: 1TB]
            DISK_1_2[Disk 2: 1TB]
        end
        
        subgraph "MinIO Node 2"
            MINIO_2[MinIO Server 2]
            DISK_2_1[Disk 1: 1TB]
            DISK_2_2[Disk 2: 1TB]
        end
        
        subgraph "MinIO Node 3"
            MINIO_3[MinIO Server 3]
            DISK_3_1[Disk 1: 1TB]
            DISK_3_2[Disk 2: 1TB]
        end
        
        subgraph "MinIO Node 4"
            MINIO_4[MinIO Server 4]
            DISK_4_1[Disk 1: 1TB]
            DISK_4_2[Disk 2: 1TB]
        end
        
        MINIO_1 --> DISK_1_1
        MINIO_1 --> DISK_1_2
        MINIO_2 --> DISK_2_1
        MINIO_2 --> DISK_2_2
        MINIO_3 --> DISK_3_1
        MINIO_3 --> DISK_3_2
        MINIO_4 --> DISK_4_1
        MINIO_4 --> DISK_4_2
    end
    
    subgraph "CDN & Caching"
        CLOUDFLARE[Cloudflare CDN<br/>Public Assets]
        REDIS[Redis Cache<br/>Metadata]
    end
    
    subgraph "Event Processing"
        KAFKA[Apache Kafka]
        FLINK[Apache Flink<br/>Event Processing]
    end
    
    PRODUCT --> MINIO_LB
    ADMIN --> MINIO_LB
    REPORTING --> MINIO_LB
    USER --> MINIO_LB
    
    MINIO_LB --> MINIO_1
    MINIO_LB --> MINIO_2
    MINIO_LB --> MINIO_3
    MINIO_LB --> MINIO_4
    
    MINIO_LB -.->|Public Read| CLOUDFLARE
    MINIO_LB -.->|Metadata| REDIS
    MINIO_1 -.->|Events| KAFKA
    KAFKA --> FLINK
```

## Bucket Configuration

```yaml
buckets:
  product-images:
    purpose: Product photos and media
    access: public-read
    versioning: enabled
    lifecycle:
      expiration: never
      transition_to_glacier: 365 days
    cdn: cloudflare
    max_file_size: 10MB
    allowed_types:
      - image/jpeg
      - image/png
      - image/webp
      - video/mp4
    
  user-uploads:
    purpose: User profile pictures and documents
    access: private
    versioning: enabled
    encryption: AES-256-SSE
    lifecycle:
      expiration: 730 days
    max_file_size: 5MB
    allowed_types:
      - image/jpeg
      - image/png
      - application/pdf
    
  reports:
    purpose: Generated business reports
    access: private
    versioning: disabled
    encryption: AES-256-SSE
    lifecycle:
      expiration: 90 days
    max_file_size: 100MB
    allowed_types:
      - application/pdf
      - application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
      - text/csv
    
  backups:
    purpose: Database and system backups
    access: private
    versioning: enabled
    encryption: AES-256-SSE
    lifecycle:
      expiration: 30 days
      transition_to_cold_storage: 7 days
    replication:
      enabled: true
      target: s3://backup-region/
    compression: enabled
    
  static-assets:
    purpose: Frontend static assets (CSS, JS, fonts)
    access: public-read
    versioning: enabled
    cdn: cloudflare
    lifecycle:
      expiration: never
    caching:
      max_age: 31536000  # 1 year
```

## MinIO Configuration

### Distributed Setup

```yaml
# minio-distributed.yaml
apiVersion: v1
kind: Service
metadata:
  name: minio
  namespace: databases
spec:
  clusterIP: None  # Headless service
  ports:
    - port: 9000
      name: api
    - port: 9001
      name: console
  selector:
    app: minio
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: minio
  namespace: databases
spec:
  serviceName: minio
  replicas: 4
  selector:
    matchLabels:
      app: minio
  template:
    metadata:
      labels:
        app: minio
    spec:
      containers:
      - name: minio
        image: minio/minio:RELEASE.2024-01-01T16-36-33Z
        args:
        - server
        - --console-address
        - ":9001"
        - http://minio-{0...3}.minio.databases.svc.cluster.local/data{1...2}
        env:
        - name: MINIO_ROOT_USER
          valueFrom:
            secretKeyRef:
              name: minio-secret
              key: root-user
        - name: MINIO_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: minio-secret
              key: root-password
        - name: MINIO_PROMETHEUS_AUTH_TYPE
          value: "public"
        - name: MINIO_NOTIFY_KAFKA_ENABLE
          value: "on"
        - name: MINIO_NOTIFY_KAFKA_BROKERS
          value: "kafka:9092"
        - name: MINIO_NOTIFY_KAFKA_TOPIC
          value: "minio-events"
        ports:
        - containerPort: 9000
          name: api
        - containerPort: 9001
          name: console
        volumeMounts:
        - name: data1
          mountPath: /data1
        - name: data2
          mountPath: /data2
        livenessProbe:
          httpGet:
            path: /minio/health/live
            port: 9000
          initialDelaySeconds: 120
          periodSeconds: 20
        readinessProbe:
          httpGet:
            path: /minio/health/ready
            port: 9000
          initialDelaySeconds: 60
          periodSeconds: 10
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
  volumeClaimTemplates:
  - metadata:
      name: data1
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 1Ti
  - metadata:
      name: data2
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 1Ti
---
apiVersion: v1
kind: Service
metadata:
  name: minio-api
  namespace: databases
spec:
  type: LoadBalancer
  ports:
    - port: 9000
      targetPort: 9000
      name: api
  selector:
    app: minio
---
apiVersion: v1
kind: Service
metadata:
  name: minio-console
  namespace: databases
spec:
  type: LoadBalancer
  ports:
    - port: 9001
      targetPort: 9001
      name: console
  selector:
    app: minio
```

### Secret Configuration

```yaml
# minio-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-secret
  namespace: databases
type: Opaque
stringData:
  root-user: admin
  root-password: <STRONG_PASSWORD>
```

## Bucket Initialization

```python
# scripts/init_minio_buckets.py
from minio import Minio
from minio.error import S3Error
from minio.lifecycleconfig import LifecycleConfig, Rule, Expiration
import json

def init_minio():
    """Initialize MinIO buckets and policies"""
    
    client = Minio(
        "minio-api:9000",
        access_key="admin",
        secret_key="<STRONG_PASSWORD>",
        secure=False
    )
    
    # Bucket configurations
    buckets = [
        {
            'name': 'product-images',
            'public': True,
            'versioning': True,
            'lifecycle_days': None
        },
        {
            'name': 'user-uploads',
            'public': False,
            'versioning': True,
            'lifecycle_days': 730
        },
        {
            'name': 'reports',
            'public': False,
            'versioning': False,
            'lifecycle_days': 90
        },
        {
            'name': 'backups',
            'public': False,
            'versioning': True,
            'lifecycle_days': 30
        },
        {
            'name': 'static-assets',
            'public': True,
            'versioning': True,
            'lifecycle_days': None
        }
    ]
    
    for bucket_config in buckets:
        bucket_name = bucket_config['name']
        
        # Create bucket
        try:
            if not client.bucket_exists(bucket_name):
                client.make_bucket(bucket_name)
                print(f"Created bucket: {bucket_name}")
            
            # Enable versioning
            if bucket_config['versioning']:
                client.set_bucket_versioning(bucket_name, {'Status': 'Enabled'})
                print(f"Enabled versioning for: {bucket_name}")
            
            # Set public policy
            if bucket_config['public']:
                policy = {
                    "Version": "2012-10-17",
                    "Statement": [
                        {
                            "Effect": "Allow",
                            "Principal": {"AWS": "*"},
                            "Action": ["s3:GetObject"],
                            "Resource": [f"arn:aws:s3:::{bucket_name}/*"]
                        }
                    ]
                }
                client.set_bucket_policy(bucket_name, json.dumps(policy))
                print(f"Set public policy for: {bucket_name}")
            
            # Set lifecycle
            if bucket_config['lifecycle_days']:
                lifecycle_config = LifecycleConfig(
                    [
                        Rule(
                            rule_id=f"expire-{bucket_config['lifecycle_days']}",
                            expiration=Expiration(days=bucket_config['lifecycle_days']),
                            status='Enabled'
                        )
                    ]
                )
                client.set_bucket_lifecycle(bucket_name, lifecycle_config)
                print(f"Set lifecycle for: {bucket_name}")
                
        except S3Error as e:
            print(f"Error with bucket {bucket_name}: {e}")

if __name__ == '__main__':
    init_minio()
```

## SDK Integration Examples

### Go Client

```go
// services/minio_service.go
package services

import (
    "context"
    "github.com/minio/minio-go/v7"
    "github.com/minio/minio-go/v7/pkg/credentials"
    "io"
)

type MinIOService struct {
    client *minio.Client
}

func NewMinIOService(endpoint, accessKey, secretKey string) (*MinIOService, error) {
    client, err := minio.New(endpoint, &minio.Options{
        Creds:  credentials.NewStaticV4(accessKey, secretKey, ""),
        Secure: false,
    })
    if err != nil {
        return nil, err
    }
    
    return &MinIOService{client: client}, nil
}

func (s *MinIOService) UploadProductImage(ctx context.Context, filename string, data io.Reader, size int64) (string, error) {
    bucket := "product-images"
    
    // Upload file
    _, err := s.client.PutObject(ctx, bucket, filename, data, size, minio.PutObjectOptions{
        ContentType: "image/jpeg",
    })
    if err != nil {
        return "", err
    }
    
    // Generate presigned URL (valid for 7 days)
    url, err := s.client.PresignedGetObject(ctx, bucket, filename, 7*24*time.Hour, nil)
    if err != nil {
        return "", err
    }
    
    return url.String(), nil
}
```

### PHP Laravel Client

```php
// app/Services/MinIOService.php
namespace App\Services;

use Aws\S3\S3Client;
use Illuminate\Http\UploadedFile;

class MinIOService
{
    private S3Client $client;
    
    public function __construct()
    {
        $this->client = new S3Client([
            'version' => 'latest',
            'region' => 'us-east-1',
            'endpoint' => 'http://minio-api:9000',
            'use_path_style_endpoint' => true,
            'credentials' => [
                'key' => config('minio.access_key'),
                'secret' => config('minio.secret_key'),
            ],
        ]);
    }
    
    public function uploadUserFile(UploadedFile $file, string $userId): string
    {
        $bucket = 'user-uploads';
        $key = "users/{$userId}/" . $file->hashName();
        
        $result = $this->client->putObject([
            'Bucket' => $bucket,
            'Key' => $key,
            'Body' => fopen($file->getRealPath(), 'r'),
            'ContentType' => $file->getMimeType(),
            'ServerSideEncryption' => 'AES256',
        ]);
        
        return $result['ObjectURL'];
    }
    
    public function getPresignedUrl(string $bucket, string $key, int $expiresIn = 3600): string
    {
        $cmd = $this->client->getCommand('GetObject', [
            'Bucket' => $bucket,
            'Key' => $key,
        ]);
        
        $request = $this->client->createPresignedRequest($cmd, "+{$expiresIn} seconds");
        
        return (string) $request->getUri();
    }
}
```

### Python Client

```python
# app/services/minio_service.py
from minio import Minio
from minio.error import S3Error
from datetime import timedelta
import logging

logger = logging.getLogger(__name__)

class MinIOService:
    def __init__(self, endpoint: str, access_key: str, secret_key: str):
        self.client = Minio(
            endpoint=endpoint,
            access_key=access_key,
            secret_key=secret_key,
            secure=False
        )
    
    def upload_report(
        self,
        object_name: str,
        data: bytes,
        content_type: str
    ) -> str:
        """Upload report to MinIO"""
        bucket = 'reports'
        
        try:
            from io import BytesIO
            
            self.client.put_object(
                bucket_name=bucket,
                object_name=object_name,
                data=BytesIO(data),
                length=len(data),
                content_type=content_type,
                metadata={
                    'x-amz-server-side-encryption': 'AES256'
                }
            )
            
            # Generate presigned URL
            url = self.client.presigned_get_object(
                bucket_name=bucket,
                object_name=object_name,
                expires=timedelta(days=7)
            )
            
            logger.info(f"Report uploaded: {object_name}")
            return url
            
        except S3Error as e:
            logger.error(f"Upload failed: {e}")
            raise
```

### Node.js Client

```javascript
// services/minioService.js
const Minio = require('minio');

class MinIOService {
  constructor() {
    this.client = new Minio.Client({
      endPoint: 'minio-api',
      port: 9000,
      useSSL: false,
      accessKey: process.env.MINIO_ACCESS_KEY,
      secretKey: process.env.MINIO_SECRET_KEY,
    });
  }

  async uploadProductImage(filename, buffer, contentType) {
    const bucket = 'product-images';
    
    try {
      await this.client.putObject(
        bucket,
        filename,
        buffer,
        buffer.length,
        {
          'Content-Type': contentType,
          'Cache-Control': 'public, max-age=31536000',
        }
      );
      
      // Generate public URL
      const url = `http://cdn.example.com/${bucket}/${filename}`;
      
      return url;
    } catch (error) {
      console.error('Upload failed:', error);
      throw error;
    }
  }

  async getPresignedUrl(bucket, objectName, expirySeconds = 3600) {
    try {
      const url = await this.client.presignedGetObject(
        bucket,
        objectName,
        expirySeconds
      );
      return url;
    } catch (error) {
      console.error('Presigned URL generation failed:', error);
      throw error;
    }
  }
}

module.exports = MinIOService;
```

## Event Notifications to Kafka

```yaml
# MinIO event notifications configuration
notify_kafka:
  enabled: true
  brokers:
    - kafka:9092
  topic: minio-events
  events:
    - s3:ObjectCreated:Put
    - s3:ObjectCreated:Post
    - s3:ObjectRemoved:Delete
  
  filters:
    - bucket: product-images
      prefix: ""
      suffix: ""
    - bucket: user-uploads
      prefix: ""
      suffix: ""
    - bucket: reports
      prefix: ""
      suffix: ""
```

## Performance & Monitoring

```yaml
performance:
  read_throughput: 10+ GB/s
  write_throughput: 5+ GB/s
  iops: 100k+
  availability: 99.99%
  durability: 99.999999999% (11 nines)
  
  erasure_coding:
    data_blocks: 4
    parity_blocks: 2
    total_blocks: 6
    fault_tolerance: 2 nodes

monitoring:
  prometheus:
    enabled: true
    scrape_interval: 30s
  
  metrics:
    - minio_cluster_health
    - minio_disk_storage_total_bytes
    - minio_disk_storage_used_bytes
    - minio_s3_requests_total
    - minio_s3_errors_total
    - minio_network_sent_bytes_total
    - minio_network_received_bytes_total
  
  alerts:
    - disk_usage > 80%
    - node_offline
    - high_error_rate > 5%
```

## CDN Integration

```yaml
cloudflare_cdn:
  enabled: true
  buckets:
    - product-images
    - static-assets
  
  caching:
    browser_ttl: 31536000  # 1 year
    edge_ttl: 86400  # 1 day
  
  optimization:
    - image_resizing
    - auto_webp
    - compression
    - lazy_loading
  
  security:
    - hotlink_protection
    - signed_urls (for private content)
```

## Backup & Disaster Recovery

```yaml
backup_strategy:
  replication:
    enabled: true
    target: s3://aws-backup-bucket/
    schedule: "0 2 * * *"  # Daily at 2 AM
  
  versioning:
    enabled: true
    retention: 30 days
  
  snapshots:
    frequency: daily
    retention: 7 days
  
  disaster_recovery:
    rto: 4 hours
    rpo: 1 hour
    failover: automatic
```
