# Vertiv Monitoring Stack on AWS EKS

A complete monitoring solution deployed on AWS EKS using custom exporters, Prometheus, and Grafana with Application Load Balancer (ALB) ingress.

## Architecture Overview

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Data Source    │───▶│  Custom Exporter │───▶│   Prometheus    │
│  (JSON API)     │    │   (Port 9000)    │    │   (Port 9090)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
                                                         ▼
                                              ┌─────────────────┐
                                              │     Grafana     │
                                              │   (Port 3000)   │
                                              └─────────────────┘
```

## Components

### 1. Custom Exporter
- **Image**: `225989369699.dkr.ecr.us-east-1.amazonaws.com/vertiv-poc-cluster-repository:custom-exporter`
- **Port**: 9000
- **Function**: Fetches data from `http://rdo-monitor01.phillips66.net/transfer/log.json` and exposes Prometheus metrics
- **Metrics Endpoint**: `/metrics`

### 2. Prometheus
- **Image**: `225989369699.dkr.ecr.us-east-1.amazonaws.com/vertiv-poc-cluster-repository:prometheus`
- **Port**: 9090
- **Function**: Scrapes metrics from custom exporter, stores time-series data
- **Retention**: 15 days
- **Scrape Interval**: 30 seconds for custom-exporter, 15 seconds for self-monitoring

### 3. Grafana
- **Image**: `225989369699.dkr.ecr.us-east-1.amazonaws.com/vertiv-poc-cluster-repository:grafana`
- **Port**: 3000
- **Function**: Dashboard and visualization platform
- **Default Credentials**: admin/admin123

## Deployment Architecture

### Multi-Container Pod
All three components run in a single Kubernetes pod with:
- **Namespace**: `apps`
- **Deployment**: `vertiv-monitoring-stack`
- **Replicas**: 1

### Services
- `custom-exporter-service`: ClusterIP on port 8080 → 9000
- `prometheus-service`: ClusterIP on port 9090
- `grafana-service`: ClusterIP on port 3000

### Ingresses & Load Balancers

#### 1. Main Monitoring Ingress
- **Name**: `vertiv-monitoring-ingress`
- **ALB**: `internal-k8s-vertivmonitoringa-1015e080d4-1720645421.us-east-1.elb.amazonaws.com`
- **Routes**:
  - `/` → Grafana Dashboard
  - `/metrics` → Custom Exporter Metrics

#### 2. Dedicated Prometheus Ingress
- **Name**: `prometheus-ingress`
- **ALB**: `internal-k8s-prometheusalb-a0be187e45-1392506324.us-east-1.elb.amazonaws.com`
- **Routes**:
  - `/` → Prometheus Web UI

## Access URLs

### 🎯 Grafana Dashboard (Primary Interface)
```
http://internal-k8s-vertivmonitoringa-1015e080d4-1720645421.us-east-1.elb.amazonaws.com/
```
- **Username**: `admin`
- **Password**: `admin123`
- **Features**: Pre-configured with Prometheus data source

### 📊 Prometheus Query Interface
```
http://internal-k8s-prometheusalb-a0be187e45-1392506324.us-east-1.elb.amazonaws.com/
```
- **Features**: Query metrics, view targets, configure alerts

### 🔍 Custom Exporter Metrics
```
http://internal-k8s-vertivmonitoringa-1015e080d4-1720645421.us-east-1.elb.amazonaws.com/metrics
```
- **Raw metrics** from the custom exporter

## Prerequisites

### AWS Infrastructure
- **EKS Cluster**: `vertiv-poc-cluster`
- **Region**: `us-east-1`
- **Subnets**: 
  - `subnet-0ebb6171f9145a7f3`
  - `subnet-0705de7fce2e5abea`
  - `subnet-0c21148d3a695819a`
  - `subnet-0389f5907b765e870`

### Required Permissions
- EKS cluster access (aws-auth ConfigMap)
- ECR image pull permissions
- ALB creation permissions

### Tools Required
- `kubectl` configured for EKS cluster
- `aws` CLI configured
- Docker (for local development)

## Deployment Instructions

### 1. Configure kubectl
```powershell
aws eks update-kubeconfig --region us-east-1 --name vertiv-poc-cluster
kubectl config current-context
```

### 2. Create Namespace
```powershell
kubectl create namespace apps --dry-run=client -o yaml | kubectl apply -f -
```

### 3. Deploy Monitoring Stack
```powershell
kubectl apply -f "vertiv.deployment 1.yaml"
```

### 4. Verify Deployment
```powershell
# Check pods
kubectl -n apps get pods

# Check services
kubectl -n apps get svc

# Check ingresses
kubectl -n apps get ingress

# Check ALB status
kubectl -n apps describe ingress vertiv-monitoring-ingress
kubectl -n apps describe ingress prometheus-ingress
```

## Configuration Files

### Main Deployment File
- **File**: `vertiv.deployment 1.yaml`
- **Contains**: 
  - ConfigMaps for Grafana and Prometheus
  - Multi-container Deployment
  - Services for all components
  - ALB Ingresses

### Key ConfigMaps

#### Prometheus Configuration
```yaml
prometheus.yml: |
  global:
    scrape_interval: 15s
    evaluation_interval: 15s
  scrape_configs:
    - job_name: 'custom-exporter'
      static_configs:
      - targets: ['localhost:9000']
      metrics_path: '/metrics'
      scrape_interval: 30s
    - job_name: 'prometheus'
      static_configs:
      - targets: ['localhost:9090']
```

#### Grafana Data Source
```yaml
datasources.yaml: |
  apiVersion: 1
  datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://localhost:9090
    isDefault: true
```

## Monitoring & Troubleshooting

### Check Pod Health
```powershell
kubectl -n apps get pods
kubectl -n apps describe pod <pod-name>
```

### View Logs
```powershell
# Custom Exporter logs
kubectl -n apps logs <pod-name> -c custom-exporter

# Prometheus logs
kubectl -n apps logs <pod-name> -c prometheus

# Grafana logs
kubectl -n apps logs <pod-name> -c grafana
```

### Test Connectivity
```powershell
# Test custom exporter metrics
kubectl run test-exporter --image=curlimages/curl --rm -i --restart=Never -- curl -s http://custom-exporter-service.apps.svc.cluster.local:8080/metrics

# Test Prometheus targets
kubectl run test-prometheus --image=curlimages/curl --rm -i --restart=Never -- curl -s http://prometheus-service.apps.svc.cluster.local:9090/targets

# Test Grafana health
kubectl run test-grafana --image=curlimages/curl --rm -i --restart=Never -- curl -s -o /dev/null -w "%{http_code}" http://grafana-service.apps.svc.cluster.local:3000/
```

### ALB Controller Logs
```powershell
kubectl -n kube-system logs -l app.kubernetes.io/name=aws-load-balancer-controller --tail=50
```

## Available Metrics

### Custom Exporter Metrics
- `python_gc_objects_collected_total`
- `python_gc_objects_uncollectable_total`
- `python_gc_collections_total`
- `python_info`
- `process_virtual_memory_bytes`
- `process_resident_memory_bytes`
- `process_start_time_seconds`
- `process_cpu_seconds_total`
- `process_open_fds`
- `process_max_fds`
- *Additional custom metrics from JSON data*

### Prometheus Internal Metrics
- `prometheus_config_last_reload_successful`
- `prometheus_notifications_total`
- `prometheus_rule_evaluation_duration_seconds`
- `up` (target availability)

## Security Considerations

### Network Security
- **Internal ALBs**: Not accessible from internet
- **VPC-only access**: Restricted to specified subnets
- **Security Groups**: Controlled by EKS and ALB controller

### Authentication
- **Grafana**: Basic authentication (change default password in production)
- **Prometheus**: No authentication (internal network only)
- **Custom Exporter**: No authentication (metrics endpoint only)

### Recommendations for Production
1. **Change Grafana admin password**
2. **Enable Grafana OAuth/LDAP integration**
3. **Add Prometheus authentication**
4. **Implement proper RBAC**
5. **Use persistent storage for data retention**
6. **Set up monitoring alerts**

## Storage Configuration

### Current Setup (Development)
- **Prometheus Data**: `emptyDir` volume (data lost on pod restart)
- **Grafana Data**: `emptyDir` volume (dashboards lost on pod restart)

### Production Recommendations
Replace `emptyDir` with `PersistentVolumeClaim`:

```yaml
volumes:
- name: prometheus-data
  persistentVolumeClaim:
    claimName: prometheus-pvc
- name: grafana-data
  persistentVolumeClaim:
    claimName: grafana-pvc
```

## Scaling Considerations

### Horizontal Scaling
- **Current**: Single replica deployment
- **Recommendation**: Use multiple replicas with proper persistent storage

### Vertical Scaling
Current resource limits:
- **Custom Exporter**: 256Mi memory, 250m CPU
- **Prometheus**: 1Gi memory, 500m CPU  
- **Grafana**: 512Mi memory, 250m CPU

## Backup & Recovery

### Configuration Backup
- Store deployment YAML files in version control
- Export Grafana dashboards regularly
- Backup Prometheus configuration

### Data Backup
- Implement automated backups for persistent volumes
- Consider cross-region replication for critical data

## Support & Maintenance

### Regular Tasks
1. **Monitor resource usage**
2. **Update container images**
3. **Review and rotate credentials**
4. **Backup configurations and dashboards**
5. **Monitor ALB costs**

### Troubleshooting Common Issues

#### Pod Not Starting
```powershell
kubectl -n apps describe pod <pod-name>
kubectl -n apps logs <pod-name> -c <container-name>
```

#### ALB Not Responding
```powershell
kubectl -n apps describe ingress <ingress-name>
kubectl -n kube-system logs -l app.kubernetes.io/name=aws-load-balancer-controller
```

#### Metrics Not Appearing
1. Check custom exporter logs
2. Verify Prometheus targets page
3. Check service connectivity
4. Validate port configurations

## Version Information

- **Kubernetes**: Compatible with EKS 1.21+
- **AWS Load Balancer Controller**: v2.12.0+
- **Deployment Date**: November 2025
- **Last Updated**: November 4, 2025

---

## Quick Start Commands

```powershell
# Deploy everything
kubectl apply -f "vertiv.deployment 1.yaml"

# Check status
kubectl -n apps get all

# Access Grafana
# Browser: http://internal-k8s-vertivmonitoringa-1015e080d4-1720645421.us-east-1.elb.amazonaws.com/
# Login: admin/admin123

# Access Prometheus  
# Browser: http://internal-k8s-prometheusalb-a0be187e45-1392506324.us-east-1.elb.amazonaws.com/
```

For support or questions, reference this documentation and the deployment logs.
