# LGTM Stack Observability Configuration

Complete observability setup using Grafana's LGTM stack (Loki, Grafana, Tempo, Mimir) with OpenTelemetry and Grafana Alloy.

## LGTM Stack Overview

```mermaid
graph TB
    subgraph "Application Layer"
        APP1[User Service]
        APP2[Order Service]
        APP3[Payment Service]
        APP4[Product Service]
    end

    subgraph "OpenTelemetry Layer"
        OTEL_SDK[OpenTelemetry SDK<br/>- Auto-instrumentation<br/>- Context Propagation]
        OTEL_COLLECTOR[OpenTelemetry Collector<br/>- Receive OTLP<br/>- Process<br/>- Export]
    end

    subgraph "Grafana Alloy Layer"
        ALLOY[Grafana Alloy<br/>DaemonSet<br/>- Unified Collection<br/>- Pipeline Processing<br/>- Multi-tenant Support]
    end

    subgraph "LGTM Backend"
        LOKI[(Loki<br/>Log Aggregation<br/>- Label-based indexing<br/>- Object storage)]
        MIMIR[(Mimir<br/>Metrics Storage<br/>- Prometheus compatible<br/>- Long-term storage)]
        TEMPO[(Tempo<br/>Trace Storage<br/>- Span storage<br/>- TraceQL)]
    end

    subgraph "Visualization"
        GRAFANA[Grafana<br/>Unified Dashboard<br/>- Metrics<br/>- Logs<br/>- Traces<br/>- Correlations]
    end

    subgraph "Alerting"
        ALERTMANAGER[AlertManager<br/>- Alert routing<br/>- Notifications]
        MIMIR_RULES[Mimir Ruler<br/>- Recording rules<br/>- Alert rules]
    end

    %% Data flow
    APP1 -->|OTLP gRPC| OTEL_SDK
    APP2 -->|OTLP gRPC| OTEL_SDK
    APP3 -->|OTLP gRPC| OTEL_SDK
    APP4 -->|OTLP gRPC| OTEL_SDK

    OTEL_SDK --> OTEL_COLLECTOR
    OTEL_COLLECTOR -->|OTLP| ALLOY

    ALLOY -->|Remote Write| MIMIR
    ALLOY -->|Push API| LOKI
    ALLOY -->|OTLP| TEMPO

    MIMIR --> GRAFANA
    LOKI --> GRAFANA
    TEMPO --> GRAFANA

    MIMIR_RULES --> ALERTMANAGER
    GRAFANA -.->|Alerting| ALERTMANAGER

    style ALLOY fill:#9cf,stroke:#333,stroke-width:3px
    style GRAFANA fill:#f90,stroke:#333,stroke-width:3px
    style LOKI fill:#fc9,stroke:#333,stroke-width:2px
    style MIMIR fill:#9f9,stroke:#333,stroke-width:2px
    style TEMPO fill:#f9c,stroke:#333,stroke-width:2px
```

## OpenTelemetry Configuration

### OpenTelemetry Instrumentation

```yaml
# OpenTelemetry SDK Configuration
opentelemetry:
  service_name: ${SERVICE_NAME}
  
  exporters:
    otlp:
      endpoint: grafana-alloy:4317
      protocol: grpc
      compression: gzip
      headers:
        x-tenant-id: ${TENANT_ID}
      
  traces:
    sampler:
      type: parentbased_traceidratio
      arg: 1.0  # 100% sampling in dev, 10% in prod
    
    processors:
      - batch:
          timeout: 10s
          send_batch_size: 512
      - resource:
          attributes:
            service.name: ${SERVICE_NAME}
            service.version: ${SERVICE_VERSION}
            deployment.environment: ${ENVIRONMENT}
            
  metrics:
    exporter: otlp
    interval: 15s
    readers:
      - periodic:
          interval: 15000
          timeout: 5000
          
  logs:
    exporter: otlp
    level: info
    format: json
    processors:
      - batch:
          timeout: 5s
```

### OpenTelemetry Auto-Instrumentation

```yaml
# Kubernetes CRD for auto-instrumentation
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: otel-instrumentation
  namespace: services
spec:
  exporter:
    endpoint: http://grafana-alloy.observability:4318
  
  propagators:
    - tracecontext
    - baggage
    - b3
  
  sampler:
    type: parentbased_traceidratio
    argument: "0.1"  # 10% sampling for production
  
  # Language-specific instrumentation
  go:
    image: ghcr.io/open-telemetry/opentelemetry-go-instrumentation/autoinstrumentation-go:latest
    env:
      - name: OTEL_GO_AUTO_TARGET_EXE
        value: /app/main
  
  nodejs:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:latest
    env:
      - name: OTEL_NODEJS_DEBUG
        value: "false"
  
  php:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-php:latest
    env:
      - name: OTEL_PHP_AUTOLOAD_ENABLED
        value: "true"
```

### Service Deployment with Auto-Instrumentation

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: services
spec:
  template:
    metadata:
      annotations:
        instrumentation.opentelemetry.io/inject-go: "true"
        sidecar.opentelemetry.io/inject: "true"
    spec:
      containers:
      - name: order-service
        image: order-service:latest
        env:
        - name: OTEL_SERVICE_NAME
          value: "order-service"
        - name: OTEL_EXPORTER_OTLP_ENDPOINT
          value: "http://grafana-alloy.observability:4318"
        - name: OTEL_RESOURCE_ATTRIBUTES
          value: "service.name=order-service,service.version=1.0.0,deployment.environment=production"
```

## Grafana Alloy Configuration

### Alloy DaemonSet Configuration

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: grafana-alloy
  namespace: observability
spec:
  selector:
    matchLabels:
      app: grafana-alloy
  template:
    metadata:
      labels:
        app: grafana-alloy
    spec:
      serviceAccountName: grafana-alloy
      containers:
      - name: alloy
        image: grafana/alloy:latest
        args:
        - run
        - /etc/alloy/config.alloy
        - --server.http.listen-addr=0.0.0.0:12345
        - --storage.path=/var/lib/alloy/data
        ports:
        - containerPort: 12345
          name: http-metrics
        - containerPort: 4317
          name: otlp-grpc
        - containerPort: 4318
          name: otlp-http
        volumeMounts:
        - name: config
          mountPath: /etc/alloy
        - name: data
          mountPath: /var/lib/alloy
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
      volumes:
      - name: config
        configMap:
          name: grafana-alloy-config
      - name: data
        hostPath:
          path: /var/lib/alloy
```

### Alloy Pipeline Configuration

```alloy
// Grafana Alloy Configuration

// OTLP Receiver
otelcol.receiver.otlp "default" {
  grpc {
    endpoint = "0.0.0.0:4317"
  }
  
  http {
    endpoint = "0.0.0.0:4318"
  }
  
  output {
    metrics = [otelcol.processor.batch.default.input]
    logs    = [otelcol.processor.batch.default.input]
    traces  = [otelcol.processor.batch.default.input]
  }
}

// Batch Processor
otelcol.processor.batch "default" {
  timeout = "10s"
  send_batch_size = 1024
  
  output {
    metrics = [otelcol.processor.resource.default.input]
    logs    = [otelcol.processor.resource.default.input]
    traces  = [otelcol.processor.resource.default.input]
  }
}

// Resource Processor - Add common attributes
otelcol.processor.resource "default" {
  attributes {
    insert = {
      "cluster.name" = "ecommerce-prod",
      "environment"  = "production",
    }
  }
  
  output {
    metrics = [otelcol.processor.attributes.default.input]
    logs    = [otelcol.processor.attributes.default.input]
    traces  = [otelcol.processor.attributes.default.input]
  }
}

// Attributes Processor - Filter and transform
otelcol.processor.attributes "default" {
  // Remove sensitive data
  action {
    key = "http.request.header.authorization"
    action = "delete"
  }
  
  action {
    key = "http.request.header.cookie"
    action = "delete"
  }
  
  output {
    metrics = [otelcol.exporter.prometheus.mimir.input]
    logs    = [otelcol.exporter.loki.default.input]
    traces  = [otelcol.exporter.otlp.tempo.input]
  }
}

// Metrics Export to Mimir
otelcol.exporter.prometheus "mimir" {
  forward_to = [prometheus.remote_write.mimir.receiver]
}

prometheus.remote_write "mimir" {
  endpoint {
    url = "http://mimir.observability:9009/api/v1/push"
    
    queue_config {
      capacity = 10000
      max_shards = 50
    }
    
    metadata_config {
      send_interval = "1m"
    }
  }
}

// Logs Export to Loki
otelcol.exporter.loki "default" {
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki.observability:3100/loki/api/v1/push"
    
    tenant_id = "default"
    
    batch_size = 1024
    batch_wait = "1s"
  }
  
  external_labels = {
    cluster = "ecommerce-prod",
    job     = "alloy",
  }
}

// Traces Export to Tempo
otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo.observability:4317"
    tls {
      insecure = true
    }
    
    compression = "gzip"
  }
}

// Service Graph Processor for Tempo
otelcol.processor.servicegraph "default" {
  metrics_exporter = "prometheus"
  
  output {
    traces = [otelcol.exporter.otlp.tempo.input]
  }
}

// Tail Sampling for high-volume traces
otelcol.processor.tail_sampling "default" {
  decision_wait = "10s"
  
  policy {
    name = "error-traces"
    type = "status_code"
    status_code {
      status_codes = ["ERROR"]
    }
  }
  
  policy {
    name = "slow-traces"
    type = "latency"
    latency {
      threshold_ms = 500
    }
  }
  
  policy {
    name = "random-sample"
    type = "probabilistic"
    probabilistic {
      sampling_percentage = 10
    }
  }
}
```

## LGTM Backend Configuration

### Mimir Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mimir-config
  namespace: observability
data:
  mimir.yaml: |
    target: all
    
    # Multi-tenancy
    multitenancy_enabled: true
    
    # Storage
    blocks_storage:
      backend: s3
      s3:
        endpoint: s3.amazonaws.com
        bucket_name: ecommerce-mimir-blocks
        access_key_id: ${AWS_ACCESS_KEY_ID}
        secret_access_key: ${AWS_SECRET_ACCESS_KEY}
      
      tsdb:
        dir: /data/tsdb
        retention_period: 24h
      
      bucket_store:
        sync_dir: /data/tsdb-sync
    
    # Compactor
    compactor:
      data_dir: /data/compactor
      compaction_interval: 30m
    
    # Ingester
    ingester:
      ring:
        replication_factor: 3
    
    # Query frontend
    query_frontend:
      results_cache:
        backend: redis
        redis:
          endpoint: redis.data:6379
    
    # Limits
    limits:
      ingestion_rate: 100000
      ingestion_burst_size: 200000
      max_global_series_per_user: 2000000
      max_global_series_per_metric: 0
      
    # Alertmanager
    alertmanager:
      data_dir: /data/alertmanager
      external_url: http://alertmanager.observability:9093
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mimir
  namespace: observability
spec:
  serviceName: mimir
  replicas: 3
  selector:
    matchLabels:
      app: mimir
  template:
    metadata:
      labels:
        app: mimir
    spec:
      containers:
      - name: mimir
        image: grafana/mimir:latest
        args:
        - -config.file=/etc/mimir/mimir.yaml
        - -target=all
        ports:
        - containerPort: 9009
          name: http-metrics
        - containerPort: 7946
          name: gossip
        volumeMounts:
        - name: config
          mountPath: /etc/mimir
        - name: data
          mountPath: /data
        resources:
          requests:
            cpu: 1000m
            memory: 2Gi
          limits:
            cpu: 4000m
            memory: 8Gi
      volumes:
      - name: config
        configMap:
          name: mimir-config
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: ssd
      resources:
        requests:
          storage: 100Gi
```

### Loki Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: loki-config
  namespace: observability
data:
  loki.yaml: |
    auth_enabled: true
    
    server:
      http_listen_port: 3100
      grpc_listen_port: 9096
    
    common:
      path_prefix: /loki
      storage:
        s3:
          endpoint: s3.amazonaws.com
          bucketnames: ecommerce-loki-chunks
          access_key_id: ${AWS_ACCESS_KEY_ID}
          secret_access_key: ${AWS_SECRET_ACCESS_KEY}
          s3forcepathstyle: true
      replication_factor: 3
      ring:
        kvstore:
          store: memberlist
    
    memberlist:
      join_members:
        - loki-0.loki.observability:7946
        - loki-1.loki.observability:7946
        - loki-2.loki.observability:7946
    
    schema_config:
      configs:
        - from: 2024-01-01
          store: tsdb
          object_store: s3
          schema: v12
          index:
            prefix: index_
            period: 24h
    
    ingester:
      chunk_idle_period: 30m
      chunk_block_size: 262144
      chunk_retain_period: 15m
      max_chunk_age: 2h
      lifecycler:
        ring:
          replication_factor: 3
    
    limits_config:
      retention_period: 30d
      ingestion_rate_mb: 50
      ingestion_burst_size_mb: 100
      per_stream_rate_limit: 10MB
      per_stream_rate_limit_burst: 20MB
      max_entries_limit_per_query: 10000
      max_streams_per_user: 0
      max_global_streams_per_user: 100000
    
    query_range:
      results_cache:
        cache:
          redis:
            endpoint: redis.data:6379
            expiration: 1h
    
    ruler:
      storage:
        type: s3
        s3:
          bucketnames: ecommerce-loki-ruler
      rule_path: /tmp/rules
      alertmanager_url: http://alertmanager.observability:9093
      enable_api: true
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: loki
  namespace: observability
spec:
  serviceName: loki
  replicas: 3
  selector:
    matchLabels:
      app: loki
  template:
    metadata:
      labels:
        app: loki
    spec:
      containers:
      - name: loki
        image: grafana/loki:latest
        args:
        - -config.file=/etc/loki/loki.yaml
        - -target=all
        ports:
        - containerPort: 3100
          name: http-metrics
        - containerPort: 9096
          name: grpc
        - containerPort: 7946
          name: gossip
        volumeMounts:
        - name: config
          mountPath: /etc/loki
        - name: data
          mountPath: /loki
        resources:
          requests:
            cpu: 1000m
            memory: 2Gi
          limits:
            cpu: 3000m
            memory: 6Gi
      volumes:
      - name: config
        configMap:
          name: loki-config
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: ssd
      resources:
        requests:
          storage: 200Gi
```

### Tempo Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tempo-config
  namespace: observability
data:
  tempo.yaml: |
    multitenancy_enabled: true
    
    server:
      http_listen_port: 3200
      grpc_listen_port: 9095
    
    distributor:
      receivers:
        otlp:
          protocols:
            grpc:
              endpoint: 0.0.0.0:4317
            http:
              endpoint: 0.0.0.0:4318
    
    ingester:
      max_block_duration: 10m
      lifecycler:
        ring:
          replication_factor: 3
    
    storage:
      trace:
        backend: s3
        s3:
          bucket: ecommerce-tempo-traces
          endpoint: s3.amazonaws.com
          access_key: ${AWS_ACCESS_KEY_ID}
          secret_key: ${AWS_SECRET_ACCESS_KEY}
        
        wal:
          path: /var/tempo/wal
        
        block:
          version: vParquet3
        
        cache: redis
        redis:
          endpoint: redis.data:6379
    
    querier:
      max_concurrent_queries: 20
      frontend_worker:
        frontend_address: tempo-query-frontend:9095
    
    query_frontend:
      search:
        max_duration: 744h  # 31 days
      trace_by_id:
        query_timeout: 30s
    
    compactor:
      compaction:
        block_retention: 720h  # 30 days
    
    metrics_generator:
      registry:
        external_labels:
          source: tempo
          cluster: ecommerce-prod
      storage:
        path: /var/tempo/generator/wal
        remote_write:
          - url: http://mimir.observability:9009/api/v1/push
            send_exemplars: true
      
      processor:
        service_graphs:
          enabled: true
          max_items: 10000
        span_metrics:
          enabled: true
          dimensions:
            - name: http.method
            - name: http.status_code
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: tempo
  namespace: observability
spec:
  serviceName: tempo
  replicas: 3
  selector:
    matchLabels:
      app: tempo
  template:
    metadata:
      labels:
        app: tempo
    spec:
      containers:
      - name: tempo
        image: grafana/tempo:latest
        args:
        - -config.file=/etc/tempo/tempo.yaml
        - -target=all
        ports:
        - containerPort: 3200
          name: http-metrics
        - containerPort: 4317
          name: otlp-grpc
        - containerPort: 4318
          name: otlp-http
        - containerPort: 9095
          name: grpc
        volumeMounts:
        - name: config
          mountPath: /etc/tempo
        - name: data
          mountPath: /var/tempo
        resources:
          requests:
            cpu: 1000m
            memory: 2Gi
          limits:
            cpu: 3000m
            memory: 6Gi
      volumes:
      - name: config
        configMap:
          name: tempo-config
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: ssd
      resources:
        requests:
          storage: 100Gi
```

### Grafana Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-config
  namespace: observability
data:
  grafana.ini: |
    [server]
    http_port = 3000
    
    [auth]
    disable_login_form = false
    
    [feature_toggles]
    enable = traceToMetrics traceqlEditor metricsSummary
    
    [unified_alerting]
    enabled = true
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources
  namespace: observability
data:
  datasources.yaml: |
    apiVersion: 1
    
    datasources:
      # Mimir for metrics
      - name: Mimir
        type: prometheus
        uid: mimir
        access: proxy
        url: http://mimir.observability:9009/prometheus
        isDefault: true
        jsonData:
          timeInterval: 15s
          httpMethod: POST
      
      # Loki for logs
      - name: Loki
        type: loki
        uid: loki
        access: proxy
        url: http://loki.observability:3100
        jsonData:
          maxLines: 1000
          derivedFields:
            - datasourceUid: tempo
              matcherRegex: "trace_id=(\\w+)"
              name: TraceID
              url: "$${__value.raw}"
      
      # Tempo for traces
      - name: Tempo
        type: tempo
        uid: tempo
        access: proxy
        url: http://tempo.observability:3200
        jsonData:
          tracesToLogs:
            datasourceUid: loki
            tags: ['job', 'instance', 'pod', 'namespace']
            mappedTags: [{ key: 'service.name', value: 'service' }]
            mapTagNamesEnabled: false
            spanStartTimeShift: '-1h'
            spanEndTimeShift: '1h'
            filterByTraceID: true
            filterBySpanID: false
          tracesToMetrics:
            datasourceUid: mimir
            tags: [{ key: 'service.name', value: 'service' }, { key: 'job' }]
            queries:
              - name: 'Sample query'
                query: 'sum(rate(traces_spanmetrics_latency_bucket{$__tags}[5m]))'
          serviceMap:
            datasourceUid: mimir
          nodeGraph:
            enabled: true
          search:
            hide: false
          lokiSearch:
            datasourceUid: loki
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: observability
spec:
  replicas: 2
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana
        image: grafana/grafana:latest
        ports:
        - containerPort: 3000
          name: http
        volumeMounts:
        - name: config
          mountPath: /etc/grafana
        - name: datasources
          mountPath: /etc/grafana/provisioning/datasources
        - name: storage
          mountPath: /var/lib/grafana
        env:
        - name: GF_SECURITY_ADMIN_PASSWORD
          valueFrom:
            secretKeyRef:
              name: grafana-secret
              key: admin-password
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
      volumes:
      - name: config
        configMap:
          name: grafana-config
      - name: datasources
        configMap:
          name: grafana-datasources
      - name: storage
        persistentVolumeClaim:
          claimName: grafana-storage
```

## Log Format with OpenTelemetry

### Structured JSON Logging

```json
{
  "timestamp": "2026-01-09T10:30:45.123Z",
  "level": "info",
  "message": "Order created successfully",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service": {
    "name": "order-service",
    "version": "1.0.0",
    "instance_id": "order-service-7d8f9b-xk2mz"
  },
  "resource": {
    "cluster": "ecommerce-prod",
    "namespace": "services",
    "pod": "order-service-7d8f9b-xk2mz",
    "node": "node-1"
  },
  "attributes": {
    "user_id": "user-12345",
    "order_id": "order-98765",
    "total_amount": 299.99,
    "currency": "USD",
    "payment_method": "stripe"
  },
  "http": {
    "method": "POST",
    "url": "/api/v1/orders",
    "status_code": 201,
    "request_id": "req-abc123",
    "user_agent": "Mozilla/5.0..."
  }
}
```

### Go Service Logging Example

```go
package main

import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc"
    "go.opentelemetry.io/otel/log"
    "go.opentelemetry.io/otel/sdk/log"
)

func initLogger() (*log.LoggerProvider, error) {
    exporter, err := otlploggrpc.New(context.Background(),
        otlploggrpc.WithEndpoint("grafana-alloy.observability:4317"),
        otlploggrpc.WithInsecure(),
    )
    if err != nil {
        return nil, err
    }

    provider := log.NewLoggerProvider(
        log.WithResource(resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceNameKey.String("order-service"),
            semconv.ServiceVersionKey.String("1.0.0"),
        )),
        log.WithProcessor(log.NewBatchProcessor(exporter)),
    )

    return provider, nil
}
```

## Correlation Between Metrics, Logs, and Traces

### Exemplars in Metrics

```promql
# Query with exemplars showing trace IDs
histogram_quantile(0.95, 
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)
```

### Trace to Logs Navigation

```logql
# Loki query filtered by trace_id from Tempo
{service="order-service"} |= "trace_id=4bf92f3577b34da6a3ce929d0e0e4736"
```

### Trace to Metrics Navigation

```promql
# Metrics query for specific service from trace
rate(http_requests_total{service="order-service"}[5m])
```

## Benefits of LGTM Stack

1. **Unified Observability** - Single Grafana interface for all signals
2. **Cost Effective** - Object storage backend (S3)
3. **Scalable** - Horizontally scalable components
4. **Open Standards** - OpenTelemetry compatible
5. **Correlation** - Built-in trace-to-logs, trace-to-metrics
6. **High Cardinality** - Mimir handles high cardinality metrics
7. **TraceQL** - Powerful trace querying language
8. **LogQL** - Efficient log querying like Prometheus
9. **Multi-tenancy** - Built-in support for multiple tenants
10. **Cloud Native** - Kubernetes-first design
