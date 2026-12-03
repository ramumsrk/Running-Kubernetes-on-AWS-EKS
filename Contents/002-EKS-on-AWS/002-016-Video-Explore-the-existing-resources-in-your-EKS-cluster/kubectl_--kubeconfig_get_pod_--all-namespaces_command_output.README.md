#### Command
```bash
kubectl --kubeconfig get pod --all-namespaces --output=json
```
#### Command output
```json
{
    "apiVersion": "v1",
    "items": [
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:15Z",
                "generateName": "aws-node-",
                "generation": 1,
                "labels": {
                    "app.kubernetes.io/instance": "aws-vpc-cni",
                    "app.kubernetes.io/name": "aws-node",
                    "controller-revision-hash": "5bc449c55f",
                    "k8s-app": "aws-node",
                    "pod-template-generation": "1"
                },
                "name": "aws-node-d4w57",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "aws-node",
                        "uid": "aeb51d43-9ec7-4037-a20f-178a209b3d42"
                    }
                ],
                "resourceVersion": "1729",
                "uid": "d5e5f0d5-f115-4231-8af8-86b12db271a8"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-39-168.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "env": [
                            {
                                "name": "ADDITIONAL_ENI_TAGS",
                                "value": "{}"
                            },
                            {
                                "name": "ANNOTATE_POD_IP",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_CNI_NODE_PORT_SUPPORT",
                                "value": "true"
                            },
                            {
                                "name": "AWS_VPC_ENI_MTU",
                                "value": "9001"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_EXTERNALSNAT",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOGLEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOG_FILE",
                                "value": "/host/var/log/aws-routed-eni/ipamd.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_RANDOMIZESNAT",
                                "value": "prng"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_VETHPREFIX",
                                "value": "eni"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_FILE",
                                "value": "/var/log/aws-routed-eni/plugin.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_LEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "CLUSTER_ENDPOINT",
                                "value": "https://C4BE1CD1CDC772F40F93B1FAC98296FD.yl4.ap-south-2.eks.amazonaws.com"
                            },
                            {
                                "name": "CLUSTER_NAME",
                                "value": "first-cluster"
                            },
                            {
                                "name": "DISABLE_INTROSPECTION",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_METRICS",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_NETWORK_RESOURCE_PROVISIONING",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IMDS_ONLY_MODE",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv4",
                                "value": "true"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_MULTI_NIC",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_POD_ENI",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_PREFIX_DELEGATION",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_SUBNET_DISCOVERY",
                                "value": "true"
                            },
                            {
                                "name": "NETWORK_POLICY_ENFORCING_MODE",
                                "value": "standard"
                            },
                            {
                                "name": "VPC_CNI_VERSION",
                                "value": "v1.22.4"
                            },
                            {
                                "name": "VPC_ID",
                                "value": "vpc-09af0c5527b9eae77"
                            },
                            {
                                "name": "WARM_ENI_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "WARM_PREFIX_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            },
                            {
                                "name": "MY_POD_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "metadata.name"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 60,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "name": "aws-node",
                        "ports": [
                            {
                                "containerPort": 61678,
                                "hostPort": 61678,
                                "name": "metrics",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 1,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN",
                                    "NET_RAW"
                                ]
                            }
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true
                            }
                        ]
                    },
                    {
                        "args": [
                            "--enable-ipv6=false",
                            "--enable-network-policy=false",
                            "--enable-cloudwatch-logs=false",
                            "--enable-policy-event-logs=false",
                            "--log-file=/var/log/aws-routed-eni/network-policy-agent.log",
                            "--metrics-bind-addr=:8162",
                            "--health-probe-bind-addr=:8163",
                            "--conntrack-cache-cleanup-period=300",
                            "--conntrack-cache-table-size=524288",
                            "--log-level=debug"
                        ],
                        "env": [
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-eks-nodeagent",
                        "ports": [
                            {
                                "containerPort": 8162,
                                "hostPort": 8162,
                                "name": "agentmetrics",
                                "protocol": "TCP"
                            }
                        ],
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN"
                                ]
                            },
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "initContainers": [
                    {
                        "env": [
                            {
                                "name": "DISABLE_TCP_EARLY_DEMUX",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-vpc-cni-init",
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "nodeName": "ip-192-168-39-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "aws-node",
                "serviceAccountName": "aws-node",
                "terminationGracePeriodSeconds": 10,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/sys/fs/bpf",
                            "type": ""
                        },
                        "name": "bpf-pin-path"
                    },
                    {
                        "hostPath": {
                            "path": "/opt/cni/bin",
                            "type": ""
                        },
                        "name": "cni-bin-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/etc/cni/net.d",
                            "type": ""
                        },
                        "name": "cni-net-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/log/aws-routed-eni",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "log-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/run/aws-node",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "run-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "name": "kube-api-access-fkf6t",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "50m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:13Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:20Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:23Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:23Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://584cbc71e1c37684954bd0587583bfeff337d8438b652e01a0602a83f4ee776e",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                        "lastState": {},
                        "name": "aws-eks-nodeagent",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:22Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    },
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://bd817aee99c659a2d27a65c3c6f0aa8720eee5ce01574e8f2d1b890b6b53bef0",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                        "lastState": {},
                        "name": "aws-node",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:21Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.39.168",
                "hostIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "initContainerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://317d4aced9a279eac565b1c3af3bb8b81b37a426c82a3613343d99eaf634397f",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                        "lastState": {},
                        "name": "aws-vpc-cni-init",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": false,
                        "state": {
                            "terminated": {
                                "containerID": "containerd://317d4aced9a279eac565b1c3af3bb8b81b37a426c82a3613343d99eaf634397f",
                                "exitCode": 0,
                                "finishedAt": "2026-12-03T14:15:17Z",
                                "reason": "Completed",
                                "startedAt": "2026-12-03T14:15:17Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-fkf6t",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.39.168",
                "podIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "28m"
                    }
                },
                "startTime": "2026-12-03T14:15:13Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:26Z",
                "generateName": "aws-node-",
                "generation": 1,
                "labels": {
                    "app.kubernetes.io/instance": "aws-vpc-cni",
                    "app.kubernetes.io/name": "aws-node",
                    "controller-revision-hash": "5bc449c55f",
                    "k8s-app": "aws-node",
                    "pod-template-generation": "1"
                },
                "name": "aws-node-mrzk5",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "aws-node",
                        "uid": "aeb51d43-9ec7-4037-a20f-178a209b3d42"
                    }
                ],
                "resourceVersion": "1925",
                "uid": "0a3b40e4-30b9-4596-8185-4275d4464b22"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-66-208.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "env": [
                            {
                                "name": "ADDITIONAL_ENI_TAGS",
                                "value": "{}"
                            },
                            {
                                "name": "ANNOTATE_POD_IP",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_CNI_NODE_PORT_SUPPORT",
                                "value": "true"
                            },
                            {
                                "name": "AWS_VPC_ENI_MTU",
                                "value": "9001"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_EXTERNALSNAT",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOGLEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOG_FILE",
                                "value": "/host/var/log/aws-routed-eni/ipamd.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_RANDOMIZESNAT",
                                "value": "prng"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_VETHPREFIX",
                                "value": "eni"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_FILE",
                                "value": "/var/log/aws-routed-eni/plugin.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_LEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "CLUSTER_ENDPOINT",
                                "value": "https://C4BE1CD1CDC772F40F93B1FAC98296FD.yl4.ap-south-2.eks.amazonaws.com"
                            },
                            {
                                "name": "CLUSTER_NAME",
                                "value": "first-cluster"
                            },
                            {
                                "name": "DISABLE_INTROSPECTION",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_METRICS",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_NETWORK_RESOURCE_PROVISIONING",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IMDS_ONLY_MODE",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv4",
                                "value": "true"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_MULTI_NIC",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_POD_ENI",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_PREFIX_DELEGATION",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_SUBNET_DISCOVERY",
                                "value": "true"
                            },
                            {
                                "name": "NETWORK_POLICY_ENFORCING_MODE",
                                "value": "standard"
                            },
                            {
                                "name": "VPC_CNI_VERSION",
                                "value": "v1.22.4"
                            },
                            {
                                "name": "VPC_ID",
                                "value": "vpc-09af0c5527b9eae77"
                            },
                            {
                                "name": "WARM_ENI_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "WARM_PREFIX_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            },
                            {
                                "name": "MY_POD_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "metadata.name"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 60,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "name": "aws-node",
                        "ports": [
                            {
                                "containerPort": 61678,
                                "hostPort": 61678,
                                "name": "metrics",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 1,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN",
                                    "NET_RAW"
                                ]
                            }
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true
                            }
                        ]
                    },
                    {
                        "args": [
                            "--enable-ipv6=false",
                            "--enable-network-policy=false",
                            "--enable-cloudwatch-logs=false",
                            "--enable-policy-event-logs=false",
                            "--log-file=/var/log/aws-routed-eni/network-policy-agent.log",
                            "--metrics-bind-addr=:8162",
                            "--health-probe-bind-addr=:8163",
                            "--conntrack-cache-cleanup-period=300",
                            "--conntrack-cache-table-size=524288",
                            "--log-level=debug"
                        ],
                        "env": [
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-eks-nodeagent",
                        "ports": [
                            {
                                "containerPort": 8162,
                                "hostPort": 8162,
                                "name": "agentmetrics",
                                "protocol": "TCP"
                            }
                        ],
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN"
                                ]
                            },
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "initContainers": [
                    {
                        "env": [
                            {
                                "name": "DISABLE_TCP_EARLY_DEMUX",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-vpc-cni-init",
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "nodeName": "ip-192-168-66-208.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "aws-node",
                "serviceAccountName": "aws-node",
                "terminationGracePeriodSeconds": 10,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/sys/fs/bpf",
                            "type": ""
                        },
                        "name": "bpf-pin-path"
                    },
                    {
                        "hostPath": {
                            "path": "/opt/cni/bin",
                            "type": ""
                        },
                        "name": "cni-bin-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/etc/cni/net.d",
                            "type": ""
                        },
                        "name": "cni-net-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/log/aws-routed-eni",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "log-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/run/aws-node",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "run-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "name": "kube-api-access-gpsqp",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "50m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:30Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:33Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:33Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:26Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://953aee0a8c9c4332b8226367a7e9e71799ff3320375899e50bd91301fa84530c",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                        "lastState": {},
                        "name": "aws-eks-nodeagent",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:32Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    },
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://037024ba8a6e9ef01ce4e550e4e9a0799aa9670ecc5a47ae8d030cf0b587ff5a",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                        "lastState": {},
                        "name": "aws-node",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:31Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.66.208",
                "hostIPs": [
                    {
                        "ip": "192.168.66.208"
                    }
                ],
                "initContainerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://86f64354b608fc2c8da4539cede1cc5c78b0d96525901e21328d56dc3f94949e",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                        "lastState": {},
                        "name": "aws-vpc-cni-init",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": false,
                        "state": {
                            "terminated": {
                                "containerID": "containerd://86f64354b608fc2c8da4539cede1cc5c78b0d96525901e21328d56dc3f94949e",
                                "exitCode": 0,
                                "finishedAt": "2026-12-03T14:15:28Z",
                                "reason": "Completed",
                                "startedAt": "2026-12-03T14:15:28Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gpsqp",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.66.208",
                "podIPs": [
                    {
                        "ip": "192.168.66.208"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "28m"
                    }
                },
                "startTime": "2026-12-03T14:15:24Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:24Z",
                "generateName": "aws-node-",
                "generation": 1,
                "labels": {
                    "app.kubernetes.io/instance": "aws-vpc-cni",
                    "app.kubernetes.io/name": "aws-node",
                    "controller-revision-hash": "5bc449c55f",
                    "k8s-app": "aws-node",
                    "pod-template-generation": "1"
                },
                "name": "aws-node-qjzmv",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "aws-node",
                        "uid": "aeb51d43-9ec7-4037-a20f-178a209b3d42"
                    }
                ],
                "resourceVersion": "1945",
                "uid": "0cc50ef8-9411-45c4-b590-5494dae2c547"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-6-168.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "env": [
                            {
                                "name": "ADDITIONAL_ENI_TAGS",
                                "value": "{}"
                            },
                            {
                                "name": "ANNOTATE_POD_IP",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_CNI_NODE_PORT_SUPPORT",
                                "value": "true"
                            },
                            {
                                "name": "AWS_VPC_ENI_MTU",
                                "value": "9001"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_EXTERNALSNAT",
                                "value": "false"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOGLEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_LOG_FILE",
                                "value": "/host/var/log/aws-routed-eni/ipamd.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_RANDOMIZESNAT",
                                "value": "prng"
                            },
                            {
                                "name": "AWS_VPC_K8S_CNI_VETHPREFIX",
                                "value": "eni"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_FILE",
                                "value": "/var/log/aws-routed-eni/plugin.log"
                            },
                            {
                                "name": "AWS_VPC_K8S_PLUGIN_LOG_LEVEL",
                                "value": "DEBUG"
                            },
                            {
                                "name": "CLUSTER_ENDPOINT",
                                "value": "https://C4BE1CD1CDC772F40F93B1FAC98296FD.yl4.ap-south-2.eks.amazonaws.com"
                            },
                            {
                                "name": "CLUSTER_NAME",
                                "value": "first-cluster"
                            },
                            {
                                "name": "DISABLE_INTROSPECTION",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_METRICS",
                                "value": "false"
                            },
                            {
                                "name": "DISABLE_NETWORK_RESOURCE_PROVISIONING",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IMDS_ONLY_MODE",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv4",
                                "value": "true"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_MULTI_NIC",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_POD_ENI",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_PREFIX_DELEGATION",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_SUBNET_DISCOVERY",
                                "value": "true"
                            },
                            {
                                "name": "NETWORK_POLICY_ENFORCING_MODE",
                                "value": "standard"
                            },
                            {
                                "name": "VPC_CNI_VERSION",
                                "value": "v1.22.4"
                            },
                            {
                                "name": "VPC_ID",
                                "value": "vpc-09af0c5527b9eae77"
                            },
                            {
                                "name": "WARM_ENI_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "WARM_PREFIX_TARGET",
                                "value": "1"
                            },
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            },
                            {
                                "name": "MY_POD_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "metadata.name"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 60,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "name": "aws-node",
                        "ports": [
                            {
                                "containerPort": 61678,
                                "hostPort": 61678,
                                "name": "metrics",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "exec": {
                                "command": [
                                    "/app/grpc-health-probe",
                                    "-addr=:50051",
                                    "-connect-timeout=5s",
                                    "-rpc-timeout=5s"
                                ]
                            },
                            "failureThreshold": 3,
                            "initialDelaySeconds": 1,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 10
                        },
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN",
                                    "NET_RAW"
                                ]
                            }
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true
                            }
                        ]
                    },
                    {
                        "args": [
                            "--enable-ipv6=false",
                            "--enable-network-policy=false",
                            "--enable-cloudwatch-logs=false",
                            "--enable-policy-event-logs=false",
                            "--log-file=/var/log/aws-routed-eni/network-policy-agent.log",
                            "--metrics-bind-addr=:8162",
                            "--health-probe-bind-addr=:8163",
                            "--conntrack-cache-cleanup-period=300",
                            "--conntrack-cache-table-size=524288",
                            "--log-level=debug"
                        ],
                        "env": [
                            {
                                "name": "MY_NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-eks-nodeagent",
                        "ports": [
                            {
                                "containerPort": 8162,
                                "hostPort": 8162,
                                "name": "agentmetrics",
                                "protocol": "TCP"
                            }
                        ],
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "capabilities": {
                                "add": [
                                    "NET_ADMIN"
                                ]
                            },
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "initContainers": [
                    {
                        "env": [
                            {
                                "name": "DISABLE_TCP_EARLY_DEMUX",
                                "value": "false"
                            },
                            {
                                "name": "ENABLE_IPv6",
                                "value": "false"
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "aws-vpc-cni-init",
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "nodeName": "ip-192-168-6-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "aws-node",
                "serviceAccountName": "aws-node",
                "terminationGracePeriodSeconds": 10,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/sys/fs/bpf",
                            "type": ""
                        },
                        "name": "bpf-pin-path"
                    },
                    {
                        "hostPath": {
                            "path": "/opt/cni/bin",
                            "type": ""
                        },
                        "name": "cni-bin-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/etc/cni/net.d",
                            "type": ""
                        },
                        "name": "cni-net-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/log/aws-routed-eni",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "log-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/var/run/aws-node",
                            "type": "DirectoryOrCreate"
                        },
                        "name": "run-dir"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "name": "kube-api-access-s7d25",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "50m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:30Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:34Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:34Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://e854129871967f199e2cedd6c8b7d1eff4433a2d3a4788c20f645ac88ef85365",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent:v1.4.0-eksbuild.4",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon/aws-network-policy-agent@sha256:fee85e9760dffe4c6434f591cc1aa5c08cbcd89433bfbd827237e024b234140a",
                        "lastState": {},
                        "name": "aws-eks-nodeagent",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:33Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/sys/fs/bpf",
                                "name": "bpf-pin-path"
                            },
                            {
                                "mountPath": "/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    },
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://a31290a7babf9f07536f7c2d26064d3b663c356e2ec51cb8e20b3b79fd59c4c3",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni@sha256:387a1f13a9d967f800143af657a24fa68c9121f11d5e9eed4753ea9b10166406",
                        "lastState": {},
                        "name": "aws-node",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:32Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/host/etc/cni/net.d",
                                "name": "cni-net-dir"
                            },
                            {
                                "mountPath": "/host/var/log/aws-routed-eni",
                                "name": "log-dir"
                            },
                            {
                                "mountPath": "/var/run/aws-node",
                                "name": "run-dir"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.6.168",
                "hostIPs": [
                    {
                        "ip": "192.168.6.168"
                    }
                ],
                "initContainerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "25m"
                        },
                        "containerID": "containerd://c0866816c79893daace512603835da3dc626cd5b1dbef9886a2e48170c28c0d3",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init:v1.22.4-eksbuild.14",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/amazon-k8s-cni-init@sha256:596bad8a528596ec01fb386dd16910884efd1d790d4590bf5e55821b58bb19a0",
                        "lastState": {},
                        "name": "aws-vpc-cni-init",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "25m"
                            }
                        },
                        "restartCount": 0,
                        "started": false,
                        "state": {
                            "terminated": {
                                "containerID": "containerd://c0866816c79893daace512603835da3dc626cd5b1dbef9886a2e48170c28c0d3",
                                "exitCode": 0,
                                "finishedAt": "2026-12-03T14:15:28Z",
                                "reason": "Completed",
                                "startedAt": "2026-12-03T14:15:28Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/host/opt/cni/bin",
                                "name": "cni-bin-dir"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-s7d25",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.6.168",
                "podIPs": [
                    {
                        "ip": "192.168.6.168"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "28m"
                    }
                },
                "startTime": "2026-12-03T14:15:24Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:10:09Z",
                "generateName": "coredns-68c6bfd965-",
                "generation": 1,
                "labels": {
                    "eks.amazonaws.com/component": "coredns",
                    "k8s-app": "kube-dns",
                    "pod-template-hash": "68c6bfd965",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2a"
                },
                "name": "coredns-68c6bfd965-g6qnz",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "ReplicaSet",
                        "name": "coredns-68c6bfd965",
                        "uid": "2a9c8e0f-17e9-4819-b99f-5a903185bce8"
                    }
                ],
                "resourceVersion": "1890",
                "uid": "c7165b3e-185c-4133-bbb1-17d6646f6ca7"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchExpressions": [
                                        {
                                            "key": "kubernetes.io/os",
                                            "operator": "In",
                                            "values": [
                                                "linux"
                                            ]
                                        },
                                        {
                                            "key": "kubernetes.io/arch",
                                            "operator": "In",
                                            "values": [
                                                "amd64",
                                                "arm64"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    },
                    "podAntiAffinity": {
                        "preferredDuringSchedulingIgnoredDuringExecution": [
                            {
                                "podAffinityTerm": {
                                    "labelSelector": {
                                        "matchExpressions": [
                                            {
                                                "key": "k8s-app",
                                                "operator": "In",
                                                "values": [
                                                    "kube-dns"
                                                ]
                                            }
                                        ]
                                    },
                                    "topologyKey": "kubernetes.io/hostname"
                                },
                                "weight": 100
                            }
                        ]
                    }
                },
                "containers": [
                    {
                        "args": [
                            "-conf",
                            "/etc/coredns/Corefile"
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns:v1.14.7-eksbuild.35",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "failureThreshold": 5,
                            "httpGet": {
                                "path": "/health",
                                "port": 8080,
                                "scheme": "HTTP"
                            },
                            "initialDelaySeconds": 60,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 5
                        },
                        "name": "coredns",
                        "ports": [
                            {
                                "containerPort": 53,
                                "name": "dns",
                                "protocol": "UDP"
                            },
                            {
                                "containerPort": 53,
                                "name": "dns-tcp",
                                "protocol": "TCP"
                            },
                            {
                                "containerPort": 9153,
                                "name": "metrics",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/ready",
                                "port": 8181,
                                "scheme": "HTTP"
                            },
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "resources": {
                            "limits": {
                                "memory": "170Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "70Mi"
                            }
                        },
                        "securityContext": {
                            "allowPrivilegeEscalation": false,
                            "capabilities": {
                                "add": [
                                    "NET_BIND_SERVICE"
                                ],
                                "drop": [
                                    "ALL"
                                ]
                            },
                            "readOnlyRootFilesystem": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/etc/coredns",
                                "name": "config-volume",
                                "readOnly": true
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-4p2s7",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "Default",
                "enableServiceLinks": true,
                "nodeName": "ip-192-168-39-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000000000,
                "priorityClassName": "system-cluster-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "coredns",
                "serviceAccountName": "coredns",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "effect": "NoSchedule",
                        "key": "node-role.kubernetes.io/control-plane"
                    },
                    {
                        "key": "CriticalAddonsOnly",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    }
                ],
                "topologySpreadConstraints": [
                    {
                        "labelSelector": {
                            "matchLabels": {
                                "k8s-app": "kube-dns"
                            }
                        },
                        "maxSkew": 1,
                        "topologyKey": "topology.kubernetes.io/zone",
                        "whenUnsatisfiable": "ScheduleAnyway"
                    }
                ],
                "volumes": [
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "items": [
                                {
                                    "key": "Corefile",
                                    "path": "Corefile"
                                }
                            ],
                            "name": "coredns"
                        },
                        "name": "config-volume"
                    },
                    {
                        "name": "kube-api-access-4p2s7",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m",
                    "memory": "70Mi"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:27Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:27Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m",
                            "memory": "70Mi"
                        },
                        "containerID": "containerd://7d8e3eab17bca1ac4a08082d68fdcca16ef00d09ced42de4338db2e4e2986081",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns:v1.14.7-eksbuild.35",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns@sha256:d5c0cd9c24bea80df79881c040c4eb09d41074c1887fb47fdb53ff3e2f00a1c4",
                        "lastState": {},
                        "name": "coredns",
                        "ready": true,
                        "resources": {
                            "limits": {
                                "memory": "170Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "70Mi"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:26Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 65532,
                                "supplementalGroups": [
                                    65532
                                ],
                                "uid": 65532
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/etc/coredns",
                                "name": "config-volume",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-4p2s7",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.39.168",
                "hostIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.55.43",
                "podIPs": [
                    {
                        "ip": "192.168.55.43"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "limits": {
                        "memory": "170Mi"
                    },
                    "requests": {
                        "cpu": "79m",
                        "memory": "70Mi"
                    }
                },
                "startTime": "2026-12-03T14:15:25Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:10:09Z",
                "generateName": "coredns-68c6bfd965-",
                "generation": 1,
                "labels": {
                    "eks.amazonaws.com/component": "coredns",
                    "k8s-app": "kube-dns",
                    "pod-template-hash": "68c6bfd965",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2a"
                },
                "name": "coredns-68c6bfd965-q4f9x",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "ReplicaSet",
                        "name": "coredns-68c6bfd965",
                        "uid": "2a9c8e0f-17e9-4819-b99f-5a903185bce8"
                    }
                ],
                "resourceVersion": "1889",
                "uid": "e157c82d-a455-4895-b7b7-bac3ee99c51d"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchExpressions": [
                                        {
                                            "key": "kubernetes.io/os",
                                            "operator": "In",
                                            "values": [
                                                "linux"
                                            ]
                                        },
                                        {
                                            "key": "kubernetes.io/arch",
                                            "operator": "In",
                                            "values": [
                                                "amd64",
                                                "arm64"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    },
                    "podAntiAffinity": {
                        "preferredDuringSchedulingIgnoredDuringExecution": [
                            {
                                "podAffinityTerm": {
                                    "labelSelector": {
                                        "matchExpressions": [
                                            {
                                                "key": "k8s-app",
                                                "operator": "In",
                                                "values": [
                                                    "kube-dns"
                                                ]
                                            }
                                        ]
                                    },
                                    "topologyKey": "kubernetes.io/hostname"
                                },
                                "weight": 100
                            }
                        ]
                    }
                },
                "containers": [
                    {
                        "args": [
                            "-conf",
                            "/etc/coredns/Corefile"
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns:v1.14.7-eksbuild.35",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "failureThreshold": 5,
                            "httpGet": {
                                "path": "/health",
                                "port": 8080,
                                "scheme": "HTTP"
                            },
                            "initialDelaySeconds": 60,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 5
                        },
                        "name": "coredns",
                        "ports": [
                            {
                                "containerPort": 53,
                                "name": "dns",
                                "protocol": "UDP"
                            },
                            {
                                "containerPort": 53,
                                "name": "dns-tcp",
                                "protocol": "TCP"
                            },
                            {
                                "containerPort": 9153,
                                "name": "metrics",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/ready",
                                "port": 8181,
                                "scheme": "HTTP"
                            },
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "resources": {
                            "limits": {
                                "memory": "170Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "70Mi"
                            }
                        },
                        "securityContext": {
                            "allowPrivilegeEscalation": false,
                            "capabilities": {
                                "add": [
                                    "NET_BIND_SERVICE"
                                ],
                                "drop": [
                                    "ALL"
                                ]
                            },
                            "readOnlyRootFilesystem": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/etc/coredns",
                                "name": "config-volume",
                                "readOnly": true
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-h9gvc",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "Default",
                "enableServiceLinks": true,
                "nodeName": "ip-192-168-39-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000000000,
                "priorityClassName": "system-cluster-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "coredns",
                "serviceAccountName": "coredns",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "effect": "NoSchedule",
                        "key": "node-role.kubernetes.io/control-plane"
                    },
                    {
                        "key": "CriticalAddonsOnly",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    }
                ],
                "topologySpreadConstraints": [
                    {
                        "labelSelector": {
                            "matchLabels": {
                                "k8s-app": "kube-dns"
                            }
                        },
                        "maxSkew": 1,
                        "topologyKey": "topology.kubernetes.io/zone",
                        "whenUnsatisfiable": "ScheduleAnyway"
                    }
                ],
                "volumes": [
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "items": [
                                {
                                    "key": "Corefile",
                                    "path": "Corefile"
                                }
                            ],
                            "name": "coredns"
                        },
                        "name": "config-volume"
                    },
                    {
                        "name": "kube-api-access-h9gvc",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m",
                    "memory": "70Mi"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:27Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:27Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m",
                            "memory": "70Mi"
                        },
                        "containerID": "containerd://410722b51bd762bc3b0bbd162495438fea034eb4dcf1f41aff4a36597fcdf73c",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns:v1.14.7-eksbuild.35",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/coredns@sha256:d5c0cd9c24bea80df79881c040c4eb09d41074c1887fb47fdb53ff3e2f00a1c4",
                        "lastState": {},
                        "name": "coredns",
                        "ready": true,
                        "resources": {
                            "limits": {
                                "memory": "170Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "70Mi"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:26Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 65532,
                                "supplementalGroups": [
                                    65532
                                ],
                                "uid": 65532
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/etc/coredns",
                                "name": "config-volume",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-h9gvc",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.39.168",
                "hostIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.44.218",
                "podIPs": [
                    {
                        "ip": "192.168.44.218"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "limits": {
                        "memory": "170Mi"
                    },
                    "requests": {
                        "cpu": "79m",
                        "memory": "70Mi"
                    }
                },
                "startTime": "2026-12-03T14:15:25Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:24Z",
                "generateName": "kube-proxy-",
                "generation": 1,
                "labels": {
                    "controller-revision-hash": "cc59485fb",
                    "k8s-app": "kube-proxy",
                    "pod-template-generation": "1"
                },
                "name": "kube-proxy-5kzbc",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "kube-proxy",
                        "uid": "6875a67e-04df-43e9-b79f-70572cb35ba0"
                    }
                ],
                "resourceVersion": "2249",
                "uid": "630a04a1-6308-41aa-9a00-673d19950b38"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-6-168.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "command": [
                            "kube-proxy",
                            "--v=2",
                            "--config=/var/lib/kube-proxy-config/config",
                            "--hostname-override=$(NODE_NAME)"
                        ],
                        "env": [
                            {
                                "name": "NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "kube-proxy",
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-r9w6q",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "nodeName": "ip-192-168-6-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "kube-proxy",
                "serviceAccountName": "kube-proxy",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/var/log",
                            "type": ""
                        },
                        "name": "varlog"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "hostPath": {
                            "path": "/lib/modules",
                            "type": ""
                        },
                        "name": "lib-modules"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy"
                        },
                        "name": "kubeconfig"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy-config"
                        },
                        "name": "config"
                    },
                    {
                        "name": "kube-api-access-r9w6q",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:25Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:28Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:28Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m"
                        },
                        "containerID": "containerd://4bf4d530ee87e060f81ed5b36d1bb7baef45c6fd3499c097bec2c96c243b06cf",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                        "lastState": {},
                        "name": "kube-proxy",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:28Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-r9w6q",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.6.168",
                "hostIPs": [
                    {
                        "ip": "192.168.6.168"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.6.168",
                "podIPs": [
                    {
                        "ip": "192.168.6.168"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "79m"
                    }
                },
                "startTime": "2026-12-03T14:15:24Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:26Z",
                "generateName": "kube-proxy-",
                "generation": 1,
                "labels": {
                    "controller-revision-hash": "cc59485fb",
                    "k8s-app": "kube-proxy",
                    "pod-template-generation": "1"
                },
                "name": "kube-proxy-tgbp9",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "kube-proxy",
                        "uid": "6875a67e-04df-43e9-b79f-70572cb35ba0"
                    }
                ],
                "resourceVersion": "2253",
                "uid": "61f0f179-eaa0-4701-8aef-f5101dd02fb3"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-66-208.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "command": [
                            "kube-proxy",
                            "--v=2",
                            "--config=/var/lib/kube-proxy-config/config",
                            "--hostname-override=$(NODE_NAME)"
                        ],
                        "env": [
                            {
                                "name": "NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "kube-proxy",
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-p74t9",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "nodeName": "ip-192-168-66-208.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "kube-proxy",
                "serviceAccountName": "kube-proxy",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/var/log",
                            "type": ""
                        },
                        "name": "varlog"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "hostPath": {
                            "path": "/lib/modules",
                            "type": ""
                        },
                        "name": "lib-modules"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy"
                        },
                        "name": "kubeconfig"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy-config"
                        },
                        "name": "config"
                    },
                    {
                        "name": "kube-api-access-p74t9",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:24Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:26Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:26Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:26Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m"
                        },
                        "containerID": "containerd://95e93911613dac6dec9ee963743b3fffd5090715ea4ea2cec2a58fb7a406fe82",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                        "lastState": {},
                        "name": "kube-proxy",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:26Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-p74t9",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.66.208",
                "hostIPs": [
                    {
                        "ip": "192.168.66.208"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.66.208",
                "podIPs": [
                    {
                        "ip": "192.168.66.208"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "79m"
                    }
                },
                "startTime": "2026-12-03T14:15:24Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:15:15Z",
                "generateName": "kube-proxy-",
                "generation": 1,
                "labels": {
                    "controller-revision-hash": "cc59485fb",
                    "k8s-app": "kube-proxy",
                    "pod-template-generation": "1"
                },
                "name": "kube-proxy-zkdms",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "DaemonSet",
                        "name": "kube-proxy",
                        "uid": "6875a67e-04df-43e9-b79f-70572cb35ba0"
                    }
                ],
                "resourceVersion": "2145",
                "uid": "f9875abb-1332-4473-ba99-6c5665fe6285"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchFields": [
                                        {
                                            "key": "metadata.name",
                                            "operator": "In",
                                            "values": [
                                                "ip-192-168-39-168.ap-south-2.compute.internal"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    }
                },
                "containers": [
                    {
                        "command": [
                            "kube-proxy",
                            "--v=2",
                            "--config=/var/lib/kube-proxy-config/config",
                            "--hostname-override=$(NODE_NAME)"
                        ],
                        "env": [
                            {
                                "name": "NODE_NAME",
                                "valueFrom": {
                                    "fieldRef": {
                                        "apiVersion": "v1",
                                        "fieldPath": "spec.nodeName"
                                    }
                                }
                            }
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imagePullPolicy": "IfNotPresent",
                        "name": "kube-proxy",
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "securityContext": {
                            "privileged": true
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gchcz",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "hostNetwork": true,
                "nodeName": "ip-192-168-39-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000001000,
                "priorityClassName": "system-node-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "kube-proxy",
                "serviceAccountName": "kube-proxy",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/disk-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/memory-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/pid-pressure",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/unschedulable",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoSchedule",
                        "key": "node.kubernetes.io/network-unavailable",
                        "operator": "Exists"
                    }
                ],
                "volumes": [
                    {
                        "hostPath": {
                            "path": "/var/log",
                            "type": ""
                        },
                        "name": "varlog"
                    },
                    {
                        "hostPath": {
                            "path": "/run/xtables.lock",
                            "type": "FileOrCreate"
                        },
                        "name": "xtables-lock"
                    },
                    {
                        "hostPath": {
                            "path": "/lib/modules",
                            "type": ""
                        },
                        "name": "lib-modules"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy"
                        },
                        "name": "kubeconfig"
                    },
                    {
                        "configMap": {
                            "defaultMode": 420,
                            "name": "kube-proxy-config"
                        },
                        "name": "config"
                    },
                    {
                        "name": "kube-api-access-gchcz",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:13Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:13Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:15:15Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m"
                        },
                        "containerID": "containerd://970732de8d875478f17811afbcde6fe527c3658016dd60438008945a6fd82c85",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy:v1.37.0-eksbuild.39",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/kube-proxy@sha256:aaaf454e9234bdc2c835fb3405171aef86342bb0bb0fed47b68cca14e8f10c6f",
                        "lastState": {},
                        "name": "kube-proxy",
                        "ready": true,
                        "resources": {
                            "requests": {
                                "cpu": "100m"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:15:15Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 0
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/var/log",
                                "name": "varlog"
                            },
                            {
                                "mountPath": "/run/xtables.lock",
                                "name": "xtables-lock"
                            },
                            {
                                "mountPath": "/lib/modules",
                                "name": "lib-modules",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy/",
                                "name": "kubeconfig"
                            },
                            {
                                "mountPath": "/var/lib/kube-proxy-config/",
                                "name": "config"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-gchcz",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.39.168",
                "hostIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.39.168",
                "podIPs": [
                    {
                        "ip": "192.168.39.168"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "requests": {
                        "cpu": "79m"
                    }
                },
                "startTime": "2026-12-03T14:15:13Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:16:07Z",
                "generateName": "metrics-server-75b686789c-",
                "generation": 1,
                "labels": {
                    "app.kubernetes.io/instance": "metrics-server",
                    "app.kubernetes.io/name": "metrics-server",
                    "pod-template-hash": "75b686789c",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2b"
                },
                "name": "metrics-server-75b686789c-sn4rg",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "ReplicaSet",
                        "name": "metrics-server-75b686789c",
                        "uid": "538ffa2b-e8dd-45e6-aeb4-bb324ba80667"
                    }
                ],
                "resourceVersion": "2189",
                "uid": "b831ab9a-9404-4d33-b7ad-ba0b24242705"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchExpressions": [
                                        {
                                            "key": "kubernetes.io/os",
                                            "operator": "In",
                                            "values": [
                                                "linux"
                                            ]
                                        },
                                        {
                                            "key": "kubernetes.io/arch",
                                            "operator": "In",
                                            "values": [
                                                "amd64",
                                                "arm64"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    },
                    "podAntiAffinity": {
                        "preferredDuringSchedulingIgnoredDuringExecution": [
                            {
                                "podAffinityTerm": {
                                    "labelSelector": {
                                        "matchExpressions": [
                                            {
                                                "key": "app.kubernetes.io/name",
                                                "operator": "In",
                                                "values": [
                                                    "metrics-server"
                                                ]
                                            }
                                        ]
                                    },
                                    "topologyKey": "kubernetes.io/hostname"
                                },
                                "weight": 100
                            }
                        ]
                    }
                },
                "containers": [
                    {
                        "args": [
                            "--secure-port=10251",
                            "--cert-dir=/tmp",
                            "--kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname",
                            "--kubelet-use-node-status-port",
                            "--metric-resolution=15s"
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/livez",
                                "port": "https",
                                "scheme": "HTTPS"
                            },
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "name": "metrics-server",
                        "ports": [
                            {
                                "containerPort": 10251,
                                "name": "https",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/readyz",
                                "port": "https",
                                "scheme": "HTTPS"
                            },
                            "initialDelaySeconds": 20,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "resources": {
                            "limits": {
                                "memory": "400Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "200Mi"
                            }
                        },
                        "securityContext": {
                            "allowPrivilegeEscalation": false,
                            "capabilities": {
                                "drop": [
                                    "ALL"
                                ]
                            },
                            "readOnlyRootFilesystem": true,
                            "runAsNonRoot": true,
                            "runAsUser": 1000,
                            "seccompProfile": {
                                "type": "RuntimeDefault"
                            }
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/tmp",
                                "name": "tmp"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-wfsx7",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "nodeName": "ip-192-168-66-208.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000000000,
                "priorityClassName": "system-cluster-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "metrics-server",
                "serviceAccountName": "metrics-server",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "key": "CriticalAddonsOnly",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    }
                ],
                "topologySpreadConstraints": [
                    {
                        "labelSelector": {
                            "matchLabels": {
                                "app.kubernetes.io/instance": "metrics-server",
                                "app.kubernetes.io/name": "metrics-server"
                            }
                        },
                        "maxSkew": 1,
                        "topologyKey": "topology.kubernetes.io/zone",
                        "whenUnsatisfiable": "ScheduleAnyway"
                    }
                ],
                "volumes": [
                    {
                        "emptyDir": {},
                        "name": "tmp"
                    },
                    {
                        "name": "kube-api-access-wfsx7",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m",
                    "memory": "200Mi"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:30Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:30Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m",
                            "memory": "200Mi"
                        },
                        "containerID": "containerd://d151d10bd287c5d55e176404ae89fd01499152dee99091ffb2edec893caf5cdf",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server@sha256:3128478ad09bb9626029c2b65eae4a94ece45a043a3a00e49e16d24e78427287",
                        "lastState": {},
                        "name": "metrics-server",
                        "ready": true,
                        "resources": {
                            "limits": {
                                "memory": "400Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "200Mi"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:16:08Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 1000
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/tmp",
                                "name": "tmp"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-wfsx7",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.66.208",
                "hostIPs": [
                    {
                        "ip": "192.168.66.208"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.88.171",
                "podIPs": [
                    {
                        "ip": "192.168.88.171"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "limits": {
                        "memory": "400Mi"
                    },
                    "requests": {
                        "cpu": "79m",
                        "memory": "200Mi"
                    }
                },
                "startTime": "2026-12-03T14:16:07Z"
            }
        },
        {
            "apiVersion": "v1",
            "kind": "Pod",
            "metadata": {
                "creationTimestamp": "2026-12-03T14:16:07Z",
                "generateName": "metrics-server-75b686789c-",
                "generation": 1,
                "labels": {
                    "app.kubernetes.io/instance": "metrics-server",
                    "app.kubernetes.io/name": "metrics-server",
                    "pod-template-hash": "75b686789c",
                    "topology.kubernetes.io/region": "ap-south-2",
                    "topology.kubernetes.io/zone": "ap-south-2c"
                },
                "name": "metrics-server-75b686789c-w2f4j",
                "namespace": "kube-system",
                "ownerReferences": [
                    {
                        "apiVersion": "apps/v1",
                        "blockOwnerDeletion": true,
                        "controller": true,
                        "kind": "ReplicaSet",
                        "name": "metrics-server-75b686789c",
                        "uid": "538ffa2b-e8dd-45e6-aeb4-bb324ba80667"
                    }
                ],
                "resourceVersion": "2179",
                "uid": "27a5cda2-2e43-4151-ac2c-f111e3727ad4"
            },
            "spec": {
                "affinity": {
                    "nodeAffinity": {
                        "requiredDuringSchedulingIgnoredDuringExecution": {
                            "nodeSelectorTerms": [
                                {
                                    "matchExpressions": [
                                        {
                                            "key": "kubernetes.io/os",
                                            "operator": "In",
                                            "values": [
                                                "linux"
                                            ]
                                        },
                                        {
                                            "key": "kubernetes.io/arch",
                                            "operator": "In",
                                            "values": [
                                                "amd64",
                                                "arm64"
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    },
                    "podAntiAffinity": {
                        "preferredDuringSchedulingIgnoredDuringExecution": [
                            {
                                "podAffinityTerm": {
                                    "labelSelector": {
                                        "matchExpressions": [
                                            {
                                                "key": "app.kubernetes.io/name",
                                                "operator": "In",
                                                "values": [
                                                    "metrics-server"
                                                ]
                                            }
                                        ]
                                    },
                                    "topologyKey": "kubernetes.io/hostname"
                                },
                                "weight": 100
                            }
                        ]
                    }
                },
                "containers": [
                    {
                        "args": [
                            "--secure-port=10251",
                            "--cert-dir=/tmp",
                            "--kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname",
                            "--kubelet-use-node-status-port",
                            "--metric-resolution=15s"
                        ],
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2",
                        "imagePullPolicy": "IfNotPresent",
                        "livenessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/livez",
                                "port": "https",
                                "scheme": "HTTPS"
                            },
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "name": "metrics-server",
                        "ports": [
                            {
                                "containerPort": 10251,
                                "name": "https",
                                "protocol": "TCP"
                            }
                        ],
                        "readinessProbe": {
                            "failureThreshold": 3,
                            "httpGet": {
                                "path": "/readyz",
                                "port": "https",
                                "scheme": "HTTPS"
                            },
                            "initialDelaySeconds": 20,
                            "periodSeconds": 10,
                            "successThreshold": 1,
                            "timeoutSeconds": 1
                        },
                        "resources": {
                            "limits": {
                                "memory": "400Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "200Mi"
                            }
                        },
                        "securityContext": {
                            "allowPrivilegeEscalation": false,
                            "capabilities": {
                                "drop": [
                                    "ALL"
                                ]
                            },
                            "readOnlyRootFilesystem": true,
                            "runAsNonRoot": true,
                            "runAsUser": 1000,
                            "seccompProfile": {
                                "type": "RuntimeDefault"
                            }
                        },
                        "terminationMessagePath": "/dev/termination-log",
                        "terminationMessagePolicy": "File",
                        "volumeMounts": [
                            {
                                "mountPath": "/tmp",
                                "name": "tmp"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-5rzqt",
                                "readOnly": true
                            }
                        ]
                    }
                ],
                "dnsPolicy": "ClusterFirst",
                "enableServiceLinks": true,
                "nodeName": "ip-192-168-6-168.ap-south-2.compute.internal",
                "preemptionPolicy": "PreemptLowerPriority",
                "priority": 2000000000,
                "priorityClassName": "system-cluster-critical",
                "restartPolicy": "Always",
                "schedulerName": "default-scheduler",
                "securityContext": {},
                "serviceAccount": "metrics-server",
                "serviceAccountName": "metrics-server",
                "terminationGracePeriodSeconds": 30,
                "tolerations": [
                    {
                        "key": "CriticalAddonsOnly",
                        "operator": "Exists"
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/not-ready",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    },
                    {
                        "effect": "NoExecute",
                        "key": "node.kubernetes.io/unreachable",
                        "operator": "Exists",
                        "tolerationSeconds": 300
                    }
                ],
                "topologySpreadConstraints": [
                    {
                        "labelSelector": {
                            "matchLabels": {
                                "app.kubernetes.io/instance": "metrics-server",
                                "app.kubernetes.io/name": "metrics-server"
                            }
                        },
                        "maxSkew": 1,
                        "topologyKey": "topology.kubernetes.io/zone",
                        "whenUnsatisfiable": "ScheduleAnyway"
                    }
                ],
                "volumes": [
                    {
                        "emptyDir": {},
                        "name": "tmp"
                    },
                    {
                        "name": "kube-api-access-5rzqt",
                        "projected": {
                            "defaultMode": 420,
                            "sources": [
                                {
                                    "serviceAccountToken": {
                                        "expirationSeconds": 3607,
                                        "path": "token"
                                    }
                                },
                                {
                                    "configMap": {
                                        "items": [
                                            {
                                                "key": "ca.crt",
                                                "path": "ca.crt"
                                            }
                                        ],
                                        "name": "kube-root-ca.crt"
                                    }
                                },
                                {
                                    "downwardAPI": {
                                        "items": [
                                            {
                                                "fieldRef": {
                                                    "apiVersion": "v1",
                                                    "fieldPath": "metadata.namespace"
                                                },
                                                "path": "namespace"
                                            }
                                        ]
                                    }
                                }
                            ]
                        }
                    }
                ]
            },
            "status": {
                "allocatedResources": {
                    "cpu": "100m",
                    "memory": "200Mi"
                },
                "conditions": [
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodReadyToStartContainers"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Initialized"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:29Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "Ready"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:29Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "ContainersReady"
                    },
                    {
                        "lastProbeTime": null,
                        "lastTransitionTime": "2026-12-03T14:16:07Z",
                        "observedGeneration": 1,
                        "status": "True",
                        "type": "PodScheduled"
                    }
                ],
                "containerStatuses": [
                    {
                        "allocatedResources": {
                            "cpu": "100m",
                            "memory": "200Mi"
                        },
                        "containerID": "containerd://580cdf7464d28f624632eedf6a10a293e33098726063052eabf0314da3182eda",
                        "image": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server:v0.9.1-eksbuild.2",
                        "imageID": "900889452093.dkr.ecr.ap-south-2.amazonaws.com/eks/metrics-server@sha256:3128478ad09bb9626029c2b65eae4a94ece45a043a3a00e49e16d24e78427287",
                        "lastState": {},
                        "name": "metrics-server",
                        "ready": true,
                        "resources": {
                            "limits": {
                                "memory": "400Mi"
                            },
                            "requests": {
                                "cpu": "100m",
                                "memory": "200Mi"
                            }
                        },
                        "restartCount": 0,
                        "started": true,
                        "state": {
                            "running": {
                                "startedAt": "2026-12-03T14:16:08Z"
                            }
                        },
                        "user": {
                            "linux": {
                                "gid": 0,
                                "supplementalGroups": [
                                    0
                                ],
                                "uid": 1000
                            }
                        },
                        "volumeMounts": [
                            {
                                "mountPath": "/tmp",
                                "name": "tmp"
                            },
                            {
                                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                                "name": "kube-api-access-5rzqt",
                                "readOnly": true,
                                "recursiveReadOnly": "Disabled"
                            }
                        ]
                    }
                ],
                "hostIP": "192.168.6.168",
                "hostIPs": [
                    {
                        "ip": "192.168.6.168"
                    }
                ],
                "observedGeneration": 1,
                "phase": "Running",
                "podIP": "192.168.29.109",
                "podIPs": [
                    {
                        "ip": "192.168.29.109"
                    }
                ],
                "qosClass": "Burstable",
                "resources": {
                    "limits": {
                        "memory": "400Mi"
                    },
                    "requests": {
                        "cpu": "79m",
                        "memory": "200Mi"
                    }
                },
                "startTime": "2026-12-03T14:16:07Z"
            }
        }
    ],
    "kind": "List",
    "metadata": {
        "resourceVersion": ""
    }
}
```