# Kubernetes Deployment Architecture

This diagram shows the complete Kubernetes deployment with namespaces, pods, services, and infrastructure components.

```mermaid
graph TB
    subgraph "External Traffic"
        INTERNET[Internet Users]
        ADMIN_USER[Admin Users]
    end

    subgraph "DNS & CDN"
        ROUTE53[Route53/DNS]
        CLOUDFRONT[CloudFront CDN]
    end

    subgraph "Kubernetes Cluster"
        subgraph "Ingress Namespace"
            INGRESS[Nginx Ingress Controller<br/>- SSL Termination<br/>- Path Routing]
            CERT_MANAGER[Cert Manager<br/>- Let's Encrypt<br/>- Auto SSL Renewal]
        end

        subgraph "Identity Namespace"
            KEYCLOAK_POD1[Keycloak Pod 1<br/>Java:8080]
            KEYCLOAK_POD2[Keycloak Pod 2<br/>Java:8080]
            KEYCLOAK_POD3[Keycloak Pod 3<br/>Java:8080]
            KEYCLOAK_SVC[Keycloak Service<br/>ClusterIP]
        end

        subgraph "Gateway Namespace"
            KONG_DEPLOY[Kong Deployment<br/>Replicas: 3]
            KONG_SVC[Kong Service<br/>LoadBalancer]
            KONG_CONFIG[Kong ConfigMap<br/>- Routes<br/>- Plugins]
        end

        subgraph "Services Namespace"
            subgraph "User Service Pods"
                USER_POD1[User Service Pod<br/>Laravel:8001<br/>PHP-FPM + Nginx]
                USER_POD2[User Service Pod<br/>Laravel:8001]
                USER_POD3[User Service Pod<br/>Laravel:8001]
                USER_HPA[HPA: 3-10 replicas<br/>CPU: 70%]
            end

            subgraph "Product Service Pods"
                PRODUCT_POD1[Product Service Pod<br/>Express:3001]
                PRODUCT_POD2[Product Service Pod<br/>Express:3001]
                PRODUCT_HPA[HPA: 2-8 replicas<br/>CPU: 70%]
            end

            subgraph "Order Service Pods"
                ORDER_POD1[Order Service Pod<br/>Go:9002]
                ORDER_POD2[Order Service Pod<br/>Go:9002]
                ORDER_POD3[Order Service Pod<br/>Go:9002]
                ORDER_HPA[HPA: 3-15 replicas<br/>CPU: 80%]
            end

            subgraph "Payment Service Pods"
                PAYMENT_POD1[Payment Service Pod<br/>Go:9003]
                PAYMENT_POD2[Payment Service Pod<br/>Go:9003]
                PAYMENT_HPA[HPA: 2-6 replicas<br/>CPU: 75%]
            end

            subgraph "Cart Service Pods"
                CART_POD1[Cart Service Pod<br/>Go:9001]
                CART_POD2[Cart Service Pod<br/>Go:9001]
                CART_HPA[HPA: 2-10 replicas<br/>CPU: 70%]
            end

            subgraph "Inventory Service Pods"
                INVENTORY_POD1[Inventory Service Pod<br/>Go:9004]
                INVENTORY_POD2[Inventory Service Pod<br/>Go:9004]
                INVENTORY_HPA[HPA: 2-8 replicas<br/>CPU: 70%]
            end

            subgraph "Notification Service Pods"
                NOTIFY_POD1[Notification Service Pod<br/>Go:9006]
                NOTIFY_POD2[Notification Service Pod<br/>Go:9006]
                NOTIFY_POD3[Notification Service Pod<br/>Go:9006]
                NOTIFY_HPA[HPA: 3-10 replicas<br/>CPU: 70%]
            end

            subgraph "Reporting Service Pods"
                REPORTING_POD1[Reporting Service Pod<br/>Python:8010]
                REPORTING_POD2[Reporting Service Pod<br/>Python:8010]
                REPORTING_HPA[HPA: 2-6 replicas<br/>CPU: 75%]
            end

            USER_SVC[User Service<br/>ClusterIP]
            PRODUCT_SVC[Product Service<br/>ClusterIP]
            ORDER_SVC[Order Service<br/>ClusterIP]
            PAYMENT_SVC[Payment Service<br/>ClusterIP]
            CART_SVC[Cart Service<br/>ClusterIP]
            INVENTORY_SVC[Inventory Service<br/>ClusterIP]
            NOTIFY_SVC[Notification Service<br/>ClusterIP]
            REPORTING_SVC[Reporting Service<br/>ClusterIP]
        end

        subgraph "Data Namespace"
            subgraph "PostgreSQL StatefulSet"
                PG_POD1[(PostgreSQL Master<br/>Keycloak + Notification)]
                PG_POD2[(PostgreSQL Standby<br/>Replication)]
                PG_PVC1[PVC: 50Gi<br/>SSD]
            end

            subgraph "MySQL StatefulSet"
                MYSQL_POD1[(MySQL Master<br/>StatefulSet)]
                MYSQL_POD2[(MySQL Slave 1<br/>StatefulSet)]
                MYSQL_PVC1[PVC: 100Gi<br/>SSD]
            end

            subgraph "MongoDB StatefulSet"
                MONGO_POD1[(MongoDB Primary<br/>StatefulSet)]
                MONGO_POD2[(MongoDB Secondary<br/>StatefulSet)]
                MONGO_PVC1[PVC: 200Gi<br/>SSD]
            end

            subgraph "Redis Deployment"
                REDIS_POD1[(Redis Master<br/>Deployment)]
                REDIS_POD2[(Redis Replica<br/>Deployment)]
                REDIS_PVC[PVC: 50Gi]
            end

            subgraph "Elasticsearch StatefulSet"
                ELASTIC_POD1[(Elasticsearch Node 1<br/>StatefulSet)]
                ELASTIC_POD2[(Elasticsearch Node 2<br/>StatefulSet)]
                ELASTIC_PVC1[PVC: 100Gi<br/>SSD]
            end

            subgraph "ClickHouse StatefulSet"
                CLICKHOUSE_POD1[(ClickHouse Node 1<br/>OLAP Warehouse)]
                CLICKHOUSE_POD2[(ClickHouse Node 2<br/>Replica)]
                CLICKHOUSE_PVC1[PVC: 200Gi<br/>SSD]
            end

            PG_SVC[PostgreSQL Service<br/>Headless]
            MYSQL_SVC[MySQL Service<br/>Headless]
            MONGO_SVC[MongoDB Service<br/>Headless]
            REDIS_SVC[Redis Service<br/>ClusterIP]
            ELASTIC_SVC[Elasticsearch Service<br/>ClusterIP]
            CLICKHOUSE_SVC[ClickHouse Service<br/>ClusterIP]
        end

        subgraph "Messaging Namespace"
            KAFKA_POD1[Kafka Broker 1<br/>StatefulSet]
            KAFKA_POD2[Kafka Broker 2<br/>StatefulSet]
            KAFKA_POD3[Kafka Broker 3<br/>StatefulSet]
            ZOOKEEPER_POD1[Zookeeper 1]
            ZOOKEEPER_POD2[Zookeeper 2]
            ZOOKEEPER_POD3[Zookeeper 3]
            KAFKA_PVC[PVC: 50Gi per broker]
            
            KAFKA_SVC[Kafka Service<br/>Headless]

            subgraph "Apache Flink CDC Cluster"
                FLINK_JM[Flink JobManager<br/>Deployment]
                FLINK_TM1[Flink TaskManager 1<br/>StatefulSet]
                FLINK_TM2[Flink TaskManager 2<br/>StatefulSet]
                FLINK_TM3[Flink TaskManager 3<br/>StatefulSet]
            end

            FLINK_SVC[Flink Service<br/>ClusterIP]
        end

        subgraph "Object Storage Namespace"
            MINIO_POD1[MinIO Node 1<br/>StatefulSet]
            MINIO_POD2[MinIO Node 2<br/>StatefulSet]
            MINIO_POD3[MinIO Node 3<br/>StatefulSet]
            MINIO_POD4[MinIO Node 4<br/>StatefulSet]
            MINIO_PVC[PVC: 500Gi per node<br/>Distributed]
            
            MINIO_SVC[MinIO Service<br/>LoadBalancer]
        end

        subgraph "Observability Namespace - LGTM Stack"
            ALLOY_DS[Grafana Alloy<br/>DaemonSet<br/>- OpenTelemetry Collector]
            MIMIR_POD[Mimir<br/>StatefulSet<br/>- Metrics Storage]
            LOKI_POD[Loki<br/>StatefulSet<br/>- Log Aggregation]
            TEMPO_POD[Tempo<br/>StatefulSet<br/>- Trace Storage]
            GRAFANA_POD[Grafana<br/>Deployment<br/>- Unified Dashboards]
            ALERTMANAGER_POD[AlertManager<br/>- Alerting]
            
            MIMIR_PVC[PVC: 100Gi]
            LOKI_PVC[PVC: 200Gi]
            TEMPO_PVC[PVC: 100Gi]
            GRAFANA_SVC[Grafana Service<br/>LoadBalancer]
        end

        subgraph "OpenTelemetry Integration"
            OTEL_OPERATOR[OpenTelemetry Operator<br/>Deployment<br/>- Auto-instrumentation]
            OTEL_COLLECTOR[OpenTelemetry Collector<br/>Deployment<br/>- Telemetry Gateway]
        end



        subgraph "Service Mesh - Istio"
            ISTIOD[Istiod<br/>Control Plane<br/>- Pilot<br/>- Citadel<br/>- Galley]
            ISTIO_INGRESS[Istio Ingress Gateway<br/>LoadBalancer]
            ISTIO_EGRESS[Istio Egress Gateway<br/>External Traffic]
            ENVOY_SIDECAR[Envoy Proxy<br/>Auto-injected Sidecars]
        end
    end

    subgraph "Storage Layer"
        EBS[AWS EBS Volumes<br/>Persistent Storage]
        S3[AWS S3<br/>- Backups<br/>- Static Assets]
    end

    %% Traffic flow
    INTERNET --> ROUTE53
    ROUTE53 --> CLOUDFRONT
    CLOUDFRONT --> INGRESS
    INGRESS --> KONG_SVC
    KONG_SVC --> KONG_DEPLOY
    KONG_DEPLOY -.->|Verify OIDC Tokens| KEYCLOAK_SVC
    KEYCLOAK_SVC --> KEYCLOAK_POD1

    %% Kong to services
    KONG_DEPLOY --> USER_SVC
    KONG_DEPLOY --> PRODUCT_SVC
    KONG_DEPLOY --> ORDER_SVC
    KONG_DEPLOY --> PAYMENT_SVC
    KONG_DEPLOY --> CART_SVC
    KONG_DEPLOY --> INVENTORY_SVC
    KONG_DEPLOY --> NOTIFY_SVC
    KONG_DEPLOY --> REPORTING_SVC

    %% Service to pods
    USER_SVC --> USER_POD1
    USER_SVC --> USER_POD2
    USER_SVC --> USER_POD3
    
    PRODUCT_SVC --> PRODUCT_POD1
    PRODUCT_SVC --> PRODUCT_POD2
    
    ORDER_SVC --> ORDER_POD1
    ORDER_SVC --> ORDER_POD2
    ORDER_SVC --> ORDER_POD3
    
    PAYMENT_SVC --> PAYMENT_POD1
    PAYMENT_SVC --> PAYMENT_POD2
    
    INVENTORY_SVC --> INVENTORY_POD1
    INVENTORY_SVC --> INVENTORY_POD2
    
    CART_SVC --> CART_POD1
    CART_POD2
    
    NOTIFY_SVC --> NOTIFY_POD1
    NOTIFY_SVC --> NOTIFY_POD2
    NOTIFY_SVC --> NOTIFY_POD3
    
    REPORTING_SVC --> REPORTING_POD1
    REPORTING_SVC --> REPORTING_POD2

    %% Service to database
    USER_POD1 --> MYSQL_SVC
    ORDER_POD1 --> MYSQL_SVC
    PAYMENT_POD1 --> MYSQL_SVC
    PRODUCT_POD1 --> MONGO_SVC
    INVENTORY_POD1 --> MONGO_SVC
    CART_POD1 --> REDIS_SVC
    KEYCLOAK_POD1 --> PG_SVC
    NOTIFY_POD1 --> PG_SVC
    REPORTING_POD1 --> CLICKHOUSE_SVC
    REPORTING_POD1 --> MINIO_SVC
    
    %% CDC Pipeline (Flink reads from MySQL/MongoDB, writes to ClickHouse)
    MYSQL_SVC -.->|Debezium Connector| FLINK_SVC
    MONGO_SVC -.->|MongoDB Connector| FLINK_SVC
    FLINK_SVC --> FLINK_JM
    FLINK_JM --> FLINK_TM1
    FLINK_TM1 -.->|Write OLAP Data| CLICKHOUSE_SVC
    FLINK_JM -.->|Checkpoints/Savepoints| MINIO_SVC

    %% Database to storage
    MYSQL_POD1 --> MYSQL_PVC1
    MONGO_POD1 --> MONGO_PVC1
    ELASTIC_POD1 --> ELASTIC_PVC1
    PG_POD1 --> PG_PVC1
    CLICKHOUSE_POD1 --> CLICKHOUSE_PVC1
    MINIO_POD1 --> MINIO_PVC
    
    %% Cache connections
    USER_POD1 -.->|Cache Sessions| REDIS_SVC
    CART_POD1 -.->|Cache Cart Data| REDIS_SVC
    PRODUCT_POD1 -.->|Cache Catalog| REDIS_SVC
    REPORTING_POD1 -.->|Cache Query Results| REDIS_SVC
    
    %% Persistence to EBS
    MYSQL_PVC1 -.-> EBS
    MONGO_PVC1 -.-> EBS
    ELASTIC_PVC1 -.-> EBS

    %% Observability connections - LGTM Stack
    USER_POD1 -.->|OTLP| ALLOY_DS
    ORDER_POD1 -.->|OTLP| ALLOY_DS
    PAYMENT_POD1 -.->|OTLP| ALLOY_DS
    INVENTORY_POD1 -.->|OTLP| ALLOY_DS
    NOTIFY_POD1 -.->|OTLP| ALLOY_DS
    REPORTING_POD1 -.->|OTLP| ALLOY_DS
    KEYCLOAK_POD1 -.->|Logs| ALLOY_DS
    FLINK_JM -.->|Metrics| ALLOY_DS
    
    ALLOY_DS -.->|Remote Write| MIMIR_POD
    ALLOY_DS -.->|Push| LOKI_POD
    ALLOY_DS -.->|OTLP| TEMPO_POD
    
    GRAFANA_POD --> MIMIR_POD
    GRAFANA_POD --> LOKI_POD
    GRAFANA_POD --> TEMPO_POD
    
    OTEL_COLLECTOR -.->|Export| ALLOY_DS

    %% Kafka connections
    ORDER_POD1 -.->|Publish Events| KAFKA_SVC
    PAYMENT_POD1 -.->|Publish Events| KAFKA_SVC
    INVENTORY_POD1 -.->|Publish Events| KAFKA_SVC
    USER_POD1 -.->|Publish Events| KAFKA_SVC
    PRODUCT_POD1 -.->|Publish Events| KAFKA_SVC
    KAFKA_SVC -.->|Subscribe order-events| NOTIFY_POD1
    KAFKA_SVC -.->|Subscribe payment-events| NOTIFY_POD1
    KAFKA_SVC -.->|Subscribe analytics-events| REPORTING_POD1

    style INGRESS fill:#f96,stroke:#333,stroke-width:3px
    style KONG_DEPLOY fill:#96f,stroke:#333,stroke-width:2px
    style KAFKA_SVC fill:#9f9,stroke:#333,stroke-width:2px
    style GRAFANA_POD fill:#f90,stroke:#333,stroke-width:3px
    style ALLOY_DS fill:#9cf,stroke:#333,stroke-width:2px
    style LOKI_POD fill:#fc9,stroke:#333,stroke-width:2px
```

## Namespace Organization

```yaml
namespaces:
  - name: istio-system
    purpose: Istio service mesh control plane
    resources:
      - istiod
      - istio-ingressgateway
      - istio-egressgateway
      
  - name: ingress-nginx
    purpose: Ingress controller and SSL management
    resources:
      - nginx-ingress-controller
      - cert-manager
  
  - name: identity
    purpose: Authentication and identity management
    resources:
      - keycloak-statefulset (3 replicas)
      - keycloak-service
      
  - name: gateway
    purpose: API Gateway (Kong)
    resources:
      - kong-deployment
      - kong-service
      - kong-configmap
      
  - name: services
    purpose: All microservices
    resources:
      - user-service (lightweight - addresses/wishlist/preferences)
      - product-service
      - order-service
      - payment-service
      - cart-service
      - inventory-service
      - review-service
      - recommendation-service
      - notification-service (Go rewrite - high throughput)
      - admin-service
      - analytics-service
      - reporting-service (Python FastAPI - OLAP queries)
      - search-service
      
  - name: data
    purpose: Databases and caches
    resources:
      - postgresql-statefulset (Keycloak + Notification DBs)
      - mysql-statefulset
      - mongodb-statefulset
      - redis-deployment
      - elasticsearch-statefulset
      - clickhouse-statefulset (OLAP warehouse)
      
  - name: messaging
    purpose: Apache Kafka - Industry standard event streaming
    resources:
      - kafka-statefulset (3+ brokers)
      - zookeeper-statefulset (3 nodes)
      - kafka-schema-registry
      - kafka-connect (optional)
      - cruise-control (optional - for operations)
      - flink-cdc-cluster (JobManager + 3 TaskManagers)
  
  - name: storage
    purpose: Object storage for reports, media, and CDC checkpoints
    resources:
      - minio-statefulset (4-node distributed)
      - minio-service
      
  - name: observability
    purpose: LGTM Stack - Unified observability platform
    resources:
      - grafana-alloy-daemonset
      - mimir-statefulset
      - loki-statefulset
      - tempo-statefulset
      - grafana-deployment
      - alertmanager
      
  - name: opentelemetry
    purpose: OpenTelemetry instrumentation and collection
    resources:
      - opentelemetry-operator
      - opentelemetry-collector
```

## Resource Allocation

### Microservices Pods

```yaml
user-service:
  replicas:
    min: 3
    max: 10
  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "1000m"
      memory: "1Gi"
  autoscaling:
    metric: cpu
    target: 70%

product-service:
  replicas:
    min: 2
    max: 8
  resources:
    requests:
      cpu: "300m"
      memory: "256Mi"
    limits:
      cpu: "800m"
      memory: "512Mi"
  autoscaling:
    metric: cpu
    target: 70%

order-service:
  replicas:
    min: 3
    max: 15
  resources:
    requests:
      cpu: "800m"
      memory: "1Gi"
    limits:
      cpu: "2000m"
      memory: "2Gi"
  autoscaling:
    metric: cpu
    target: 80%

payment-service:
  replicas:
    min: 2
    max: 6
  resources:
    requests:
      cpu: "600m"
      memory: "768Mi"
    limits:
      cpu: "1500m"
      memory: "1.5Gi"
  autoscaling:
    metric: cpu
    target: 75%
  pod_disruption_budget:
    min_available: 1  # Critical service

keycloak:
  replicas: 3  # StatefulSet for HA
  resources:
    requests:
      cpu: "1000m"
      memory: "1Gi"
    limits:
      cpu: "2000m"
      memory: "2Gi"
  storage:
    type: postgresql
    connection_pool: 50
  pod_disruption_budget:
    min_available: 2  # Critical identity service

notification-service:
  replicas:
    min: 3
    max: 10
  resources:
    requests:
      cpu: "400m"
      memory: "512Mi"
    limits:
      cpu: "1000m"
      memory: "1Gi"
  autoscaling:
    metric: cpu
    target: 70%
  kafka_consumers: 10  # High-throughput Go service

reporting-service:
  replicas:
    min: 2
    max: 6
  resources:
    requests:
      cpu: "800m"
      memory: "1.5Gi"
    limits:
      cpu: "2000m"
      memory: "3Gi"
  autoscaling:
    metric: cpu
    target: 75%
```

### Stateful Services

```yaml
mysql:
  replicas: 2  # Master + Slave
  resources:
    requests:
      cpu: "2000m"
      memory: "4Gi"
    limits:
      cpu: "4000m"
      memory: "8Gi"
  storage:
    size: "100Gi"
    class: "ssd"
  backup:
    schedule: "0 2 * * *"
    retention: 30

mongodb:
  replicas: 3  # Primary + 2 Secondaries
  resources:
    requests:
      cpu: "1500m"
      memory: "3Gi"
    limits:
      cpu: "3000m"
      memory: "6Gi"
  storage:
    size: "200Gi"
    class: "ssd"

redis:
  replicas: 2  # Master + Replica
  resources:
    requests:
      cpu: "500m"
      memory: "2Gi"
    limits:
      cpu: "1000m"
      memory: "4Gi"
  storage:
    size: "50Gi"
    class: "ssd"

kafka:
  replicas: 3  # 3 brokers
  resources:
    requests:
      cpu: "1000m"
      memory: "2Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"
  storage:
    size: "50Gi"
    class: "ssd"
  retention: "7d"

postgresql:
  replicas: 2  # Master + Standby
  purpose: Keycloak + Notification databases
  resources:
    requests:
      cpu: "1000m"
      memory: "2Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"
  storage:
    size: "50Gi"
    class: "ssd"
  backup:
    schedule: "0 1 * * *"  # Daily 01:00 UTC
    retention: 30
    pitr_enabled: true

clickhouse:
  replicas: 2  # Primary + Replica
  purpose: OLAP data warehouse
  resources:
    requests:
      cpu: "2000m"
      memory: "4Gi"
    limits:
      cpu: "4000m"
      memory: "8Gi"
  storage:
    size: "200Gi"
    class: "ssd"
  backup:
    schedule: "0 2 * * *"  # Daily 02:00 UTC
    retention: 14
    storage: s3

flink-cdc:
  jobmanager:
    replicas: 1
    resources:
      requests:
        cpu: "1000m"
        memory: "2Gi"
      limits:
        cpu: "2000m"
        memory: "4Gi"
  
  taskmanager:
    replicas: 3
    resources:
      requests:
        cpu: "1500m"
        memory: "3Gi"
      limits:
        cpu: "3000m"
        memory: "6Gi"
    slots: 2  # Task slots per TaskManager
  
  checkpointing:
    interval: 60s
    storage: minio
    retention: 7d

minio:
  replicas: 4  # Distributed mode (4+ nodes required)
  purpose: S3-compatible object storage
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "1000m"
      memory: "2Gi"
  storage:
    size: "500Gi"
    class: "ssd"
  buckets:
    - name: reports
      retention: 90d
    - name: flink
      retention: 7d
    - name: media
      retention: permanent
  versioning: enabled
```

## Istio Service Mesh Configuration (Industry Standard)

```yaml
istio:
  enabled: true
  version: "1.20+"
  profile: default
  reason: Industry standard service mesh with rich features
  
  components:
    istiod:
      replicas: 2
      resources:
        requests:
          cpu: 500m
          memory: 2Gi
        limits:
          cpu: 2000m
          memory: 4Gi
    
    ingress_gateway:
      replicas: 3
      type: LoadBalancer
      resources:
        requests:
          cpu: 1000m
          memory: 1Gi
    
    egress_gateway:
      replicas: 2
      resources:
        requests:
          cpu: 500m
          memory: 512Mi
    
  features:
    traffic_management:
      - circuit_breaking: true
      - retries: true
      - timeouts: true
      - fault_injection: true
      - traffic_splitting: true
      - load_balancing:
          algorithm: LEAST_REQUEST
      - outlier_detection: true
        
    security:
      - mtls:
          mode: STRICT
          auto: true
      - authorization_policies: true
      - jwt_authentication: true
      - certificate_rotation: automatic
      - rbac: enabled
        
    observability:
      - telemetry: enabled
      - distributed_tracing:
          sampling: 10%  # 10% for production
          provider: tempo
      - metrics:
          prometheus_compatible: true
          export_to: mimir
      - access_logs:
          enabled: true
          format: json
          export_to: loki
      - service_graph: enabled

  sidecar_injection:
    namespaces:
      - services
      - gateway
    automatic: true
    template:
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 2000m
          memory: 1Gi
      
  virtual_services:
    - name: order-service
      retries:
        attempts: 3
        per_try_timeout: 2s
      timeout: 10s
      
    - name: payment-service
      retries:
        attempts: 2
        per_try_timeout: 5s
      timeout: 30s
      circuit_breaker:
        consecutive_errors: 5
        interval: 30s
        max_ejection_percent: 50
  
  destination_rules:
    - name: order-service
      load_balancer: LEAST_REQUEST
      connection_pool:
        http:
          http1_max_pending_requests: 1024
          http2_max_requests: 1024
        tcp:
          max_connections: 1024
      
    - name: payment-service
      load_balancer: ROUND_ROBIN
      outlier_detection:
        consecutive_5xx_errors: 5
        interval: 30s
        base_ejection_time: 30s

  benefits:
    - Zero-trust security by default
    - Advanced traffic management
    - Built-in observability
    - Multi-cluster support
    - Large ecosystem
    - Enterprise support available
```

## High Availability Setup

```yaml
high_availability:
  multi_zone_deployment:
    enabled: true
    zones:
      - us-east-1a
      - us-east-1b
      - us-east-1c
    
  pod_distribution:
    topology_spread_constraints:
      - max_skew: 1
        topology_key: "topology.kubernetes.io/zone"
        when_unsatisfiable: DoNotSchedule
        
  pod_anti_affinity:
    critical_services:
      - order-service
      - payment-service
      - user-service
    rule: prefer_different_nodes
    
  node_affinity:
    databases:
      required:
        - key: "workload-type"
          operator: In
          values: ["database"]
```

## Auto-Scaling Configuration

```yaml
cluster_autoscaler:
  enabled: true
  min_nodes: 5
  max_nodes: 30
  scale_down_delay: 10m
  scale_down_unneeded_time: 10m

horizontal_pod_autoscaler:
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
          
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
          
  behavior:
    scale_up:
      stabilization_window: 60s
      policies:
        - type: Percent
          value: 50
          period: 60s
    scale_down:
      stabilization_window: 300s
      policies:
        - type: Percent
          value: 10
          period: 60s
```

## Network Policies

```yaml
network_policies:
  - name: allow-from-ingress
    pod_selector:
      app: kong
    ingress:
      - from:
          - namespaceSelector:
              name: ingress-nginx
              
  - name: allow-microservices-communication
    pod_selector:
      tier: backend
    ingress:
      - from:
          - podSelector:
              tier: backend
          - podSelector:
              app: kong
        ports:
          - protocol: TCP
            
  - name: deny-external-egress-from-payment
    pod_selector:
      app: payment-service
    egress:
      - to:
          - podSelector: {}
      - to:
          - namespaceSelector: {}
        ports:
          - protocol: TCP
            port: 443  # Only HTTPS
```

## Disaster Recovery

```yaml
disaster_recovery:
  backup_strategy:
    databases:
      frequency: daily
      retention: 30d
      location: s3://backups/
      
    persistent_volumes:
      frequency: daily
      retention: 14d
      snapshot_type: EBS
      
  restore_procedures:
    rto: 4h  # Recovery Time Objective
    rpo: 1h  # Recovery Point Objective
    
  multi_region:
    enabled: true
    primary: us-east-1
    secondary: us-west-2
    replication: async
```

## CI/CD Integration

```yaml
deployment_pipeline:
  stages:
    - build:
        - docker_build
        - push_to_registry
        
    - test:
        - unit_tests
        - integration_tests
        - security_scan
        
    - deploy_staging:
        - kubectl_apply
        - smoke_tests
        
    - deploy_production:
        - blue_green_deployment
        - canary_release: 10%
        - gradual_rollout: 25%, 50%, 100%
        - rollback_on_error: true
        
  tools:
    - ci: github-actions
    - cd: argocd
    - registry: ecr
    - helm: v3
```
