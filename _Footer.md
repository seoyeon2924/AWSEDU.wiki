
skcc@SKCC18D00085:~$ aws configure
AWS Access Key ID [None]: AKIAT6IQHQ7SF6ESC26T
AWS Secret Access Key [None]: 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
Default region name [None]: ap-northeast-2
Default output format [None]: json
skcc@SKCC18D00085:~$ curl --location "https://github.com/weaveworks/eksctl/releases/download/latest_release/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   638  100   638    0     0   8861      0 --:--:-- --:--:-- --:--:--  8861
100 19.2M  100 19.2M    0     0  1002k      0  0:00:19  0:00:19 --:--:-- 1133k
skcc@SKCC18D00085:~$ sudo mv /tmp/eksctl /usr/local/bin
skcc@SKCC18D00085:~$ eksctl create cluster --name user12-sk-Cluster --version 1.15 --nodegroup-name standard-workers --node-type t3.small --nodes 2 --nodes-min 1 --nodes-max 3
[ℹ]  eksctl version 0.19.0
[ℹ]  using region ap-northeast-2
[ℹ]  setting availability zones to [ap-northeast-2c ap-northeast-2a ap-northeast-2b]
[ℹ]  subnets for ap-northeast-2c - public:192.168.0.0/19 private:192.168.96.0/19
[ℹ]  subnets for ap-northeast-2a - public:192.168.32.0/19 private:192.168.128.0/19
[ℹ]  subnets for ap-northeast-2b - public:192.168.64.0/19 private:192.168.160.0/19
[ℹ]  nodegroup "standard-workers" will use "ami-0e1e660d5e393d5f1" [AmazonLinux2/1.15]
[ℹ]  using Kubernetes version 1.15
[ℹ]  creating EKS cluster "user12-sk-Cluster" in "ap-northeast-2" region with un-managed nodes
[ℹ]  will create 2 separate CloudFormation stacks for cluster itself and the initial nodegroup
[ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=ap-northeast-2 --cluster=user12-sk-Cluster'
[ℹ]  CloudWatch logging will not be enabled for cluster "user12-sk-Cluster" in "ap-northeast-2"
[ℹ]  you can enable it with 'eksctl utils update-cluster-logging --region=ap-northeast-2 --cluster=user12-sk-Cluster'
[ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "user12-sk-Cluster" in "ap-northeast-2"
[ℹ]  2 sequential tasks: { create cluster control plane "user12-sk-Cluster", create nodegroup "standard-workers" }
[ℹ]  building cluster stack "eksctl-user12-sk-Cluster-cluster"
[ℹ]  deploying stack "eksctl-user12-sk-Cluster-cluster"
[ℹ]  building nodegroup stack "eksctl-user12-sk-Cluster-nodegroup-standard-workers"
[ℹ]  deploying stack "eksctl-user12-sk-Cluster-nodegroup-standard-workers"
[ℹ]  waiting for the control plane availability...
[✔]  saved kubeconfig as "/home/skcc/.kube/config"
[ℹ]  no tasks
[✔]  all EKS cluster resources for "user12-sk-Cluster" have been created
[ℹ]  adding identity "arn:aws:iam::271153858532:role/eksctl-user12-sk-Cluster-nodegrou-NodeInstanceRole-9N0S5C98CBN1" to auth ConfigMap
[ℹ]  nodegroup "standard-workers" has 0 node(s)
[ℹ]  waiting for at least 1 node(s) to become ready in "standard-workers"
[ℹ]  nodegroup "standard-workers" has 2 node(s)
[ℹ]  node "ip-192-168-34-212.ap-northeast-2.compute.internal" is ready
[ℹ]  node "ip-192-168-9-62.ap-northeast-2.compute.internal" is not ready
[ℹ]  kubectl command should work with "/home/skcc/.kube/config", try 'kubectl get nodes'
[✔]  EKS cluster "user12-sk-Cluster" in "ap-northeast-2" region is ready
skcc@SKCC18D00085:~$
