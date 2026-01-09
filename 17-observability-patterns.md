# Observability Patterns - Correlation IDs, SLIs/SLOs, Alerting

Complete observability implementation with distributed tracing, metrics, and alerting.

## 1. Correlation ID Implementation

### Architecture

```mermaid
graph LR
    CLIENT[Client] -->|X-Request-ID| KONG[Kong Gateway]
    KONG -->|X-Correlation-ID| SERVICE_A[User Service]
    SERVICE_A -->|Propagate| SERVICE_B[Order Service]
    SERVICE_B -->|Propagate| SERVICE_C[Payment Service]
    
    SERVICE_A --> LOGGER[Centralized Logging]
    SERVICE_B --> LOGGER
    SERVICE_C --> LOGGER
    
    LOGGER --> ELK[ELK Stack]
    
    SERVICE_A --> TRACE[Distributed Tracing]
    SERVICE_B --> TRACE
    SERVICE_C --> TRACE
    
    TRACE --> JAEGER[Jaeger]
```

### Kong Correlation ID Plugin

```yaml
# kong-correlation-id-plugin.yaml
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: correlation-id
  namespace: gateway
plugin: correlation-id
config:
  header_name: X-Correlation-ID
  generator: uuid
  echo_downstream: true
```

### Go Middleware for Correlation ID

```go
// pkg/middleware/correlation.go
package middleware

import (
    "context"
    "net/http"
    
    "github.com/google/uuid"
    "github.com/sirupsen/logrus"
)

const (
    CorrelationIDHeader = "X-Correlation-ID"
    RequestIDHeader     = "X-Request-ID"
)

type CorrelationIDMiddleware struct {
    logger *logrus.Logger
}

func NewCorrelationIDMiddleware(logger *logrus.Logger) *CorrelationIDMiddleware {
    return &CorrelationIDMiddleware{logger: logger}
}

func (m *CorrelationIDMiddleware) Handler(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Extract or generate correlation ID
        correlationID := r.Header.Get(CorrelationIDHeader)
        if correlationID == "" {
            correlationID = uuid.New().String()
        }
        
        // Extract or generate request ID
        requestID := r.Header.Get(RequestIDHeader)
        if requestID == "" {
            requestID = uuid.New().String()
        }
        
        // Add to response headers
        w.Header().Set(CorrelationIDHeader, correlationID)
        w.Header().Set(RequestIDHeader, requestID)
        
        // Add to context
        ctx := context.WithValue(r.Context(), "correlation_id", correlationID)
        ctx = context.WithValue(ctx, "request_id", requestID)
        
        // Add to logger
        logger := m.logger.WithFields(logrus.Fields{
            "correlation_id": correlationID,
            "request_id":     requestID,
            "method":         r.Method,
            "path":           r.URL.Path,
            "remote_addr":    r.RemoteAddr,
        })
        
        ctx = context.WithValue(ctx, "logger", logger)
        
        logger.Info("Request received")
        
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Extract correlation ID from context
func GetCorrelationID(ctx context.Context) string {
    if correlationID, ok := ctx.Value("correlation_id").(string); ok {
        return correlationID
    }
    return ""
}

// Extract logger from context
func GetLogger(ctx context.Context) *logrus.Entry {
    if logger, ok := ctx.Value("logger").(*logrus.Entry); ok {
        return logger
    }
    return logrus.NewEntry(logrus.StandardLogger())
}
```

### HTTP Client with Correlation ID Propagation

```go
// pkg/httpclient/client.go
package httpclient

import (
    "context"
    "net/http"
    "time"
)

type Client struct {
    httpClient *http.Client
}

func NewClient() *Client {
    return &Client{
        httpClient: &http.Client{
            Timeout: 30 * time.Second,
            Transport: &http.Transport{
                MaxIdleConns:        100,
                MaxIdleConnsPerHost: 10,
                IdleConnTimeout:     90 * time.Second,
            },
        },
    }
}

func (c *Client) Do(ctx context.Context, req *http.Request) (*http.Response, error) {
    // Propagate correlation ID
    if correlationID := GetCorrelationID(ctx); correlationID != "" {
        req.Header.Set("X-Correlation-ID", correlationID)
    }
    
    // Propagate request ID (create new for downstream)
    req.Header.Set("X-Request-ID", uuid.New().String())
    
    // Add timeout from context
    if deadline, ok := ctx.Deadline(); ok {
        timeout := time.Until(deadline)
        req = req.WithContext(ctx)
        c.httpClient.Timeout = timeout
    }
    
    return c.httpClient.Do(req)
}
```

### Kafka Message with Correlation ID

```go
// pkg/kafka/producer.go
package kafka

import (
    "context"
    "encoding/json"
    
    "github.com/segmentio/kafka-go"
)

type Message struct {
    CorrelationID string                 `json:"correlation_id"`
    RequestID     string                 `json:"request_id"`
    Timestamp     int64                  `json:"timestamp"`
    EventType     string                 `json:"event_type"`
    Data          map[string]interface{} `json:"data"`
}

func (p *Producer) PublishEvent(ctx context.Context, topic string, data map[string]interface{}) error {
    msg := Message{
        CorrelationID: GetCorrelationID(ctx),
        RequestID:     uuid.New().String(),
        Timestamp:     time.Now().Unix(),
        EventType:     topic,
        Data:          data,
    }
    
    payload, err := json.Marshal(msg)
    if err != nil {
        return err
    }
    
    return p.writer.WriteMessages(ctx, kafka.Message{
        Key:   []byte(msg.CorrelationID),
        Value: payload,
        Headers: []kafka.Header{
            {Key: "X-Correlation-ID", Value: []byte(msg.CorrelationID)},
            {Key: "X-Request-ID", Value: []byte(msg.RequestID)},
        },
    })
}
```

## 2. SLIs/SLOs/SLAs Definition

### Service Level Indicators (SLIs)

```yaml
# sli-definitions.yaml
slis:
  # Availability SLI
  - name: availability
    description: Percentage of successful requests
    query: |
      sum(rate(http_requests_total{status!~"5.."}[5m])) /
      sum(rate(http_requests_total[5m])) * 100
    unit: percentage
    good_threshold: 99.9
    
  # Latency SLI (P95)
  - name: latency_p95
    description: 95th percentile response time
    query: |
      histogram_quantile(0.95,
        sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
      ) * 1000
    unit: milliseconds
    good_threshold: 200
    
  # Latency SLI (P99)
  - name: latency_p99
    description: 99th percentile response time
    query: |
      histogram_quantile(0.99,
        sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
      ) * 1000
    unit: milliseconds
    good_threshold: 500
    
  # Error Rate SLI
  - name: error_rate
    description: Percentage of failed requests
    query: |
      sum(rate(http_requests_total{status=~"5.."}[5m])) /
      sum(rate(http_requests_total[5m])) * 100
    unit: percentage
    bad_threshold: 0.1
    
  # Throughput SLI
  - name: throughput
    description: Requests per second
    query: |
      sum(rate(http_requests_total[5m]))
    unit: requests/second
    min_threshold: 100
```

### Service Level Objectives (SLOs)

```yaml
# slo-definitions.yaml
slos:
  # User Service SLO
  - service: user-service
    objectives:
      - sli: availability
        target: 99.9
        window: 30d
        description: User service should be available 99.9% of the time over 30 days
        
      - sli: latency_p95
        target: 200
        window: 30d
        description: 95% of requests should complete within 200ms
        
      - sli: error_rate
        target: 0.1
        window: 30d
        description: Error rate should be below 0.1%
  
  # Order Service SLO (critical service, higher targets)
  - service: order-service
    objectives:
      - sli: availability
        target: 99.95
        window: 30d
        description: Order service must be available 99.95% (critical business function)
        
      - sli: latency_p95
        target: 300
        window: 30d
        description: Order placement should complete within 300ms for 95% of requests
        
      - sli: error_rate
        target: 0.05
        window: 30d
        description: Order errors must be below 0.05%
  
  # Payment Service SLO (most critical, strictest targets)
  - service: payment-service
    objectives:
      - sli: availability
        target: 99.99
        window: 30d
        description: Payment processing must be available 99.99%
        
      - sli: latency_p95
        target: 500
        window: 30d
        description: Payment processing should complete within 500ms
        
      - sli: error_rate
        target: 0.01
        window: 30d
        description: Payment errors must be below 0.01% (1 in 10,000)
  
  # Product Service SLO
  - service: product-service
    objectives:
      - sli: availability
        target: 99.5
        window: 30d
        
      - sli: latency_p95
        target: 150
        window: 30d
        
      - sli: error_rate
        target: 0.5
        window: 30d
```

### Service Level Agreements (SLAs)

```yaml
# sla-definitions.yaml
slas:
  # External API SLA (customer-facing)
  - name: api_availability_sla
    description: Public API availability commitment to customers
    target: 99.9
    measurement_window: monthly
    consequences:
      - breach_level: 99.9  # Below 99.9%
        credit: 10          # 10% monthly credit
      - breach_level: 99.0  # Below 99.0%
        credit: 25          # 25% monthly credit
      - breach_level: 95.0  # Below 95.0%
        credit: 50          # 50% monthly credit
    
  - name: api_response_time_sla
    description: API response time commitment
    target: 200  # P95 < 200ms
    measurement_window: monthly
    consequences:
      - breach_level: 200   # P95 > 200ms
        credit: 5
      - breach_level: 500   # P95 > 500ms
        credit: 15
  
  # Internal Service SLA
  - name: internal_service_availability
    description: Service-to-service availability
    target: 99.5
    measurement_window: monthly
    escalation_policy: pagerduty_internal
```

### Prometheus Recording Rules for SLIs

```yaml
# prometheus-sli-rules.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-sli-rules
  namespace: monitoring
data:
  sli-rules.yml: |
    groups:
    - name: sli_rules
      interval: 30s
      rules:
      # Availability SLI
      - record: sli:availability:ratio
        expr: |
          sum(rate(http_requests_total{status!~"5.."}[5m])) by (service) /
          sum(rate(http_requests_total[5m])) by (service)
      
      # Latency SLI (P95)
      - record: sli:latency:p95
        expr: |
          histogram_quantile(0.95,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
          )
      
      # Latency SLI (P99)
      - record: sli:latency:p99
        expr: |
          histogram_quantile(0.99,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
          )
      
      # Error rate SLI
      - record: sli:error_rate:ratio
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) by (service) /
          sum(rate(http_requests_total[5m])) by (service)
      
      # Throughput SLI
      - record: sli:throughput:rps
        expr: |
          sum(rate(http_requests_total[5m])) by (service)
      
      # SLO burn rate (30-day window)
      - record: slo:availability:burn_rate_30d
        expr: |
          (1 - sli:availability:ratio) / (1 - 0.999)
```

## 3. Alerting Strategy

### Alert Severity Levels

```yaml
# alert-severity-definitions.yaml
severity_levels:
  critical:
    description: Production down, immediate revenue impact
    response_time: 5 minutes
    escalation: immediate
    notification_channels:
      - pagerduty
      - slack_critical
      - sms
    
  warning:
    description: Service degradation, approaching SLO breach
    response_time: 30 minutes
    escalation: after 1 hour
    notification_channels:
      - slack_ops
      - email
    
  info:
    description: Informational alerts, trend monitoring
    response_time: business hours
    escalation: none
    notification_channels:
      - slack_info
```

### Prometheus Alert Rules

```yaml
# prometheus-alerts.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-alerts
  namespace: monitoring
data:
  alerts.yml: |
    groups:
    # Critical Alerts
    - name: critical_alerts
      interval: 30s
      rules:
      # Service down
      - alert: ServiceDown
        expr: up{job=~".*-service"} == 0
        for: 2m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Service {{ $labels.job }} is down"
          description: "{{ $labels.job }} on {{ $labels.instance }} has been down for more than 2 minutes."
          runbook: "https://wiki.ecommerce.com/runbooks/service-down"
          dashboard: "https://grafana.ecommerce.com/d/service-overview"
      
      # SLO availability breach
      - alert: SLOAvailabilityBreach
        expr: sli:availability:ratio < 0.999
        for: 5m
        labels:
          severity: critical
          team: sre
        annotations:
          summary: "SLO availability breach for {{ $labels.service }}"
          description: "Availability for {{ $labels.service }} is {{ $value | humanizePercentage }}, below SLO of 99.9%"
          runbook: "https://wiki.ecommerce.com/runbooks/slo-breach"
      
      # High error rate
      - alert: HighErrorRate
        expr: sli:error_rate:ratio > 0.05
        for: 5m
        labels:
          severity: critical
          team: application
        annotations:
          summary: "High error rate in {{ $labels.service }}"
          description: "Error rate is {{ $value | humanizePercentage }}, above threshold of 5%"
      
      # Payment service critical
      - alert: PaymentServiceCritical
        expr: sli:availability:ratio{service="payment-service"} < 0.9999
        for: 2m
        labels:
          severity: critical
          team: payments
        annotations:
          summary: "Payment service availability critical"
          description: "Payment service availability dropped to {{ $value | humanizePercentage }}"
          impact: "Revenue impacting - customers cannot complete purchases"
      
      # Database connection pool exhausted
      - alert: DatabaseConnectionPoolExhausted
        expr: mysql_connection_pool_usage > 0.9
        for: 3m
        labels:
          severity: critical
          team: database
        annotations:
          summary: "Database connection pool nearly exhausted"
          description: "{{ $labels.service }} connection pool usage at {{ $value | humanizePercentage }}"
    
    # Warning Alerts
    - name: warning_alerts
      interval: 1m
      rules:
      # High latency
      - alert: HighLatency
        expr: sli:latency:p95 > 0.2
        for: 10m
        labels:
          severity: warning
          team: performance
        annotations:
          summary: "High latency in {{ $labels.service }}"
          description: "P95 latency is {{ $value | humanizeDuration }}, above SLO of 200ms"
      
      # Approaching SLO breach
      - alert: ApproachingSLOBreach
        expr: slo:availability:burn_rate_30d > 1.5
        for: 15m
        labels:
          severity: warning
          team: sre
        annotations:
          summary: "{{ $labels.service }} approaching SLO breach"
          description: "Burn rate is {{ $value }}, consuming error budget faster than expected"
      
      # High memory usage
      - alert: HighMemoryUsage
        expr: container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.85
        for: 10m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High memory usage in {{ $labels.pod }}"
          description: "Memory usage at {{ $value | humanizePercentage }}"
      
      # High CPU usage
      - alert: HighCPUUsage
        expr: rate(container_cpu_usage_seconds_total[5m]) > 0.8
        for: 10m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High CPU usage in {{ $labels.pod }}"
          description: "CPU usage at {{ $value | humanizePercentage }}"
      
      # Kafka consumer lag
      - alert: KafkaConsumerLag
        expr: kafka_consumer_group_lag > 10000
        for: 15m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High Kafka consumer lag for {{ $labels.topic }}"
          description: "Consumer lag is {{ $value }}, events may be delayed"
    
    # Business Alerts
    - name: business_alerts
      interval: 5m
      rules:
      # Order rate drop
      - alert: OrderRateDropSignificant
        expr: rate(orders_created_total[15m]) < 0.5 * rate(orders_created_total[1h] offset 1h)
        for: 15m
        labels:
          severity: warning
          team: business
        annotations:
          summary: "Significant drop in order rate"
          description: "Order rate dropped by 50% compared to 1 hour ago"
          impact: "Potential revenue impact - investigate checkout flow"
      
      # Payment failures spike
      - alert: PaymentFailureSpike
        expr: rate(payments_failed_total[5m]) > 2 * rate(payments_failed_total[1h] offset 1h)
        for: 10m
        labels:
          severity: critical
          team: payments
        annotations:
          summary: "Payment failure rate spike"
          description: "Payment failures increased by 100%"
          impact: "Revenue impacting - check payment gateway"
      
      # Low inventory warning
      - alert: LowInventoryWarning
        expr: inventory_stock_level < 10 and inventory_stock_level > 0
        labels:
          severity: info
          team: operations
        annotations:
          summary: "Low inventory for product {{ $labels.product_id }}"
          description: "Only {{ $value }} units remaining"
```

### Grafana Dashboard for SLOs

```json
{
  "dashboard": {
    "title": "SLO Dashboard",
    "panels": [
      {
        "title": "Availability SLO",
        "targets": [
          {
            "expr": "sli:availability:ratio * 100",
            "legendFormat": "{{ service }}"
          },
          {
            "expr": "99.9",
            "legendFormat": "SLO Target"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "thresholds": {
              "steps": [
                { "value": 0, "color": "red" },
                { "value": 99, "color": "yellow" },
                { "value": 99.9, "color": "green" }
              ]
            }
          }
        }
      },
      {
        "title": "Error Budget Remaining (30d)",
        "targets": [
          {
            "expr": "1 - (1 - sli:availability:ratio) / (1 - 0.999)",
            "legendFormat": "{{ service }}"
          }
        ]
      },
      {
        "title": "P95 Latency vs SLO",
        "targets": [
          {
            "expr": "sli:latency:p95 * 1000",
            "legendFormat": "{{ service }} P95"
          },
          {
            "expr": "200",
            "legendFormat": "SLO Target"
          }
        ]
      }
    ]
  }
}
```

### PagerDuty Integration

```yaml
# pagerduty-integration.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: monitoring
data:
  alertmanager.yml: |
    global:
      resolve_timeout: 5m
      pagerduty_url: https://events.pagerduty.com/v2/enqueue
    
    route:
      receiver: 'default'
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 12h
      
      routes:
      # Critical alerts to PagerDuty
      - match:
          severity: critical
        receiver: 'pagerduty-critical'
        continue: true
      
      # Critical alerts also to Slack
      - match:
          severity: critical
        receiver: 'slack-critical'
      
      # Warning alerts to Slack only
      - match:
          severity: warning
        receiver: 'slack-ops'
      
      # Business alerts
      - match:
          team: business
        receiver: 'slack-business'
    
    receivers:
    - name: 'default'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/XXX/YYY/ZZZ'
        channel: '#alerts'
        
    - name: 'pagerduty-critical'
      pagerduty_configs:
      - service_key: 'your-pagerduty-integration-key'
        severity: '{{ .GroupLabels.severity }}'
        description: '{{ .GroupLabels.alertname }}: {{ .Annotations.summary }}'
        details:
          summary: '{{ .Annotations.summary }}'
          description: '{{ .Annotations.description }}'
          runbook: '{{ .Annotations.runbook }}'
          dashboard: '{{ .Annotations.dashboard }}'
          num_firing: '{{ .Alerts.Firing | len }}'
    
    - name: 'slack-critical'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/XXX/YYY/ZZZ'
        channel: '#critical-alerts'
        title: ':fire: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        
    - name: 'slack-ops'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/XXX/YYY/ZZZ'
        channel: '#ops-alerts'
        
    - name: 'slack-business'
      slack_configs:
      - api_url: 'https://hooks.slack.com/services/XXX/YYY/ZZZ'
        channel: '#business-alerts'
```

This observability implementation provides:
- ✅ Correlation ID propagation across all services
- ✅ Comprehensive SLI definitions (availability, latency, error rate)
- ✅ Service-specific SLO targets
- ✅ Customer-facing SLAs with consequences
- ✅ Multi-tier alerting (critical/warning/info)
- ✅ Business metrics alerting
- ✅ PagerDuty integration for critical alerts
- ✅ Grafana dashboards for SLO tracking
