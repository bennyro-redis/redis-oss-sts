# Redis Cluster StatefulSet (`redis-cluster-statefulset.yaml`)
**Use Case**: Redis cluster with high availability
**Key Features**:
- 6 pods (3 masters + 3 replicas)
- Cluster initialization bootstrap script
- Ordered deployment for proper cluster formation
- NodePort service for external access
- Pod anti-affinity for fault tolerance

**Components**:
- ConfigMap (Redis configuration and bootstrap script)
- Service (Headless and NodePort)
- StatefulSet (Redis cluster pods)

## 🔑 Key StatefulSet Concepts Demonstrated

### **Stable Network Identity**
- Each pod gets a predictable hostname: `{statefulset-name}-{ordinal}`
- Example: `redis-0`, `redis-1`, `redis-2`
- Headless services provide DNS resolution for each pod

### **Persistent Storage**
- `volumeClaimTemplates` create unique PVCs for each pod
- Storage persists across pod restarts and rescheduling
- Each pod maintains its own Redis data directory

### **Ordered Deployment**
- `podManagementPolicy: OrderedReady` ensures sequential startup
- Critical for proper Redis cluster formation

### **Rolling Updates**
- Controlled updates with `maxUnavailable` settings
- Maintains cluster availability during updates

## 🚀 Deployment Instructions

### Prerequisites
```bash
# Ensure you have a Kubernetes cluster with:
# - Default storage class configured
# - Sufficient resources for the examples
kubectl get storageclass
kubectl get nodes
```

### Deploy Redis Cluster StatefulSet
```bash
kubectl apply -f redis-cluster-statefulset.yaml

# Check deployment
kubectl get statefulset redis
kubectl get pods -l app=redis

# Test cluster
kubectl exec -it redis-0 -- redis-cli -a redis123 cluster nodes
```

## 🔧 Configuration Customization

### Storage Classes
Update the `storageClassName` in `volumeClaimTemplates` to match your cluster:
```yaml
volumeClaimTemplates:
- metadata:
    name: data
  spec:
    storageClassName: fast-ssd  # Change this
    accessModes: [ReadWriteOnce]
    resources:
      requests:
        storage: 10Gi
```

### Scaling
Scale the Redis cluster using kubectl:
```bash
# Scale up (requires re-running cluster initialization)
kubectl scale statefulset redis --replicas=9

# Scale down (removes highest ordinal pods first)
kubectl scale statefulset redis --replicas=3
```

**Note**: After scaling, you may need to rebalance the Redis cluster and reassign slots.

### Resource Limits
Adjust resource requests and limits based on your needs:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

## 📊 Monitoring and Troubleshooting

### Check StatefulSet Status
```bash
kubectl get statefulsets
kubectl describe statefulset redis
```

### Check Pods and Storage
```bash
kubectl get pods -l app=redis -o wide
kubectl get pvc
kubectl describe pod redis-0
```

### View Logs
```bash
kubectl logs redis-0
kubectl logs -f statefulset/redis
```

### Debug Redis Cluster
```bash
# Check cluster status
kubectl exec -it redis-0 -- redis-cli -a redis123 cluster info
kubectl exec -it redis-0 -- redis-cli -a redis123 cluster nodes

# Test pod-to-pod communication
kubectl exec -it redis-0 -- nslookup redis-headless

# Port forwarding for local testing
kubectl port-forward redis-0 6379:6379
```

## 🔒 Security Considerations

### Secrets Management
- **Important**: The Redis password (`redis123`) is stored in the ConfigMap for demonstration purposes
- In production, use Kubernetes Secrets for the Redis password
- Consider external secret management systems like HashiCorp Vault

### Pod Security
- Run Redis containers as non-root users in production
- Set appropriate security contexts
- Use read-only filesystems where possible

### Network Security
- Use Network Policies to restrict Redis cluster communication
- Consider using TLS for Redis cluster communication in production
- Limit NodePort access or use LoadBalancer/Ingress instead

## 📚 Additional Resources

- [Kubernetes StatefulSets Documentation](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [StatefulSet Basics Tutorial](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)
- [Running Replicated Stateful Applications](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Redis Cluster Tutorial](https://redis.io/docs/management/scaling/)

## 🏷️ Labels and Selectors

The Redis cluster uses consistent labeling:
```yaml
labels:
  app: redis          # Primary application identifier
  component: cache    # Component type
```

This labeling scheme allows for easy resource discovery and management of the Redis cluster.