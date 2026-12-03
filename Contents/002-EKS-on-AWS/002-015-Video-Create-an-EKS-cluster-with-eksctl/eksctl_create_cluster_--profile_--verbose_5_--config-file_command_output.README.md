#### Command
```bash
eksctl create cluster --profile --verbose --config-file
```
#### Command output
```bash
Error: loading config file "/run/media/ramumsrk/ata_1_0_TiB/LinkedIn-Learning/EKS-Elastic-Kubernetes-Service/Running-Kubernetes-on-AWS-EKS/Contents/002-EKS-on-AWS/002-015-Video-Create-an-EKS-cluster-with-eksctl/cluster.yaml": no kind "ClusterConfig" is registered for version "eksctl.io/v1alpha3" in scheme "pkg/runtime/scheme.go:111"
```
#### Command output
```bash
2026-12-03 19:23:17 [▶]  Setting credentials expiry window to 30 minutes
2026-12-03 19:23:18 [▶]  role ARN for the current session is "arn:aws:iam::060077937633:user/Kim-Schlesinger"
2026-12-03 19:23:18 [ℹ]  eksctl version 0.232.0
2026-12-03 19:23:18 [ℹ]  using region ap-south-2
2026-12-03 19:23:18 [▶]  determining availability zones
2026-12-03 19:23:19 [ℹ]  setting availability zones to [ap-south-2a ap-south-2c ap-south-2b]
2026-12-03 19:23:19 [▶]  VPC CIDR (192.168.0.0/16) was divided into 8 subnets [192.168.0.0/19 192.168.32.0/19 192.168.64.0/19 192.168.96.0/19 192.168.128.0/19 192.168.160.0/19 192.168.192.0/19 192.168.224.0/19]
2026-12-03 19:23:19 [ℹ]  subnets for ap-south-2a - public:192.168.0.0/19 private:192.168.96.0/19
2026-12-03 19:23:19 [ℹ]  subnets for ap-south-2c - public:192.168.32.0/19 private:192.168.128.0/19
2026-12-03 19:23:19 [ℹ]  subnets for ap-south-2b - public:192.168.64.0/19 private:192.168.160.0/19
2026-12-03 19:23:19 [▶]  resolving AMI using SSM Parameter resolver for region ap-south-2, instanceType m7i-flex.large and imageFamily AmazonLinux2023
2026-12-03 19:23:19 [ℹ]  nodegroup "first-node-group" will use "ami-05e1e6821a00322fd" [AmazonLinux2023/1.37]
2026-12-03 19:23:19 [!]  Auto Mode will be enabled by default in an upcoming release of eksctl. This means managed node groups and managed networking add-ons will no longer be created by default. To maintain current behavior, explicitly set 'autoModeConfig.enabled: false' in your cluster configuration. Learn more: https://eksctl.io/usage/auto-mode/
2026-12-03 19:23:19 [ℹ]  using Kubernetes version 1.37
2026-12-03 19:23:19 [ℹ]  creating EKS cluster "first-cluster" in "ap-south-2" region with un-managed nodes
2026-12-03 19:23:19 [▶]  cfg.json = \
{
    "kind": "ClusterConfig",
    "apiVersion": "eksctl.io/v1alpha5",
    "metadata": {
        "name": "first-cluster",
        "region": "ap-south-2",
        "version": "1.37",
        "tags": {
            "name": "running-kubernetes-on-aws-eks"
        }
    },
    "iam": {
        "withOIDC": false,
        "vpcResourceControllerPolicy": true
    },
    "accessConfig": {
        "authenticationMode": "API_AND_CONFIG_MAP"
    },
    "vpc": {
        "cidr": "192.168.0.0/16",
        "subnets": {
            "private": {
                "ap-south-2a": {
                    "az": "ap-south-2a",
                    "cidr": "192.168.96.0/19"
                },
                "ap-south-2b": {
                    "az": "ap-south-2b",
                    "cidr": "192.168.160.0/19"
                },
                "ap-south-2c": {
                    "az": "ap-south-2c",
                    "cidr": "192.168.128.0/19"
                }
            },
            "public": {
                "ap-south-2a": {
                    "az": "ap-south-2a",
                    "cidr": "192.168.0.0/19"
                },
                "ap-south-2b": {
                    "az": "ap-south-2b",
                    "cidr": "192.168.64.0/19"
                },
                "ap-south-2c": {
                    "az": "ap-south-2c",
                    "cidr": "192.168.32.0/19"
                }
            }
        },
        "manageSharedNodeSecurityGroupRules": true,
        "autoAllocateIPv6": false,
        "nat": {
            "gateway": "Single"
        },
        "clusterEndpoints": {
            "privateAccess": false,
            "publicAccess": true
        }
    },
    "addonsConfig": {},
    "privateCluster": {
        "enabled": false,
        "skipEndpointCreation": false
    },
    "nodeGroups": [
        {
            "name": "first-node-group",
            "amiFamily": "AmazonLinux2023",
            "instanceType": "m7i-flex.large",
            "desiredCapacity": 3,
            "volumeSize": 80,
            "ssh": {
                "allow": false
            },
            "labels": {
                "alpha.eksctl.io/cluster-name": "first-cluster",
                "alpha.eksctl.io/nodegroup-name": "first-node-group"
            },
            "privateNetworking": false,
            "iam": {
                "withAddonPolicies": {
                    "imageBuilder": false,
                    "autoScaler": false,
                    "externalDNS": false,
                    "certManager": false,
                    "appMesh": null,
                    "appMeshPreview": null,
                    "ebs": false,
                    "fsx": false,
                    "efs": false,
                    "awsLoadBalancerController": false,
                    "albIngress": false,
                    "xRay": false,
                    "cloudWatch": false
                }
            },
            "ami": "ami-05e1e6821a00322fd",
            "securityGroups": {
                "withShared": true,
                "withLocal": true
            },
            "volumeType": "gp3",
            "volumeName": "/dev/xvda",
            "volumeEncrypted": false,
            "volumeIOPS": 3000,
            "volumeThroughput": 125,
            "disableIMDSv1": true,
            "disablePodIMDS": false,
            "instanceSelector": {},
            "containerRuntime": "containerd"
        }
    ],
    "availabilityZones": [
        "ap-south-2a",
        "ap-south-2c",
        "ap-south-2b"
    ]
}

2026-12-03 19:23:19 [ℹ]  1 nodegroup (first-node-group) was included (based on the include/exclude rules)
2026-12-03 19:23:19 [ℹ]  will create a CloudFormation stack for cluster itself and 1 nodegroup stack(s)
2026-12-03 19:23:19 [ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=ap-south-2 --cluster=first-cluster'
2026-12-03 19:23:19 [ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "first-cluster" in "ap-south-2"
2026-12-03 19:23:19 [ℹ]  CloudWatch logging will not be enabled for cluster "first-cluster" in "ap-south-2"
2026-12-03 19:23:19 [ℹ]  you can enable it with 'eksctl utils update-cluster-logging --enable-types={SPECIFY-YOUR-LOG-TYPES-HERE (e.g. all)} --region=ap-south-2 --cluster=first-cluster'
2026-12-03 19:23:19 [ℹ]  default addons kube-proxy, coredns, metrics-server, vpc-cni were not specified, will install them as EKS addons
2026-12-03 19:23:19 [ℹ]  
2 sequential tasks: { create cluster control plane "first-cluster", 
    2 sequential sub-tasks: { 
        2 sequential sub-tasks: { 
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create nodegroup "first-node-group",
    } 
}
2026-12-03 19:23:19 [▶]  started task: create cluster control plane "first-cluster"
2026-12-03 19:23:19 [ℹ]  building cluster stack "eksctl-first-cluster-cluster"
2026-12-03 19:23:19 [▶]  skipping security group tagging for cluster "first-cluster": neither Karpenter configuration nor karpenter.sh/discovery tag found
2026-12-03 19:23:19 [▶]  CreateStackInput = &cloudformation.CreateStackInput{StackName:(*string)(0x2392af019270), Capabilities:[]types.Capability{"CAPABILITY_IAM"}, ClientRequestToken:(*string)(nil), DeploymentConfig:(*types.DeploymentConfig)(nil), DisableRollback:(*bool)(0x2392ae720538), DisableValidation:(*bool)(nil), EnableTerminationProtection:(*bool)(0x2392ae720539), NotificationARNs:[]string(nil), OnFailure:"", Parameters:[]types.Parameter(nil), ResourceTypes:[]string(nil), RetainExceptOnCreate:(*bool)(nil), RoleARN:(*string)(nil), RollbackConfiguration:(*types.RollbackConfiguration)(nil), StackPolicyBody:(*string)(nil), StackPolicyURL:(*string)(nil), Tags:[]types.Tag{types.Tag{Key:(*string)(0x2392ae4f7440), Value:(*string)(0x2392ae4f7450), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2392ae4f7460), Value:(*string)(0x2392ae4f7470), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2392ae4f7480), Value:(*string)(0x2392ae4f7490), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2392ae4f74a0), Value:(*string)(0x2392ae4f74b0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2392aef550d0), Value:(*string)(0x2392aef550e0), noSmithyDocumentSerde:document.NoSerde{}}}, TemplateBody:(*string)(0x2392aef550f0), TemplateURL:(*string)(nil), TimeoutInMinutes:(*int32)(nil), noSmithyDocumentSerde:document.NoSerde{}}
2026-12-03 19:23:19 [ℹ]  deploying stack "eksctl-first-cluster-cluster"
2026-12-03 19:23:49 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:23:49 [✖]  unexpected status "ROLLBACK_COMPLETE" while waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:23:49 [✖]  unexpected status "ROLLBACK_COMPLETE" while waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:23:49 [ℹ]  fetching stack events in attempt to troubleshoot the root cause of the failure
2026-12-03 19:23:49 [▶]  AWS::CloudFormation::Stack/eksctl-first-cluster-cluster: ROLLBACK_COMPLETE
2026-12-03 19:23:49 [▶]  AWS::EC2::VPC/VPC: DELETE_COMPLETE
2026-12-03 19:23:49 [▶]  AWS::EC2::EIP/NATIP: DELETE_COMPLETE
2026-12-03 19:23:49 [▶]  AWS::EC2::InternetGateway/InternetGateway: DELETE_COMPLETE
2026-12-03 19:23:49 [▶]  AWS::IAM::Role/ServiceRole: DELETE_COMPLETE
2026-12-03 19:23:49 [!]  AWS::IAM::Role/ServiceRole: DELETE_IN_PROGRESS – "The role with name eksctl-first-cluster-cluster-ServiceRole-AnCOcuxhfCBY cannot be found. (Service: Iam, Status Code: 404, Request ID: c836d8d2-6260-4b9f-bdd7-13a02a0cd031) (SDK Attempt Count: 1)"
2026-12-03 19:23:49 [!]  AWS::EC2::EIP/NATIP: DELETE_IN_PROGRESS
2026-12-03 19:23:49 [!]  AWS::IAM::Role/ServiceRole: DELETE_IN_PROGRESS
2026-12-03 19:23:49 [!]  AWS::EC2::InternetGateway/InternetGateway: DELETE_IN_PROGRESS
2026-12-03 19:23:49 [!]  AWS::EC2::VPC/VPC: DELETE_IN_PROGRESS
2026-12-03 19:23:49 [▶]  AWS::CloudFormation::Stack/eksctl-first-cluster-cluster: ROLLBACK_IN_PROGRESS – "The following resource(s) failed to create: [InternetGateway, ServiceRole, NATIP, VPC]. Rollback requested by user."
2026-12-03 19:23:49 [✖]  AWS::EC2::InternetGateway/InternetGateway: CREATE_FAILED – "Resource creation cancelled"
2026-12-03 19:23:49 [✖]  AWS::EC2::VPC/VPC: CREATE_FAILED – "Resource creation cancelled"
2026-12-03 19:23:49 [✖]  AWS::EC2::EIP/NATIP: CREATE_FAILED – "Resource creation cancelled"
2026-12-03 19:23:49 [▶]  AWS::EC2::VPC/VPC: CREATE_IN_PROGRESS – "Resource creation Initiated"
2026-12-03 19:23:49 [▶]  AWS::EC2::EIP/NATIP: CREATE_IN_PROGRESS – "Resource creation Initiated"
2026-12-03 19:23:49 [✖]  AWS::IAM::Role/ServiceRole: CREATE_FAILED – "Resource handler returned message: \"Duplicate tag keys found. Please note that Tag keys are case insensitive. (Service: Iam, Status Code: 400, Request ID: 7ce41ead-277d-4ebf-aac0-d8607e833bba) (SDK Attempt Count: 1)\" (RequestToken: cedeb559-663e-7bac-fff5-b32f0e6d01f2, HandlerErrorCode: InvalidRequest)"
2026-12-03 19:23:49 [▶]  AWS::EC2::InternetGateway/InternetGateway: CREATE_IN_PROGRESS – "Resource creation Initiated"
2026-12-03 19:23:49 [▶]  AWS::IAM::Role/ServiceRole: CREATE_IN_PROGRESS – "Resource creation Initiated"
2026-12-03 19:23:49 [▶]  AWS::IAM::Role/ServiceRole: CREATE_IN_PROGRESS – "Duplicate tag keys found. Please note that Tag keys are case insensitive. (Service: Iam, Status Code: 400, Request ID: 7ce41ead-277d-4ebf-aac0-d8607e833bba) (SDK Attempt Count: 1)"
2026-12-03 19:23:49 [▶]  AWS::EC2::EIP/NATIP: CREATE_IN_PROGRESS
2026-12-03 19:23:49 [▶]  AWS::EC2::VPC/VPC: CREATE_IN_PROGRESS
2026-12-03 19:23:49 [▶]  AWS::EC2::InternetGateway/InternetGateway: CREATE_IN_PROGRESS
2026-12-03 19:23:49 [▶]  AWS::IAM::Role/ServiceRole: CREATE_IN_PROGRESS
2026-12-03 19:23:49 [▶]  AWS::CloudFormation::Stack/eksctl-first-cluster-cluster: CREATE_IN_PROGRESS – "User Initiated"
2026-12-03 19:23:49 [▶]  failed task: create cluster control plane "first-cluster" (will not run other sequential tasks)
2026-12-03 19:23:49 [!]  1 error(s) occurred and cluster hasn't been created properly, you may wish to check CloudFormation console
2026-12-03 19:23:49 [ℹ]  to cleanup resources, run 'eksctl delete cluster --region=ap-south-2 --name=first-cluster'
2026-12-03 19:23:49 [✖]  ResourceNotReady: failed waiting for successful resource state
Error: failed to create cluster "first-cluster"
```
#### Command output
```bash
2026-12-03 19:31:53 [▶]  Setting credentials expiry window to 30 minutes
2026-12-03 19:31:53 [▶]  role ARN for the current session is "arn:aws:iam::060077937633:user/Kim-Schlesinger"
2026-12-03 19:31:53 [ℹ]  eksctl version 0.232.0
2026-12-03 19:31:53 [ℹ]  using region ap-south-2
2026-12-03 19:31:53 [▶]  determining availability zones
2026-12-03 19:31:53 [ℹ]  setting availability zones to [ap-south-2c ap-south-2a ap-south-2b]
2026-12-03 19:31:53 [▶]  VPC CIDR (192.168.0.0/16) was divided into 8 subnets [192.168.0.0/19 192.168.32.0/19 192.168.64.0/19 192.168.96.0/19 192.168.128.0/19 192.168.160.0/19 192.168.192.0/19 192.168.224.0/19]
2026-12-03 19:31:53 [ℹ]  subnets for ap-south-2c - public:192.168.0.0/19 private:192.168.96.0/19
2026-12-03 19:31:53 [ℹ]  subnets for ap-south-2a - public:192.168.32.0/19 private:192.168.128.0/19
2026-12-03 19:31:53 [ℹ]  subnets for ap-south-2b - public:192.168.64.0/19 private:192.168.160.0/19
2026-12-03 19:31:53 [▶]  resolving AMI using SSM Parameter resolver for region ap-south-2, instanceType m7i-flex.large and imageFamily AmazonLinux2023
2026-12-03 19:31:53 [ℹ]  nodegroup "first-node-group" will use "ami-05e1e6821a00322fd" [AmazonLinux2023/1.37]
2026-12-03 19:31:53 [!]  Auto Mode will be enabled by default in an upcoming release of eksctl. This means managed node groups and managed networking add-ons will no longer be created by default. To maintain current behavior, explicitly set 'autoModeConfig.enabled: false' in your cluster configuration. Learn more: https://eksctl.io/usage/auto-mode/
2026-12-03 19:31:53 [ℹ]  using Kubernetes version 1.37
2026-12-03 19:31:53 [ℹ]  creating EKS cluster "first-cluster" in "ap-south-2" region with un-managed nodes
2026-12-03 19:31:53 [▶]  cfg.json = \
{
    "kind": "ClusterConfig",
    "apiVersion": "eksctl.io/v1alpha5",
    "metadata": {
        "name": "first-cluster",
        "region": "ap-south-2",
        "version": "1.37"
    },
    "iam": {
        "withOIDC": false,
        "vpcResourceControllerPolicy": true
    },
    "accessConfig": {
        "authenticationMode": "API_AND_CONFIG_MAP"
    },
    "vpc": {
        "cidr": "192.168.0.0/16",
        "subnets": {
            "private": {
                "ap-south-2a": {
                    "az": "ap-south-2a",
                    "cidr": "192.168.128.0/19"
                },
                "ap-south-2b": {
                    "az": "ap-south-2b",
                    "cidr": "192.168.160.0/19"
                },
                "ap-south-2c": {
                    "az": "ap-south-2c",
                    "cidr": "192.168.96.0/19"
                }
            },
            "public": {
                "ap-south-2a": {
                    "az": "ap-south-2a",
                    "cidr": "192.168.32.0/19"
                },
                "ap-south-2b": {
                    "az": "ap-south-2b",
                    "cidr": "192.168.64.0/19"
                },
                "ap-south-2c": {
                    "az": "ap-south-2c",
                    "cidr": "192.168.0.0/19"
                }
            }
        },
        "manageSharedNodeSecurityGroupRules": true,
        "autoAllocateIPv6": false,
        "nat": {
            "gateway": "Single"
        },
        "clusterEndpoints": {
            "privateAccess": false,
            "publicAccess": true
        }
    },
    "addonsConfig": {},
    "privateCluster": {
        "enabled": false,
        "skipEndpointCreation": false
    },
    "nodeGroups": [
        {
            "name": "first-node-group",
            "amiFamily": "AmazonLinux2023",
            "instanceType": "m7i-flex.large",
            "desiredCapacity": 3,
            "volumeSize": 80,
            "ssh": {
                "allow": false
            },
            "labels": {
                "alpha.eksctl.io/cluster-name": "first-cluster",
                "alpha.eksctl.io/nodegroup-name": "first-node-group"
            },
            "privateNetworking": false,
            "iam": {
                "withAddonPolicies": {
                    "imageBuilder": false,
                    "autoScaler": false,
                    "externalDNS": false,
                    "certManager": false,
                    "appMesh": null,
                    "appMeshPreview": null,
                    "ebs": false,
                    "fsx": false,
                    "efs": false,
                    "awsLoadBalancerController": false,
                    "albIngress": false,
                    "xRay": false,
                    "cloudWatch": false
                }
            },
            "ami": "ami-05e1e6821a00322fd",
            "securityGroups": {
                "withShared": true,
                "withLocal": true
            },
            "volumeType": "gp3",
            "volumeName": "/dev/xvda",
            "volumeEncrypted": false,
            "volumeIOPS": 3000,
            "volumeThroughput": 125,
            "disableIMDSv1": true,
            "disablePodIMDS": false,
            "instanceSelector": {},
            "containerRuntime": "containerd"
        }
    ],
    "availabilityZones": [
        "ap-south-2c",
        "ap-south-2a",
        "ap-south-2b"
    ]
}

2026-12-03 19:31:53 [ℹ]  1 nodegroup (first-node-group) was included (based on the include/exclude rules)
2026-12-03 19:31:53 [ℹ]  will create a CloudFormation stack for cluster itself and 1 nodegroup stack(s)
2026-12-03 19:31:53 [ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=ap-south-2 --cluster=first-cluster'
2026-12-03 19:31:53 [ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "first-cluster" in "ap-south-2"
2026-12-03 19:31:53 [ℹ]  CloudWatch logging will not be enabled for cluster "first-cluster" in "ap-south-2"
2026-12-03 19:31:53 [ℹ]  you can enable it with 'eksctl utils update-cluster-logging --enable-types={SPECIFY-YOUR-LOG-TYPES-HERE (e.g. all)} --region=ap-south-2 --cluster=first-cluster'
2026-12-03 19:31:53 [ℹ]  default addons metrics-server, vpc-cni, kube-proxy, coredns were not specified, will install them as EKS addons
2026-12-03 19:31:53 [ℹ]  
2 sequential tasks: { create cluster control plane "first-cluster", 
    2 sequential sub-tasks: { 
        2 sequential sub-tasks: { 
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create nodegroup "first-node-group",
    } 
}
2026-12-03 19:31:53 [▶]  started task: create cluster control plane "first-cluster"
2026-12-03 19:31:53 [ℹ]  building cluster stack "eksctl-first-cluster-cluster"
2026-12-03 19:31:53 [▶]  skipping security group tagging for cluster "first-cluster": neither Karpenter configuration nor karpenter.sh/discovery tag found
2026-12-03 19:31:53 [▶]  CreateStackInput = &cloudformation.CreateStackInput{StackName:(*string)(0x2c3e63280b10), Capabilities:[]types.Capability{"CAPABILITY_IAM"}, ClientRequestToken:(*string)(nil), DeploymentConfig:(*types.DeploymentConfig)(nil), DisableRollback:(*bool)(0x2c3e632864f8), DisableValidation:(*bool)(nil), EnableTerminationProtection:(*bool)(0x2c3e632864f9), NotificationARNs:[]string(nil), OnFailure:"", Parameters:[]types.Parameter(nil), ResourceTypes:[]string(nil), RetainExceptOnCreate:(*bool)(nil), RoleARN:(*string)(nil), RollbackConfiguration:(*types.RollbackConfiguration)(nil), StackPolicyBody:(*string)(nil), StackPolicyURL:(*string)(nil), Tags:[]types.Tag{types.Tag{Key:(*string)(0x2c3e63206d90), Value:(*string)(0x2c3e63206da0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e63206db0), Value:(*string)(0x2c3e63206dc0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e63206dd0), Value:(*string)(0x2c3e63206de0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e625ec640), Value:(*string)(0x2c3e625ec650), noSmithyDocumentSerde:document.NoSerde{}}}, TemplateBody:(*string)(0x2c3e625ec660), TemplateURL:(*string)(nil), TimeoutInMinutes:(*int32)(nil), noSmithyDocumentSerde:document.NoSerde{}}
2026-12-03 19:31:54 [ℹ]  deploying stack "eksctl-first-cluster-cluster"
2026-12-03 19:32:24 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:32:54 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:33:54 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:34:54 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:35:54 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:36:55 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:37:55 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:38:55 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:40:00 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-cluster"
2026-12-03 19:40:00 [▶]  processing stack outputs
2026-12-03 19:40:01 [▶]  completed task: create cluster control plane "first-cluster"
2026-12-03 19:40:01 [▶]  started task: 
    2 sequential sub-tasks: { 
        2 sequential sub-tasks: { 
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create nodegroup "first-node-group",
    }

2026-12-03 19:40:01 [▶]  started task: 
    2 sequential sub-tasks: { 
        1 task: { create addons },
        wait for control plane to become ready,
    }

2026-12-03 19:40:01 [▶]  started task: 1 task: { create addons }
2026-12-03 19:40:01 [▶]  started task: create addons
2026-12-03 19:40:01 [▶]  resolve conflicts set to OVERWRITE
2026-12-03 19:40:01 [▶]  addon: &{vpc-cni v1.22.4-eksbuild.14  [] map[]  {false false false false false false false} map[]  <nil> false  <nil> true [] [] []}
2026-12-03 19:40:01 [!]  recommended policies were found for "vpc-cni" addon, but since OIDC is disabled on the cluster, eksctl cannot configure the requested permissions; the recommended way to provide IAM permissions for "vpc-cni" addon is via pod identity associations; after addon creation is completed, add all recommended policies to the config file, under `addon.PodIdentityAssociations`, and run `eksctl update addon`
2026-12-03 19:40:01 [ℹ]  creating addon: vpc-cni
2026-12-03 19:40:02 [▶]  EKS Create Addon output: {%!s(*string=0x2c3e632800d0) %!s(*string=0x2c3e63280010) %!s(*string=0x2c3e632800c0) %!s(*string=0x2c3e63280020) %!s(*string=<nil>) 2026-12-03 14:10:02.029 +0000 UTC %!s(*types.AddonHealth=&{[] {}}) %!s(*types.MarketplaceInformation=<nil>) 2026-12-03 14:10:02.041 +0000 UTC %!s(*types.AddonNamespaceConfigResponse=&{0x2c3e632801b0 {}}) %!s(*string=<nil>) [] %!s(*string=<nil>) %!s(*string=<nil>) CREATING map[] {}}
2026-12-03 19:40:02 [ℹ]  successfully created addon: vpc-cni
2026-12-03 19:40:02 [▶]  resolve conflicts set to OVERWRITE
2026-12-03 19:40:02 [▶]  addon: &{kube-proxy v1.37.0-eksbuild.39  [] map[]  {false false false false false false false} map[]  <nil> false  <nil> true [] [] []}
2026-12-03 19:40:02 [ℹ]  creating addon: kube-proxy
2026-12-03 19:40:02 [▶]  EKS Create Addon output: {%!s(*string=0x2c3e63280d00) %!s(*string=0x2c3e63280cc0) %!s(*string=0x2c3e63280cf0) %!s(*string=0x2c3e63280cd0) %!s(*string=<nil>) 2026-12-03 14:10:02.535 +0000 UTC %!s(*types.AddonHealth=&{[] {}}) %!s(*types.MarketplaceInformation=<nil>) 2026-12-03 14:10:02.546 +0000 UTC %!s(*types.AddonNamespaceConfigResponse=&{0x2c3e63280d30 {}}) %!s(*string=<nil>) [] %!s(*string=<nil>) %!s(*string=<nil>) CREATING map[] {}}
2026-12-03 19:40:02 [ℹ]  successfully created addon: kube-proxy
2026-12-03 19:40:02 [▶]  resolve conflicts set to OVERWRITE
2026-12-03 19:40:02 [▶]  addon: &{coredns v1.14.7-eksbuild.35  [] map[]  {false false false false false false false} map[]  <nil> false  <nil> true [] [] []}
2026-12-03 19:40:02 [ℹ]  creating addon: coredns
2026-12-03 19:40:03 [▶]  EKS Create Addon output: {%!s(*string=0x2c3e63281170) %!s(*string=0x2c3e63281130) %!s(*string=0x2c3e63281160) %!s(*string=0x2c3e63281140) %!s(*string=<nil>) 2026-12-03 14:10:03.015 +0000 UTC %!s(*types.AddonHealth=&{[] {}}) %!s(*types.MarketplaceInformation=<nil>) 2026-12-03 14:10:03.026 +0000 UTC %!s(*types.AddonNamespaceConfigResponse=&{0x2c3e632811a0 {}}) %!s(*string=<nil>) [] %!s(*string=<nil>) %!s(*string=<nil>) CREATING map[] {}}
2026-12-03 19:40:03 [ℹ]  successfully created addon: coredns
2026-12-03 19:40:03 [▶]  completed task: create addons
2026-12-03 19:40:03 [▶]  completed task: 1 task: { create addons }
2026-12-03 19:40:03 [▶]  started task: wait for control plane to become ready
2026-12-03 19:42:03 [▶]  cluster = &types.Cluster{AccessConfig:(*types.AccessConfigResponse)(0x2c3e62e84ba0), Arn:(*string)(0x2c3e62404da0), CertificateAuthority:(*types.Certificate)(0x2c3e631ac5d0), ClientRequestToken:(*string)(nil), ComputeConfig:(*types.ComputeConfigResponse)(nil), ConnectorConfig:(*types.ConnectorConfigResponse)(nil), ControlPlaneScalingConfig:(*types.ControlPlaneScalingConfig)(0x2c3e631ac600), CreatedAt:time.Date(2026, time.December, 3, 14, 2, 22, 770000000, time.UTC), DeletionProtection:(*bool)(0x2c3e626b12a8), EncryptionConfig:[]types.EncryptionConfig(nil), Endpoint:(*string)(0x2c3e62404dd0), Health:(*types.ClusterHealth)(nil), Id:(*string)(nil), Identity:(*types.Identity)(0x2c3e62404fe0), KubeApiServerConfig:(*types.KubeApiServerConfigResponse)(0x2c3e631ac618), KubeControllerManagerConfig:(*types.KubeControllerManagerConfigResponse)(0x2c3e631ac648), KubeSchedulerConfig:(*types.KubeSchedulerConfigResponse)(0x2c3e624050c0), KubernetesNetworkConfig:(*types.KubernetesNetworkConfigResponse)(0x2c3e62e87bf0), Logging:(*types.Logging)(0x2c3e62e84b40), Name:(*string)(0x2c3e62404d90), OutpostConfig:(*types.OutpostConfigResponse)(nil), PlatformVersion:(*string)(0x2c3e62405060), RemoteNetworkConfig:(*types.RemoteNetworkConfigResponse)(nil), ResourcesVpcConfig:(*types.VpcConfigResponse)(0x2c3e62b12700), RoleArn:(*string)(0x2c3e62404de0), Status:"ACTIVE", StorageConfig:(*types.StorageConfigResponse)(nil), Tags:map[string]string{"Name":"eksctl-first-cluster-cluster/ControlPlane", "alpha.eksctl.io/cluster-name":"first-cluster", "alpha.eksctl.io/cluster-oidc-enabled":"false", "alpha.eksctl.io/eksctl-version":"0.232.0", "aws:cloudformation:logical-id":"ControlPlane", "aws:cloudformation:stack-id":"arn:aws:cloudformation:ap-south-2:060077937633:stack/eksctl-first-cluster-cluster/1850a1a0-ef22-11f1-96bf-06ffc14bac07", "aws:cloudformation:stack-name":"eksctl-first-cluster-cluster", "eksctl.cluster.k8s.io/v1alpha1/cluster-name":"first-cluster"}, UpgradePolicy:(*types.UpgradePolicyResponse)(0x2c3e631ac5a0), Version:(*string)(0x2c3e62404db0), ZonalShiftConfig:(*types.ZonalShiftConfigResponse)(nil), noSmithyDocumentSerde:document.NoSerde{}}
2026-12-03 19:42:03 [▶]  completed task: wait for control plane to become ready
2026-12-03 19:42:03 [▶]  completed task: 
    2 sequential sub-tasks: { 
        1 task: { create addons },
        wait for control plane to become ready,
    }

2026-12-03 19:42:03 [▶]  started task: create nodegroup "first-node-group"
2026-12-03 19:42:03 [▶]  waiting for 1 parallel tasks to complete
2026-12-03 19:42:03 [▶]  started task: create nodegroup "first-node-group"
2026-12-03 19:42:03 [▶]  started task: create nodegroup "first-node-group"
2026-12-03 19:42:03 [ℹ]  building nodegroup stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:42:03 [ℹ]  --nodes-min=3 was set automatically for nodegroup first-node-group
2026-12-03 19:42:03 [ℹ]  --nodes-max=3 was set automatically for nodegroup first-node-group
2026-12-03 19:42:03 [▶]  CreateStackInput = &cloudformation.CreateStackInput{StackName:(*string)(0x2c3e62405760), Capabilities:[]types.Capability{"CAPABILITY_IAM"}, ClientRequestToken:(*string)(nil), DeploymentConfig:(*types.DeploymentConfig)(nil), DisableRollback:(*bool)(0x2c3e631a0da9), DisableValidation:(*bool)(nil), EnableTerminationProtection:(*bool)(0x2c3e631a0daa), NotificationARNs:[]string(nil), OnFailure:"", Parameters:[]types.Parameter(nil), ResourceTypes:[]string(nil), RetainExceptOnCreate:(*bool)(nil), RoleARN:(*string)(nil), RollbackConfiguration:(*types.RollbackConfiguration)(nil), StackPolicyBody:(*string)(nil), StackPolicyURL:(*string)(nil), Tags:[]types.Tag{types.Tag{Key:(*string)(0x2c3e63206d90), Value:(*string)(0x2c3e63206da0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e63206db0), Value:(*string)(0x2c3e63206dc0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e63206dd0), Value:(*string)(0x2c3e63206de0), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e623acb50), Value:(*string)(0x2c3e623acb60), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e623acb70), Value:(*string)(0x2c3e623acb80), noSmithyDocumentSerde:document.NoSerde{}}, types.Tag{Key:(*string)(0x2c3e623acb90), Value:(*string)(0x2c3e623acba0), noSmithyDocumentSerde:document.NoSerde{}}}, TemplateBody:(*string)(0x2c3e623acbb0), TemplateURL:(*string)(nil), TimeoutInMinutes:(*int32)(nil), noSmithyDocumentSerde:document.NoSerde{}}
2026-12-03 19:42:04 [ℹ]  deploying stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:42:04 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:42:34 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:43:30 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:44:24 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:44:55 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:46:00 [ℹ]  waiting for CloudFormation stack "eksctl-first-cluster-nodegroup-first-node-group"
2026-12-03 19:46:00 [▶]  processing stack outputs
2026-12-03 19:46:00 [▶]  completed task: create nodegroup "first-node-group"
2026-12-03 19:46:00 [▶]  completed task: create nodegroup "first-node-group"
2026-12-03 19:46:00 [▶]  completed task: create nodegroup "first-node-group"
2026-12-03 19:46:00 [▶]  completed task: 
    2 sequential sub-tasks: { 
        2 sequential sub-tasks: { 
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create nodegroup "first-node-group",
    }

2026-12-03 19:46:00 [ℹ]  waiting for the control plane to become ready
2026-12-03 19:46:00 [▶]  merging kubeconfig files
2026-12-03 19:46:00 [▶]  setting current-context to Kim-Schlesinger@first-cluster.ap-south-2.eksctl.io
2026-12-03 19:46:00 [✔]  saved kubeconfig as "/run/media/ramumsrk/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube//config"
2026-12-03 19:46:00 [ℹ]  no tasks
2026-12-03 19:46:00 [▶]  no actual tasks
2026-12-03 19:46:00 [✔]  all EKS cluster resources for "first-cluster" have been created
2026-12-03 19:46:00 [ℹ]  nodegroup "first-node-group" has 3 node(s)
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-39-168.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-6-168.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-66-208.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [ℹ]  waiting for at least 3 node(s) to become ready in "first-node-group"
2026-12-03 19:46:00 [▶]  event = watch.Event{Type:"ADDED", Object:(*v1.Node)(0x2c3e62d80e08)}
2026-12-03 19:46:00 [▶]  node "ip-192-168-39-168.ap-south-2.compute.internal" is ready in "first-node-group"
2026-12-03 19:46:00 [▶]  event = watch.Event{Type:"ADDED", Object:(*v1.Node)(0x2c3e62cb2388)}
2026-12-03 19:46:00 [▶]  node "ip-192-168-6-168.ap-south-2.compute.internal" is ready in "first-node-group"
2026-12-03 19:46:00 [▶]  event = watch.Event{Type:"ADDED", Object:(*v1.Node)(0x2c3e62cb2a88)}
2026-12-03 19:46:00 [▶]  node "ip-192-168-66-208.ap-south-2.compute.internal" is ready in "first-node-group"
2026-12-03 19:46:00 [ℹ]  nodegroup "first-node-group" has 3 node(s)
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-39-168.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-6-168.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [ℹ]  node "ip-192-168-66-208.ap-south-2.compute.internal" is ready
2026-12-03 19:46:00 [✔]  created 1 nodegroup(s) in cluster "first-cluster"
2026-12-03 19:46:00 [▶]  started task: create addons
2026-12-03 19:46:01 [▶]  resolve conflicts set to OVERWRITE
2026-12-03 19:46:01 [▶]  addon: &{metrics-server v0.9.1-eksbuild.2  [] map[]  {false false false false false false false} map[]  <nil> false  <nil> true [] [] []}
2026-12-03 19:46:01 [ℹ]  creating addon: metrics-server
2026-12-03 19:46:01 [▶]  EKS Create Addon output: {%!s(*string=0x2c3e625ec4f0) %!s(*string=0x2c3e625ec4b0) %!s(*string=0x2c3e625ec4e0) %!s(*string=0x2c3e625ec4c0) %!s(*string=<nil>) 2026-12-03 14:16:01.523 +0000 UTC %!s(*types.AddonHealth=&{[] {}}) %!s(*types.MarketplaceInformation=<nil>) 2026-12-03 14:16:01.533 +0000 UTC %!s(*types.AddonNamespaceConfigResponse=&{0x2c3e625ec520 {}}) %!s(*string=<nil>) [] %!s(*string=<nil>) %!s(*string=<nil>) CREATING map[] {}}
2026-12-03 19:46:01 [ℹ]  successfully created addon: metrics-server
2026-12-03 19:46:01 [▶]  completed task: create addons
2026-12-03 19:46:01 [▶]  found authenticator: aws
2026-12-03 19:46:01 [▶]  kubectl: "/usr/bin/kubectl"
2026-12-03 19:46:01 [▶]  kubectl version: v1.37.3
2026-12-03 19:46:02 [ℹ]  kubectl command should work with "/run/media/ramumsrk/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube//config", try 'kubectl --kubeconfig=/run/media/ramumsrk/ata_1_0_TiB/kubernetes.io/KUBECONFIG/.kube//config get nodes'
2026-12-03 19:46:02 [✔]  EKS cluster "first-cluster" in "ap-south-2" region is ready
2026-12-03 19:46:02 [▶]  cfg.json = \
{
    "kind": "ClusterConfig",
    "apiVersion": "eksctl.io/v1alpha5",
    "metadata": {
        "name": "first-cluster",
        "region": "ap-south-2",
        "version": "1.37"
    },
    "kubernetesNetworkConfig": {
        "ipFamily": "IPv4",
        "serviceIPv4CIDR": "10.100.0.0/16",
        "elasticLoadBalancing": {
            "enabled": false
        }
    },
    "iam": {
        "serviceRoleARN": "arn:aws:iam::060077937633:role/eksctl-first-cluster-cluster-ServiceRole-G2IY3eYSAgYq",
        "withOIDC": false,
        "vpcResourceControllerPolicy": true
    },
    "accessConfig": {
        "authenticationMode": "API_AND_CONFIG_MAP"
    },
    "vpc": {
        "id": "vpc-09af0c5527b9eae77",
        "cidr": "192.168.0.0/16",
        "securityGroup": "sg-08faf4f6b0ec71da1",
        "subnets": {
            "private": {
                "ap-south-2a": {
                    "id": "subnet-0bd38429f3fdc8af4",
                    "az": "ap-south-2a",
                    "cidr": "192.168.128.0/19"
                },
                "ap-south-2b": {
                    "id": "subnet-050e27b6014219f0d",
                    "az": "ap-south-2b",
                    "cidr": "192.168.160.0/19"
                },
                "ap-south-2c": {
                    "id": "subnet-08535a84c03b36bcd",
                    "az": "ap-south-2c",
                    "cidr": "192.168.96.0/19"
                }
            },
            "public": {
                "ap-south-2a": {
                    "id": "subnet-00bdea5986f6a1d0a",
                    "az": "ap-south-2a",
                    "cidr": "192.168.32.0/19"
                },
                "ap-south-2b": {
                    "id": "subnet-01fb78a301b7eb717",
                    "az": "ap-south-2b",
                    "cidr": "192.168.64.0/19"
                },
                "ap-south-2c": {
                    "id": "subnet-0271fd4eddaa21b9d",
                    "az": "ap-south-2c",
                    "cidr": "192.168.0.0/19"
                }
            }
        },
        "sharedNodeSecurityGroup": "sg-0ae5a2d9885bf4cca",
        "manageSharedNodeSecurityGroupRules": true,
        "autoAllocateIPv6": false,
        "nat": {
            "gateway": "Single"
        },
        "clusterEndpoints": {
            "privateAccess": false,
            "publicAccess": true
        }
    },
    "addonsConfig": {},
    "privateCluster": {
        "enabled": false,
        "skipEndpointCreation": false
    },
    "nodeGroups": [
        {
            "name": "first-node-group",
            "amiFamily": "AmazonLinux2023",
            "instanceType": "m7i-flex.large",
            "desiredCapacity": 3,
            "minSize": 3,
            "maxSize": 3,
            "volumeSize": 80,
            "ssh": {
                "allow": false
            },
            "labels": {
                "alpha.eksctl.io/cluster-name": "first-cluster",
                "alpha.eksctl.io/nodegroup-name": "first-node-group"
            },
            "privateNetworking": false,
            "tags": {
                "alpha.eksctl.io/nodegroup-name": "first-node-group",
                "alpha.eksctl.io/nodegroup-type": "unmanaged",
                "eksctl.io/v1alpha2/nodegroup-name": "first-node-group"
            },
            "iam": {
                "instanceProfileARN": "arn:aws:iam::060077937633:instance-profile/eksctl-first-cluster-nodegroup-first-node-group-NodeInstanceProfile-hbP3Z3dI4qkR",
                "instanceRoleARN": "arn:aws:iam::060077937633:role/eksctl-first-cluster-nodegroup-fir-NodeInstanceRole-odhMjKT9gUdq",
                "withAddonPolicies": {
                    "imageBuilder": false,
                    "autoScaler": false,
                    "externalDNS": false,
                    "certManager": false,
                    "appMesh": null,
                    "appMeshPreview": null,
                    "ebs": false,
                    "fsx": false,
                    "efs": false,
                    "awsLoadBalancerController": false,
                    "albIngress": false,
                    "xRay": false,
                    "cloudWatch": false
                }
            },
            "ami": "ami-05e1e6821a00322fd",
            "securityGroups": {
                "withShared": true,
                "withLocal": true
            },
            "volumeType": "gp3",
            "volumeName": "/dev/xvda",
            "volumeEncrypted": false,
            "volumeIOPS": 3000,
            "volumeThroughput": 125,
            "disableIMDSv1": true,
            "disablePodIMDS": false,
            "instanceSelector": {},
            "containerRuntime": "containerd"
        }
    ],
    "availabilityZones": [
        "ap-south-2c",
        "ap-south-2a",
        "ap-south-2b"
    ]
}
```