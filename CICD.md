*베이스캠프
https://github.com/event-storming/docs

*아마존 관리콘솔 로그인
https://console.aws.amazon.com
계정아이디 :  class-skcc
사용자이름 : user12 / skcc123!

=========================================================================================

*지역변경
프랑크프루트:eu-central-1

skcc@SKCC18D00085:~/.aws$ cat config
[default]
region = eu-central-1
output = json


==========================================================================================
클러스터 만들기 

skcc@SKCC18D00085:~/container-orchestration$ cat cloud_cmd
## Cloud CLI Command ussages. Each line means...
#
#Line 1. Initialize
#Line 2. Create Cluster
#LIne 3. Fetch Token
#Line 4. Create Container Registry
#Line 5. Authenticate Container Registry
#Line 6. Docker Push

[GCP]
gcloud init
gcloud container clusters create cluster-2 --zone asia-northeast3-a --enable-cloud-logging --enable-cloud-monitoring --subnetwork default
gcloud container clusters get-credentials cluster-1 --zone asia-northeast1-a --project project-name
Auto creation
gcloud auth configure-docker
gcloud docker -- push gcr.io/project-for-msaschool/nginx:v1 (docker 18.03 이하)

[Azure]
az login
az account set --subscription "SUBSCRIPTION-NAME"
az aks create --resource-group my_Resource_Group --name myAKSCluster --node-count 3 --enable-addons monitoring --generate-ssh-keys
az aks get-credentials --resource-group My_Resource_Group --name My-cluster
az acr create --resource-group My_Rsrc_Group --name registryname --sku Basic
az acr login --name uengineorg --expose-token
docker push use35registry.azurecr.io/cm-sandbox:v1

[AWS]
aws configure
eksctl create cluster --name (CLUSTER_NAME) --version 1.15 --nodegroup-name standard-workers --node-type t3.small --nodes 1 --nodes-min 1 --nodes-max 3
aws eks --region ap-northeast-2 update-kubeconfig --name (CLUSTER_NAME)
aws ecr create-repository --repository-name (REPOSITORY_NAME) --region ap-northeast-2
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin (283210891307).dkr.ecr.ap-northeast-2.amazonaws.com
docker push (283210891307).dkr.ecr.ap-northeast-2.amazonaws.com/(IMAGE_NAME):latest
===========================================================================================
eksctl create cluster --name user12-cluster --version 1.15 --nodegroup-name standard-workers --node-type t3.small --nodes 1 --nodes-min 1 --nodes-max 3
==========================================================================================

What is CI/CD?
- waterfall 방식에서 agile방식으로 
- Devops의 핵심은 개발자와 테스터 , 고객이 모든 단계에 참여 

**Continuous Integration : 지속적인 통합  ->도커라이징 과정 까질ㄹ Ci
코드를 커밋만 치면 자동으로 빌드, 통합, 테스트 하는 과장 

**Continuous Deployment : 지속적인 배포 ->컨테이너라이징(이미지를 컨테이너 객체생성하는것) 과정까지 CD 
CI가 이루어지고 난 후에 운영환경까지 배포를하여 실제 사용자가 사용할 수 있게끔 하는 단계 

==============================================================================================
Contractor :  API 규약 
consumer 가 provider에게 테스트 작성 하는 것 
==============================================================================================
새로운버전 출시 : rollout, undo하면 돌아감 
==============================================================================================
형상관리 
SVN :  개발자가 자신만의 버전 history를 가질 수 없음
GIT : 브랜치 & merge 
==============================================================================================
git 은 우분투에 원래 깔려있대 ~

**추적정보 생성해주기
skcc@SKCC18D00085:~/git2$ git config --global user.email seoyeon2924aa@gmail.com
skcc@SKCC18D00085:~/git2$ git config --global user.name seoyeon2924

git add 하면 staging area 라고 하는 곳에 한번 올라가고 
git commit하면 내 로컬 레파지토리에 올라가는거고 
git push를 해야 최종적으로 git repository에 올라감 


skcc@SKCC18D00085:~/git2$
skcc@SKCC18D00085:~/git2$ echo test > test.java
skcc@SKCC18D00085:~/git2$ ll
total 0
drwxrwxrwx 1 skcc skcc 4096 May 18 10:54 ./
drwxr-xr-x 1 skcc skcc 4096 May 18 10:49 ../
drwxrwxrwx 1 skcc skcc 4096 May 18 10:50 .git/
-rw-rw-rw- 1 skcc skcc    5 May 18 10:54 test.java
skcc@SKCC18D00085:~/git2$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        test.java

nothing added to commit but untracked files present (use "git add" to track)
skcc@SKCC18D00085:~/git2$ git add test.java
skcc@SKCC18D00085:~/git2$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   test.java

skcc@SKCC18D00085:~/git2$ git commit test.java
Aborting commit due to empty commit message.
skcc@SKCC18D00085:~/git2$ git commit -m "first commit"
[master (root-commit) 242a36c] first commit
 1 file changed, 1 insertion(+)
 create mode 100644 test.java
skcc@SKCC18D00085:~/git2$ git status
On branch master
nothing to commit, working tree clean
skcc@SKCC18D00085:~/git2$

skcc@SKCC18D00085:~/git2$ git remote add origin https://github.com/seoyeon2924/user12-repo.git
skcc@SKCC18D00085:~/git2$ git remote -v
origin  https://github.com/seoyeon2924/user12-repo.git (fetch)
origin  https://github.com/seoyeon2924/user12-repo.git (push)
skcc@SKCC18D00085:~/git2$ git push -u origin master
Username for 'https://github.com': seoyeon2924
Password for 'https://seoyeon2924@github.com':
Counting objects: 3, done.
Writing objects: 100% (3/3), 217 bytes | 217.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/seoyeon2924/user12-repo.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
skcc@SKCC18D00085:~/git2$

===============================================================================================
**아마존이 제공하는 CI/CD Tool 에 대해서 배울거임
아마존이 Code Star라는 기업을 인수했음
1.관리콘솔 접속 ,  Region 확인 
2. CodeStar 검색 후 접속 
※AWS Lamda를 사용하면 백엔드 개발자는 진짜 백엔드개발만 하면 되고, 나머지는 AWS가 다 알아서 해줌
3. java spring EC2선택 , 프로젝트 정보 입력 (user12-codestar), repository 선택 -> aws codecommit(aws가 제공하는 형상관리)
4. 프로젝트 생성 -> EC2키페어 없대. EC2라는 VM에 올라가야되는데 지금 연결정보가 없단거임
5. 아마존관리콘솔에서 EC2 -> 키페어 ->키페어생성(파일형식 PEM?  위에거 선택)
6.표시이름 user12 , 이메이렝 그냥 내이메일
7. tool 선택 건너뛰기.
8. codestar -> pass환경부터 제공(즉, IDE 부터 제공한다. 개발환경을 제공한다), 모니터링 툴까지 제공함  -> 통합관리툴역할을 함 : devops의 팀을 위한 홈페이지 역할을 할 수있음
정리 코드스타는 devops total 관리 홈페이지구낭 !
====================================================================================================
코드스타 하나씩 살펴보기 
1. 코드커밋
 ->아마존이 제공하는 private git repository야 
 -> 처음에 스프링을 선택했기 때문에 스프링 예제가 있어 
 ->buildspec.yaml : MVN이 있는거 보니까 CI를 담당하는 yaml이군용 ~
 ->appspec.yaml : CD담당 yaml-> build면 kubectl이 있어야 되는데 ? 왜 없엉? 아마존은 관리콘솔상에는 쿠버네티스, EKS를 메뉴를 통해서 하는 케이스는 없다 
 EKS를 관리콘솔에서 매뉴로 할수는 없음
 IAM 에 가면 codecommit에 가ㅗㄴ한 https git 자격증명 에서 자격 토큰 만들 수 있음
 
 2. 코드빌드
 애플리케이션-애플리케이션생성
 이름 : user12-application
 플랫폼 : 타겟이 보여짐 
 오전에 EKS를 만들었는데 EKS가 없다 ? 그래서 생성하는게 의미가 없다 ?
 우리는 곧 배포 타겟이 EKS 가 올라올거에용
 곧 바뀔거다. 
 EKS도 타켓으로 올라올거다 
 
 하지만 쨋든 우리는 EKS로 배포할거양양
 
 =============================================================================================================
아마존의 CI/CD 

CICD 파이프라인이 buildspec.yml 에 다 들어있음 

prebuild : 로그인 하는거야 
build : mvn package
postbuild : 나의 ECR에다가 push 
===================================================================


[프로젝트구성]
ECR repository 271153858532.dkr.ecr.eu-central-1.amazonaws.com/
개발자 도구
CodeBuild
빌드 프로젝트
빌드 프로젝트 생성

빌드 뱃지 활성화 -> 아이콘 붙음
----------------------------------------------------------------
[소스]
소스 탭에서  github -> github 에 연결 , OAuth 를 사용해서 연결, 토큰을 aws에 갖다 논다
----------------------------------------------------------------
[기본소스 webhook 이벤트] 
webhook 이벤트 선택 
----------------------------------------------------------------
[환경]
관리형 이미지 
환경유형 리눅스
런타임 -스탠다드v2
권한이 있음 체크! 
추가구성 - AWS 계정입력 
환경변수
CodeBuild 생성시 환경변수명
AWS_ACCOUNT_ID : 코드스타 ECR에서 볼수있음,   271153858532
KUBE_URL : 
KUBE_TOKEN : 

Buildspec 
buildspec file 사용 체크 
나머지는 default값!
저장
======================================================================
캐쉬적용
build cache : S3 라는 객체를 제공함
S3 : 버킷 만들기 
-> 만들고 빌드 상세정보의 아티팩트 창에서 언제든지 수정할 수있다
======================================================================
ecr연결

================================================================
eks 연결(  내가 만든클러스터의 토큰 정보 와 , 엔드포인트 가져와서 빌드 상세내역의 환경변수로 추가)

엔드포인트 복사 
https://27BA6F5CB82AA27D0021B4B792F67939.gr7.eu-central-1.eks.amazonaws.com

skcc@SKCC18D00085:~$ cat <<EOF | kubectl apply -f -
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: eks-admin
>   namespace: kube-system
> EOF
serviceaccount/eks-admin created
skcc@SKCC18D00085:~$

-> 계정만 만듬 

skcc@SKCC18D00085:~$ cat <<EOF | kubectl apply -f -
> apiVersion: rbac.authorization.k8s.io/v1beta1
> kind: ClusterRoleBinding
> metadata:
>   name: eks-admin
> roleRef:
>   apiGroup: rbac.authorization.k8s.io
>   kind: ClusterRole
>   name: cluster-admin
> subjects:
> - kind: ServiceAccount
>   name: eks-admin
>   namespace: kube-system
> EOF
clusterrolebinding.rbac.authorization.k8s.io/eks-admin created

-> 역할을 만듬

skcc@SKCC18D00085:~$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep eks-admin | awk '{print $1}')
Name:         eks-admin-token-glwvc
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name: eks-admin
              kubernetes.io/service-account.uid: 2e661e7a-09ca-47ea-9944-8c29df87e9c6

Type:  kubernetes.io/service-account-token

Data
====
namespace:  11 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJla3MtYWRtaW4tdG9rZW4tZ2x3dmMiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZWtzLWFkbWluIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQudWlkIjoiMmU2NjFlN2EtMDljYS00N2VhLTk5NDQtOGMyOWRmODdlOWM2Iiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50Omt1YmUtc3lzdGVtOmVrcy1hZG1pbiJ9.ei0jkw_M-Y2V6YNe7oRdykHUGoQIusACMfYXNrrPyUaiiE1DexXOFgLC_6WXP1dBlFTEYGR8Q3aKYluGys_L6uPucUriqbQLCV5QsCce0g0Z08nw1AiF4YZmQU_Y41NnjRFIqZuJyo_LSN7f9DUIU_i4Nec-2xkqjGvGaVc0rjzofiNd8ccX-E-HPIuxkQhleq03jVK6N_QBYrAxoSFn3X8hzo0S00XwCcLYkJz5YU6vFmGXQzCrwBUauCeXvrQyY7jVywbkb9fLvichShF2C5jtjHvoTLemfL8tS0UCdHgPI5pn61D29pBaJ_W-3-AXYyg-1nL3n_7s6SK4uS-Wtw
ca.crt:     1025 bytes
skcc@SKCC18D00085:~$

->토큰이 생성됨 


**토큰
eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJla3MtYWRtaW4tdG9rZW4tZ2x3dmMiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZWtzLWFkbWluIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQudWlkIjoiMmU2NjFlN2EtMDljYS00N2VhLTk5NDQtOGMyOWRmODdlOWM2Iiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50Omt1YmUtc3lzdGVtOmVrcy1hZG1pbiJ9.ei0jkw_M-Y2V6YNe7oRdykHUGoQIusACMfYXNrrPyUaiiE1DexXOFgLC_6WXP1dBlFTEYGR8Q3aKYluGys_L6uPucUriqbQLCV5QsCce0g0Z08nw1AiF4YZmQU_Y41NnjRFIqZuJyo_LSN7f9DUIU_i4Nec-2xkqjGvGaVc0rjzofiNd8ccX-E-HPIuxkQhleq03jVK6N_QBYrAxoSFn3X8hzo0S00XwCcLYkJz5YU6vFmGXQzCrwBUauCeXvrQyY7jVywbkb9fLvichShF2C5jtjHvoTLemfL8tS0UCdHgPI5pn61D29pBaJ_W-3-AXYyg-1nL3n_7s6SK4uS-Wtw
=============================================================================================================================

