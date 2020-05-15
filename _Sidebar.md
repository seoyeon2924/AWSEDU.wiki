[지역코드 변경한 다음 할일]

1. 우선 설정 정보에 필요한 내용을 다운받는다 

지역코드 시드니
ap-southeast-2

레파지토리 이름(ECR에 가서)
271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/

보안키(IAM -> 사용자-> 보안자격증명)
AKIAT6IQHQ7SFE22J3ID
t3BGF4lU6Gj96Fs/VH6/XT4PX0gR0Yig7XwxV5+9


2. [1]에서 받은 정보를 가지고 우분투의 아마존 컨피그 변경
skcc@SKCC18D00085:~$ aws configure
AWS Access Key ID [****************C26T]: AKIAT6IQHQ7SFE22J3ID
AWS Secret Access Key [****************Y3/k]: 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
Default region name [ap-northeast-2]: ap-southeast-2
Default output format [json]: json
	
3. 클러스터 생성 
eksctl create cluster --name user12-sk-Cluster2 --version 1.15 --nodegroup-name standard-workers --node-type t3.small --nodes 4 --nodes-min 1 --nodes-max 4

4.Local에 EKS 클러스터 접속정보 설정 
aws eks --region ap-southeast-2 update-kubeconfig --name user12-sk-Cluster2

5. Local에 ECR(Elastic Container Registry) 인증 및 토큰 설정
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com


※클러스터 삭제는 아주 지저분하다 ...


6. 노드 4개가 제대로 만들어 졌는지 확인하기 
skcc@SKCC18D00085:~$ kubectl get nodes
NAME                                                STATUS   ROLES    AGE     VERSION
ip-192-168-22-163.ap-southeast-2.compute.internal   Ready    <none>   6m40s   v1.15.11-eks-af3caf
ip-192-168-37-129.ap-southeast-2.compute.internal   Ready    <none>   6m45s   v1.15.11-eks-af3caf
ip-192-168-49-172.ap-southeast-2.compute.internal   Ready    <none>   6m40s   v1.15.11-eks-af3caf
ip-192-168-93-180.ap-southeast-2.compute.internal   Ready    <none>   6m43s   v1.15.11-eks-af3caf
=====================================================================================================================
-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------
[테스트]
Final project 일때 종합 테스트 
실기 평가 -> 구두평가
개별 평가 -> 구두평가 
70점이 pass!
실기 70 + 필기 70 
-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------

[쿠버네티스 아키텍쳐]
모든 진입점은 클러스터의 마스터의 api서버에 들어감 
kube-proxy : 우리지점에 있는 라우터 같은거. 지점에 요청이 왔을 때 파드에게 전달해주는 거 
kublelet : container의 라이프 사이클과 관련 있음
kubedns : namespace안에 dns가 가지고 있음 서비스와 파드를 가짐. 
아무튼 제일 바쁜건 API Server!

※참고
pod만 생성하면 controller가 desired state를 유지시켜 주지 않음 
deploy로 생성해야 desired state를 유지시켜줌 
-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------

[오후에 할일]
API gateway 올리기 
-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------
[Secrets]
보안이 강조되어야 하는 환경일 때 
config map과 기본적으로 유사하나 base64 로 저장됨! 
kubernetes master node에 저장 되기 때문에 , 보안적으로 우수함 
그리고 메모리가 이미 할당되어 있음 


실습
skcc@SKCC18D00085:~$ kubectl create secret generic my-password --from-literal=password=mysqlpassword
secret/my-password created
skcc@SKCC18D00085:~$ kubectl get secret my-password -o yaml
apiVersion: v1
data:
  password: bXlzcWxwYXNzd29yZA==
kind: Secret
metadata:
  creationTimestamp: "2020-05-15T02:21:55Z"
  name: my-password
  namespace: default
  resourceVersion: "6406"
  selfLink: /api/v1/namespaces/default/secrets/my-password
  uid: 6e1945c1-5ffc-43eb-a03e-7dc06e3acf69
type: Opaque
skcc@SKCC18D00085:~$


※참고 
skcc@SKCC18D00085:~$ kubectl get secret my-password -o yaml -> 결과물을 yaml 파일로 보여줘



pod에서 secret사용할 때 : 이건 컨피그맵 사용할 때랑 똑같이 사용 하면됨 

-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------

[LIVENESS, READINESS]
1. 각 POD가 죽었는지살았는지확인하는방법 -> LIVENESS

2. 해당 POD가 트래픽을받을 준비가되었는지 화인 >READINESS
EX)
예를들어 스프링으로된 POD하나가 뜬거야 
-> 그러면 스프링 초기화작업이 필요하니까 아직 READNIESS상태가 아님
-> 어떤 어떤 값들을 체크해서 이게 OK가 뜨면 난 READNIESS야 !


이 2가지는 3가지 방식으로 위의것을 확인함
1)COMMAND PROBE
2)HTTP PROBE
3)TCP PROBE


Liveness probe와 Readiness probe 차이점은
ㅇ Liveness probe는 컨테이너의 상태가 비정상이라고 판단하면,
→ 해당 Pod를 재시작하는데 반해,(죽이고 이미지로 구워서 교체해버림)
ㅇ Readiness probe는 컨테이너가 비정상일 경우에는
→ 해당 Pod를 사용할 수 없음으로 표시하고, 서비스등에서 제외한다.

일반적인 정의 방법 
apiVersion: v1
kind: Pod
metadata:
labels:
test: liveness
name: liveness-http
spec:
containers:
- name: liveness
image: k8s.gcr.io/liveness
args:
- /server
livenessProbe:
httpGet:
path: /healthz
port: 8080
httpHeaders:
- name: X-Custom-Header
value: Awesome
initialDelaySeconds:  3
periodSeconds: 3



실습 
skcc@SKCC18D00085:~/container-orchestration/yaml_aws/liveness$ cat exec-liveness.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: liveness
  name: liveness-exec
spec:
  containers:
  - name: liveness
    image: k8s.gcr.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -rf /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5


-> 보면 pod를 만들면서 헬씨를 죽여버림. 따라서 헬스체크가 제대로 되지 않을 거임

skcc@SKCC18D00085:~/container-orchestration/yaml_aws/liveness$ kubectl create -f exec-liveness.yaml

pod/liveness-exec created
skcc@SKCC18D00085:~/container-orchestration/yaml_aws/liveness$
skcc@SKCC18D00085:~/container-orchestration/yaml_aws/liveness$ kubectl describe po liveness-exec
Name:         liveness-exec
Namespace:    default
Priority:     0
Node:         ip-192-168-93-180.ap-southeast-2.compute.internal/192.168.93.180
Start Time:   Fri, 15 May 2020 11:40:45 +0900
Labels:       test=liveness
Annotations:  kubernetes.io/psp: eks.privileged
Status:       Running
IP:           192.168.92.193
IPs:          <none>
Containers:
  liveness:
    Container ID:  docker://0147d99cadccc5aa6e1d65652b12d5da22bb4e5043b43e7d011cdce798b66999
    Image:         k8s.gcr.io/busybox
    Image ID:      docker-pullable://k8s.gcr.io/busybox@sha256:d8d3bc2c183ed2f9f10e7258f84971202325ee6011ba137112e01e30f206de67
    Port:          <none>
    Host Port:     <none>
    Args:
      /bin/sh
      -c
      touch /tmp/healthy; sleep 30; rm -rf /tmp/healthy; sleep 600
    State:          Running
      Started:      Fri, 15 May 2020 11:40:50 +0900
    Ready:          True
    Restart Count:  0
    Liveness:       exec [cat /tmp/healthy] delay=5s timeout=1s period=5s #success=1 #failure=3
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from default-token-n7njp (ro)
Conditions:
  Type              Status
  Initialized       True
  Ready             True
  ContainersReady   True
  PodScheduled      True
Volumes:
  default-token-n7njp:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  default-token-n7njp
    Optional:    false
QoS Class:       BestEffort
Node-Selectors:  <none>
Tolerations:     node.kubernetes.io/not-ready:NoExecute for 300s
                 node.kubernetes.io/unreachable:NoExecute for 300s
Events:
  Type     Reason     Age                From                                                        Message
  ----     ------     ----               ----                                                        -------
  Normal   Scheduled  61s                default-scheduler                                           Successfully assigned default/liveness-exec to ip-192-168-93-180.ap-southeast-2.compute.internal
  Normal   Pulling    60s                kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Pulling image "k8s.gcr.io/busybox"
  Normal   Pulled     56s                kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Successfully pulled image "k8s.gcr.io/busybox"
  Normal   Created    56s                kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Created container liveness
  Normal   Started    56s                kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Started container liveness
  Warning  Unhealthy  15s (x3 over 25s)  kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Liveness probe failed: cat: can't open '/tmp/healthy': No such file or directory
  Normal   Killing    15s                kubelet, ip-192-168-93-180.ap-southeast-2.compute.internal  Container liveness failed liveness probe, will be restarted
skcc@SKCC18D00085:~/container-orchestration/yaml_aws/liveness$


-> 계속 죽었다 살았다 할거임. 
watch -n 1 kubectl get all 로 모니터링 하면 계속 리스타딩 되는걸 알수있음

-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------

[Ingress]
L7 레이어 역할 !서비스는 L4
2가지 방식
1. host base 의 virtual routing
2. path base routing


MSA에서는 Service 하나가 MSA의 서비스로 표현되는 경우가 많고 서비스는 하나의
URL(/orders, /products, …)로 대표되는 경우가 많다.
• MSA 서비스간 라우팅을 위해 API Gateway를 두는 경우가 많은데 관리포인트가 생김
• URL기반의 라우팅 정도라면 L7 로드밸런서 정도로 위의 기능을 충족


사용자들은 직접 Service에 접속하지 않는다
유저는 Ingress에 먼저 접근하고, 요청은 해당 Service로 포워드 된다.

Ingress Controller는 오픈소스 기반 구현체 및 클라우드 벤더사가 직접 구현체를 개발해 사용하기도 함
Ingress에서 접속하는 서비스의 ServiceType 지정 시, LoadBalancer나 ClusterIP가 아닌 NodePort 타입을 사용!!!


-----------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------
[Helm설치와 imgress 실습]

** 쿠버네티스에 소프트웨어를 설치하기위해 설치해야되는 것 -> Helm. 즉, ingress설치하려면 helm 설치해야됨
** 시나리오 : 2개의 서비스를 배포해서 ingress가 라우팅하는 것을 테스트 할것임

**헬름초기화
helm init --kube-context arn:aws:eks:ap-southeast-2:271153858532:cluster/user12-sk-Cluster2 --service-account tiller



helm install --name nginx-ingress stable/nginx-ingress --kube-context=arn:aws:eks:ap-southeast-2:271153858532:cluster/user12-sk-Cluster2 --namespace=ingress-basic

/*ingress external ip !!!!!!!*/
a53a200a7673e4829a52bccb50981723-12903013.ap-southeast-2.elb.amazonaws.com


네임스페이스만 날리면 네임스페이스에 있는 내요잉 한번에 날아감 

                271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/
docker build -t 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-blue:latest  .
docker build -t 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-green:latest  .


aws ecr create-repository --repository-name user12-nginx-blue --region ap-southeast-2
aws ecr create-repository --repository-name user12-nginx-green --region ap-southeast-2

docker push 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-blue:latest 
docker push 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-green:latest
52.65.74.58



nano nginx-blue-deployment.yaml

271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-blue:latest
271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/user12-nginx-green:latest


********테스트 방법 
1. cmd를 관리자 권한으로 실행
2. 공인 IP 찾기 : 52.65.74.58
C:\Users\SKCC>ping a53a200a7673e4829a52bccb50981723-12903013.ap-southeast-2.elb.amazonaws.com

Ping a53a200a7673e4829a52bccb50981723-12903013.ap-southeast-2.elb.amazonaws.com [52.65.74.58] 32바이트 데이터 사용:

3. C:\Windows\System32\drivers\etc>notepad hosts 
host파일 수정하기 
하단에 아래 row 등록
52.65.74.58 blue.example.com green.example.com

4. 로컬 브라우저를 열어서 blue.example.com, green.example.com 접속해보기

==============================================================================================================
cron jobs 객체
job컨트롤러에 의해 실행되는 작업을 주기적으로실행해주는 컨트롤러 


다른 현업에서는 ingress 보다는 spring gateway api를 많이 쓴다네 



==================================================================================================================
실습
271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/



aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 271153858532.dkr.ecr.ap-southeast-2.amazonaws.com/


상품(Product) 서비스 
export ECR=271153858532.dkr.ecr.ap-southeast-2.amazonaws.com
git clone https://github.com/event-storming/reqres_products.git
cd reqres_products
mvn package -Dmaven.test.skip=true

docker build -t ${ECR}/products:latest .
aws ecr create-repository --repository-name products --region ap-northeast-2
docker push ${ECR}/products:latest

kubectl create deploy products --image=${ECR}/products:latest
kubectl expose deploy products --type="ClusterIP" --port=8080
cd ..
