#### Command
```bash
kubectl --kubeconfig get node --output=wide
```
#### Command output
```bash
NAME                                            STATUS   ROLES    AGE   VERSION               INTERNAL-IP      EXTERNAL-IP    OS-IMAGE                        KERNEL-VERSION                            CONTAINER-RUNTIME
ip-192-168-39-168.ap-south-2.compute.internal   Ready    <none>   14m   v1.37.1-eks-9adbfea   192.168.39.168   18.60.40.177   Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown
ip-192-168-6-168.ap-south-2.compute.internal    Ready    <none>   14m   v1.37.1-eks-9adbfea   192.168.6.168    40.192.8.197   Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown
ip-192-168-66-208.ap-south-2.compute.internal   Ready    <none>   14m   v1.37.1-eks-9adbfea   192.168.66.208   18.60.54.85    Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown
```
#### Command output
```json
{
    "apiVersion": "v1",
    "items": [
        {
            "apiVersion": "v1",
            "kind": "Node",
            "metadata": {
                "annotations": {
                    "alpha.kubernetes.io/provided-node-ip": "192.168.39.168",
                    "node.alpha.kubernetes.io/ttl": "0",
                    "volumes.kubernetes.io/controller-managed-attach-detach": "true"
                },
                "creationTimestamp": "2026-12-03T14:15:14Z",
                "labels": {
                    "alpha.eksctl.io/cluster-name": "first-cluster",
                    "alpha.eksctl.io/nodegroup-name": "first-node-group",
                    "beta.kubernetes.io/arch": "amd64",
                    "beta.kubernetes.io/instance-type": "m7i-flex.large",
                    "beta.kubernetes.io/os": "linux",
                    "failure-domain.beta.kubernetes.io/region": "ap-south-2",
                    "failure-domain.beta.kubernetes.io/zone": "ap-south-2a",
                    "k8s.io/cloud-provider-aws": "49c255c2d2a2529570865b94e02b6e51",
                    "kubernetes.io/arch": "amd64",
                    "kubernetes.io/hostname": "ip-192-168-39-168.ap-south-2.compute.internal",
                    "kubernetes.io/os": "linux",
                    "node.kubernetes.io/instance-type": "m7i-flex.large",
                    "topology.k8s.aws/zone-id": "aps2-az1",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2a"
                },
                "name": "ip-192-168-39-168.ap-south-2.compute.internal",
                "resourceVersion": "5073",
                "uid": "5531efae-938c-453f-9026-37f49ad853fb"
            },
            "spec": {
                "providerID": "aws:///ap-south-2a/i-0ff541398d3c4eb9b"
            },
            "status": {
                "addresses": [
                    {
                        "address": "192.168.39.168",
                        "type": "InternalIP"
                    },
                    {
                        "address": "18.60.40.177",
                        "type": "ExternalIP"
                    },
                    {
                        "address": "ip-192-168-39-168.ap-south-2.compute.internal",
                        "type": "InternalDNS"
                    },
                    {
                        "address": "ip-192-168-39-168.ap-south-2.compute.internal",
                        "type": "Hostname"
                    },
                    {
                        "address": "ec2-18-60-40-177.ap-south-2.compute.amazonaws.com",
                        "type": "ExternalDNS"
                    }
                ],
                "allocatable": {
                    "cpu": "1930m",
                    "ephemeral-storage": "76163928346",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7276340Ki",
                    "pods": "29"
                },
                "capacity": {
                    "cpu": "2",
                    "ephemeral-storage": "85819633664",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7966516Ki",
                    "pods": "29"
                },
                "conditions": [
                    {
                        "lastHeartbeatTime": "2026-12-03T14:32:24Z",
                        "lastTransitionTime": "2026-12-03T14:15:11Z",
                        "message": "kubelet has sufficient memory available",
                        "reason": "KubeletHasSufficientMemory",
                        "status": "False",
                        "type": "MemoryPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:32:24Z",
                        "lastTransitionTime": "2026-12-03T14:15:11Z",
                        "message": "kubelet has no disk pressure",
                        "reason": "KubeletHasNoDiskPressure",
                        "status": "False",
                        "type": "DiskPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:32:24Z",
                        "lastTransitionTime": "2026-12-03T14:15:11Z",
                        "message": "kubelet has sufficient PID available",
                        "reason": "KubeletHasSufficientPID",
                        "status": "False",
                        "type": "PIDPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:32:24Z",
                        "lastTransitionTime": "2026-12-03T14:15:23Z",
                        "message": "kubelet is posting ready status",
                        "reason": "KubeletReady",
                        "status": "True",
                        "type": "Ready"
                    }
                ],
                "daemonEndpoints": {
                    "kubeletEndpoint": {
                        "Port": 10250
                    }
                },
                "declaredFeatures": [
                    "ExtendWebSocketsToKubelet",
                    "InPlacePodLevelResourcesVerticalScaling",
                    "InPlacePodVerticalScalingInitContainers",
                    "RestartAllContainersOnContainerExits"
                ],
                "features": {
                    "supplementalGroupsPolicy": true
                },
                "images": [
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 80067980
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 59552789
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39"
                        ],
                        "sizeBytes": 35973293
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4"
                        ],
                        "sizeBytes": 33978829
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns@sha256:d5c0cd9c24bea80df79881c040c4eb09d41074c1887fb47fdb53ff3e2f00a1c4",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns:v1.14.7-eksbuild.35"
                        ],
                        "sizeBytes": 25706313
                    },
                    {
                        "names": [
                            "602401143452.dkr.ecr.us-west-2.amazonaws.com/eks/pause:3.10",
                            "localhost/kubernetes/pause:latest"
                        ],
                        "sizeBytes": 318731
                    }
                ],
                "nodeInfo": {
                    "architecture": "amd64",
                    "bootID": "2b2e9fbe-b710-4657-a618-c2fdb5390f4a",
                    "containerRuntimeVersion": "containerd://2.3.7+unknown",
                    "kernelVersion": "6.18.62-127.179.amzn2023.x86_64",
                    "kubeProxyVersion": "",
                    "kubeletVersion": "v1.37.1-eks-9adbfea",
                    "machineID": "ec2e9fa4d12012827cd5be3492c8d3c6",
                    "operatingSystem": "linux",
                    "osImage": "Amazon Linux 2023.12.20261118",
                    "runningInUserNamespace": false,
                    "systemUUID": "ec2e9fa4-d120-1282-7cd5-be3492c8d3c6"
                },
                "runtimeHandlers": [
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": ""
                    },
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": "runc"
                    }
                ]
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Node",
            "metadata": {
                "annotations": {
                    "alpha.kubernetes.io/provided-node-ip": "192.168.6.168",
                    "node.alpha.kubernetes.io/ttl": "0",
                    "volumes.kubernetes.io/controller-managed-attach-detach": "true"
                },
                "creationTimestamp": "2026-12-03T14:15:24Z",
                "labels": {
                    "alpha.eksctl.io/cluster-name": "first-cluster",
                    "alpha.eksctl.io/nodegroup-name": "first-node-group",
                    "beta.kubernetes.io/arch": "amd64",
                    "beta.kubernetes.io/instance-type": "m7i-flex.large",
                    "beta.kubernetes.io/os": "linux",
                    "failure-domain.beta.kubernetes.io/region": "ap-south-2",
                    "failure-domain.beta.kubernetes.io/zone": "ap-south-2c",
                    "k8s.io/cloud-provider-aws": "49c255c2d2a2529570865b94e02b6e51",
                    "kubernetes.io/arch": "amd64",
                    "kubernetes.io/hostname": "ip-192-168-6-168.ap-south-2.compute.internal",
                    "kubernetes.io/os": "linux",
                    "node.kubernetes.io/instance-type": "m7i-flex.large",
                    "topology.k8s.aws/zone-id": "aps2-az3",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2c"
                },
                "name": "ip-192-168-6-168.ap-south-2.compute.internal",
                "resourceVersion": "4299",
                "uid": "d629567c-f334-453e-96d0-134e78463cdd"
            },
            "spec": {
                "providerID": "aws:///ap-south-2c/i-011637bf25790c0ca"
            },
            "status": {
                "addresses": [
                    {
                        "address": "192.168.6.168",
                        "type": "InternalIP"
                    },
                    {
                        "address": "40.192.8.197",
                        "type": "ExternalIP"
                    },
                    {
                        "address": "ip-192-168-6-168.ap-south-2.compute.internal",
                        "type": "InternalDNS"
                    },
                    {
                        "address": "ip-192-168-6-168.ap-south-2.compute.internal",
                        "type": "Hostname"
                    },
                    {
                        "address": "ec2-40-192-8-197.ap-south-2.compute.amazonaws.com",
                        "type": "ExternalDNS"
                    }
                ],
                "allocatable": {
                    "cpu": "1930m",
                    "ephemeral-storage": "76163928346",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7276340Ki",
                    "pods": "29"
                },
                "capacity": {
                    "cpu": "2",
                    "ephemeral-storage": "85819633664",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7966516Ki",
                    "pods": "29"
                },
                "conditions": [
                    {
                        "lastHeartbeatTime": "2026-12-03T14:28:09Z",
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "message": "kubelet has sufficient memory available",
                        "reason": "KubeletHasSufficientMemory",
                        "status": "False",
                        "type": "MemoryPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:28:09Z",
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "message": "kubelet has no disk pressure",
                        "reason": "KubeletHasNoDiskPressure",
                        "status": "False",
                        "type": "DiskPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:28:09Z",
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "message": "kubelet has sufficient PID available",
                        "reason": "KubeletHasSufficientPID",
                        "status": "False",
                        "type": "PIDPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:28:09Z",
                        "lastTransitionTime": "2026-12-03T14:15:34Z",
                        "message": "kubelet is posting ready status",
                        "reason": "KubeletReady",
                        "status": "True",
                        "type": "Ready"
                    }
                ],
                "daemonEndpoints": {
                    "kubeletEndpoint": {
                        "Port": 10250
                    }
                },
                "declaredFeatures": [
                    "ExtendWebSocketsToKubelet",
                    "InPlacePodLevelResourcesVerticalScaling",
                    "InPlacePodVerticalScalingInitContainers",
                    "RestartAllContainersOnContainerExits"
                ],
                "features": {
                    "supplementalGroupsPolicy": true
                },
                "images": [
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 80067980
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 59552789
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39"
                        ],
                        "sizeBytes": 35973293
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4"
                        ],
                        "sizeBytes": 33978829
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server@sha256:3128478ad09bb9626029c2b65eae4a94ece45a043a3a00e49e16d24e78427287",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2"
                        ],
                        "sizeBytes": 23242011
                    },
                    {
                        "names": [
                            "602401143452.dkr.ecr.us-west-2.amazonaws.com/eks/pause:3.10",
                            "localhost/kubernetes/pause:latest"
                        ],
                        "sizeBytes": 318731
                    }
                ],
                "nodeInfo": {
                    "architecture": "amd64",
                    "bootID": "28275584-fc84-4364-917a-017262b55769",
                    "containerRuntimeVersion": "containerd://2.3.7+unknown",
                    "kernelVersion": "6.18.62-127.179.amzn2023.x86_64",
                    "kubeProxyVersion": "",
                    "kubeletVersion": "v1.37.1-eks-9adbfea",
                    "machineID": "ec278bec525e4bfbc6b48032419ef761",
                    "operatingSystem": "linux",
                    "osImage": "Amazon Linux 2023.12.20261118",
                    "runningInUserNamespace": false,
                    "systemUUID": "ec278bec-525e-4bfb-c6b4-8032419ef761"
                },
                "runtimeHandlers": [
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": ""
                    },
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": "runc"
                    }
                ]
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Node",
            "metadata": {
                "annotations": {
                    "alpha.kubernetes.io/provided-node-ip": "192.168.66.208",
                    "node.alpha.kubernetes.io/ttl": "0",
                    "volumes.kubernetes.io/controller-managed-attach-detach": "true"
                },
                "creationTimestamp": "2026-12-03T14:15:25Z",
                "labels": {
                    "alpha.eksctl.io/cluster-name": "first-cluster",
                    "alpha.eksctl.io/nodegroup-name": "first-node-group",
                    "beta.kubernetes.io/arch": "amd64",
                    "beta.kubernetes.io/instance-type": "m7i-flex.large",
                    "beta.kubernetes.io/os": "linux",
                    "failure-domain.beta.kubernetes.io/region": "ap-south-2",
                    "failure-domain.beta.kubernetes.io/zone": "ap-south-2b",
                    "k8s.io/cloud-provider-aws": "49c255c2d2a2529570865b94e02b6e51",
                    "kubernetes.io/arch": "amd64",
                    "kubernetes.io/hostname": "ip-192-168-66-208.ap-south-2.compute.internal",
                    "kubernetes.io/os": "linux",
                    "node.kubernetes.io/instance-type": "m7i-flex.large",
                    "topology.k8s.aws/zone-id": "aps2-az2",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2b"
                },
                "name": "ip-192-168-66-208.ap-south-2.compute.internal",
                "resourceVersion": "4859",
                "uid": "36bf3ca0-58c1-439f-8d2a-e6adb9e18387"
            },
            "spec": {
                "providerID": "aws:///ap-south-2b/i-09c4a5d7126be4c2d"
            },
            "status": {
                "addresses": [
                    {
                        "address": "192.168.66.208",
                        "type": "InternalIP"
                    },
                    {
                        "address": "18.60.54.85",
                        "type": "ExternalIP"
                    },
                    {
                        "address": "ip-192-168-66-208.ap-south-2.compute.internal",
                        "type": "InternalDNS"
                    },
                    {
                        "address": "ip-192-168-66-208.ap-south-2.compute.internal",
                        "type": "Hostname"
                    },
                    {
                        "address": "ec2-18-60-54-85.ap-south-2.compute.amazonaws.com",
                        "type": "ExternalDNS"
                    }
                ],
                "allocatable": {
                    "cpu": "1930m",
                    "ephemeral-storage": "76163928346",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7276340Ki",
                    "pods": "29"
                },
                "capacity": {
                    "cpu": "2",
                    "ephemeral-storage": "85819633664",
                    "hugepages-1Gi": "0",
                    "hugepages-2Mi": "0",
                    "memory": "7966516Ki",
                    "pods": "29"
                },
                "conditions": [
                    {
                        "lastHeartbeatTime": "2026-12-03T14:31:14Z",
                        "lastTransitionTime": "2026-12-03T14:15:22Z",
                        "message": "kubelet has sufficient memory available",
                        "reason": "KubeletHasSufficientMemory",
                        "status": "False",
                        "type": "MemoryPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:31:14Z",
                        "lastTransitionTime": "2026-12-03T14:15:22Z",
                        "message": "kubelet has no disk pressure",
                        "reason": "KubeletHasNoDiskPressure",
                        "status": "False",
                        "type": "DiskPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:31:14Z",
                        "lastTransitionTime": "2026-12-03T14:15:22Z",
                        "message": "kubelet has sufficient PID available",
                        "reason": "KubeletHasSufficientPID",
                        "status": "False",
                        "type": "PIDPressure"
                    },
                    {
                        "lastHeartbeatTime": "2026-12-03T14:31:14Z",
                        "lastTransitionTime": "2026-12-03T14:15:33Z",
                        "message": "kubelet is posting ready status",
                        "reason": "KubeletReady",
                        "status": "True",
                        "type": "Ready"
                    }
                ],
                "daemonEndpoints": {
                    "kubeletEndpoint": {
                        "Port": 10250
                    }
                },
                "declaredFeatures": [
                    "ExtendWebSocketsToKubelet",
                    "InPlacePodLevelResourcesVerticalScaling",
                    "InPlacePodVerticalScalingInitContainers",
                    "RestartAllContainersOnContainerExits"
                ],
                "features": {
                    "supplementalGroupsPolicy": true
                },
                "images": [
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 80067980
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14"
                        ],
                        "sizeBytes": 59552789
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39"
                        ],
                        "sizeBytes": 35973293
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4"
                        ],
                        "sizeBytes": 33978829
                    },
                    {
                        "names": [
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server@sha256:3128478ad09bb9626029c2b65eae4a94ece45a043a3a00e49e16d24e78427287",
                            "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2"
                        ],
                        "sizeBytes": 23242011
                    },
                    {
                        "names": [
                            "602401143452.dkr.ecr.us-west-2.amazonaws.com/eks/pause:3.10",
                            "localhost/kubernetes/pause:latest"
                        ],
                        "sizeBytes": 318731
                    }
                ],
                "nodeInfo": {
                    "architecture": "amd64",
                    "bootID": "63b479e4-6c45-4189-bece-7548e6480ba5",
                    "containerRuntimeVersion": "containerd://2.3.7+unknown",
                    "kernelVersion": "6.18.62-127.179.amzn2023.x86_64",
                    "kubeProxyVersion": "",
                    "kubeletVersion": "v1.37.1-eks-9adbfea",
                    "machineID": "ec2af6aa2f12cd6b7510313ab359172f",
                    "operatingSystem": "linux",
                    "osImage": "Amazon Linux 2023.12.20261118",
                    "runningInUserNamespace": false,
                    "systemUUID": "ec2af6aa-2f12-cd6b-7510-313ab359172f"
                },
                "runtimeHandlers": [
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": ""
                    },
                    {
                        "features": {
                            "recursiveReadOnlyMounts": true,
                            "userNamespaces": true
                        },
                        "name": "runc"
                    }
                ]
            }
        }
    ],
    "kind": "List",
    "metadata": {
        "resourceVersion": ""
    }
}
```