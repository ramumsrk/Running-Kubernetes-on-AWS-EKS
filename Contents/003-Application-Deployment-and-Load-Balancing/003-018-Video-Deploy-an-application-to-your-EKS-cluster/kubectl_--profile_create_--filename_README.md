#### Command
```bash
kubectl --kubeconfig=${KUBECONFIG} create --filename=/run/media/ramumsrk/ata_1_0_TiB/LinkedIn-Learning/EKS-Elastic-Kubernetes-Service/Running-Kubernetes-on-AWS-EKS/Contents/003-Application-Deployment-and-Load-Balancing/003-018-Video-Deploy-an-application-to-your-EKS-cluster/namespace-manifest.yml --dry-run=client
```
#### Command output
```bash
namespace/staging created (dry run)
```
#### Command
```bash
kubectl --kubeconfig=${KUBECONFIG} create --filename=/run/media/ramumsrk/ata_1_0_TiB/LinkedIn-Learning/EKS-Elastic-Kubernetes-Service/Running-Kubernetes-on-AWS-EKS/Contents/003-Application-Deployment-and-Load-Balancing/003-018-Video-Deploy-an-application-to-your-EKS-cluster/namespace-manifest.yml --dry-run=server
```
#### Command output
```bash
namespace/staging created (server dry run)
```
#### Command
```bash
kubectl --kubeconfig=${KUBECONFIG} create --filename=/run/media/ramumsrk/ata_1_0_TiB/LinkedIn-Learning/EKS-Elastic-Kubernetes-Service/Running-Kubernetes-on-AWS-EKS/Contents/003-Application-Deployment-and-Load-Balancing/003-018-Video-Deploy-an-application-to-your-EKS-cluster/namespace-manifest.yml --dry-run=none
```
#### Command output
```bash
namespace/staging created
```
#### Command
```bash
kubectl --kubeconfig=${KUBECONFIG} get namespace
```
#### Command output
```bash
NAME              STATUS   AGE
default           Active   80m
kube-node-lease   Active   80m
kube-public       Active   80m
kube-system       Active   80m
staging           Active   4m15s
```