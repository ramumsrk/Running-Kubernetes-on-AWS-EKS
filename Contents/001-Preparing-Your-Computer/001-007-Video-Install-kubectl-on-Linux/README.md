# [Install kubectl on Linux](https://www.linkedin.com/learning/running-kubernetes-on-aws-eks-22163437/install-kubectl-on-linux)
#### Command
```bash
mkdir --verbose --parents /run/media/${USER}/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube/
```
#### Command
```bash
declare -x KUBECONFIG=/run/media/${USER}/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube/config
```
#### Command
```bash
touch ${KUBECONFIG}
```