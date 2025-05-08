
## 1. 개요

### 1.1. 과제 목표

본 단계에서는 기존 Docker 기반 단일 서버 환경에서 Docker 컨테이너를 직접 운영하던 구조를 , Kubeadm을 통한 Kubernetes 클러스터 기반 고가용성, 확장성, 자동화를 갖춘 인프라를 설계 및 전환하는 것이다. 이를 위해 기존 시스템 분석, 전환 필요성 도출, kubeadm 기반 아키텍쳐 설계, 배포 운영 전략, 장애 대응 시나리오 등을 설명하는 것을 목표로 한다. 

### 1.2. 이전 단계에서의 문제점

기존에는 Docker 컨테이너를 단일 서버(EC2) 상에서 직접 관리하는 방식으로 서비스를 운영하였다. 초기에는 단순하고 빠른 배포가 가능했으나, 트래픽 증가 및 서비스 복잡성 증대에 따라 다음과 같은 문제점이 발생하였다:

- 수평 확장 불가로 인한 자원 한계
    - EC2 하나에서 모든 컨테이너를 통제하다보니 CPU, Memory 자원의 한계 결계
- 서버 단일 장애로 전체 서비스 중단 위험
- 수동 컨테이너 관리에 따른 운영 부담 증가
- 무중단 배포 및 롤백 체계 부재
- 네트워크 및 보안 정책 관리 한계

→ 이러한 문제를 해결하고자 **Pod 단위로 세밀하게 분산 및 관리** 가능한 Kubernetes 클러스터 도입이 필요하게 되었고, 이를 위해 **Kubeadm 기반 직접 구축**을 선택했다.

## 2. Kubeadm 기반 클러스터 설계 및 오케스트레이션

### 2.1. Kubeadm 도입 이유

앞서 언급한 문제들을 해결하고자 현 단계에서 Kubernetes 클러스터 구성 도입을 하고자 함. 

현재 서비스는 단일 서버를 넘어 다양한 마이크로서비스(Next.js, Spring Boot, DB, Redis 등)를 구성하고 있으며, 고가용성, 확장성, 그리고 무중단 배포를 요구한다.

이에 따라 다음과 같은 이유로 Kubernetes 클러스터 구성이 필요하다:

- **수십 개 이상의 컨테이너 서비스**를 안정적으로 운영하기 위함
- **오토스케일링** 및 **부하 분산** 지원
- **무중단 Rolling Update** 적용
- **Self-healing**(자동 복구) 기능 확보
- 무중단 배포 및 자동 롤백 기능 강화
- GitOps 및 Helm Chart를 통한 자동화된 배포 체계 구축 가능
- AWS EKS/GKE 대비 비용 절감

### 2.2 Kubeadm 사전 시스템 준비 및 설치 (Master + Worker)

| 노드 종류 | 주요 역할 | 구성 서비스 |
| --- | --- | --- |
| Master Node (AWS) | 클러스터 제어판(Control Plane) 관리 | etcd, API Server, Controller Manager, Scheduler |
| Worker Node 1 (AWS) | 애플리케이션 워크로드 처리 | Next.js Frontend Pod, Spring Boot Backend Pod |
| Worker Node 2 (AWS) | 인프라/DB 처리 전담 | NGINX Ingress Controller, ArgoCD, MySQL DB, Redis |
| GCP 클러스터 | AI 서비스 처리 | FastAPI, ChromaDB |

각 워커 노드를 띄위기 위한 EC2 ubuntu 버전을 선택할때 각 버전은 22.04(jammy)만 가능 

- `ami-08bfb0e99afebd8a3` → Arm 버전: kubeadm 설치/호환 복잡함
- `ami-0008359285e486aec` → SQL Server 포함: 불필요하고 무거움
- `ami-0d5bb3742db8fc264` → Ubuntu 24.04: 아까 실패한 원인

---

🔹 1. Swap 비활성화

→ Kubernetes의 `kubelet`은 메모리 예측 가능한 동작을 원하기 때문에 swap이 꺼져 있어야 함. 

```bash
sudo swapoff -a. #현재 활성화된 swap 공간을 즉시 비활성화
sudo sed -i '/ swap / s/^/#/' /etc/fstab # 재부팅해도 swap이 다시 켜지지 않도록 설정
```

| 항목 | 설명 |
| --- | --- |
| ❗ 왜 필요한가? | Kubernetes의 `kubelet`은 **메모리 예측 가능한 동작**을 원하기 때문에 **swap이 꺼져 있어야 합니다.** |
| `swapoff -a` | 현재 활성화된 swap 공간을 즉시 비활성화 |
| `/etc/fstab` 수정 | 재부팅해도 swap이 다시 켜지지 않도록 설정 |

🔹 2. **커널 모듈 로드 설정**

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

| 항목 | 설명 |
| --- | --- |
| ❗ 왜 필요한가? | Kubernetes가 네트워크(CNI 플러그인 포함)를 제대로 관리하려면 **이 모듈들이 반드시 활성화**돼야 함 |
| `overlay` | containerd에서 사용하는 계층형 파일 시스템 드라이버 |
| `br_netfilter` | 브리지 네트워크 위에서도 `iptables` 필터링을 허용 |
| `modprobe` | 해당 모듈을 커널에 즉시 로드 |

🔹 3. **네트워크 sysctl 설정**

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system

```

| 항목 | 설명 |
| --- | --- |
| `bridge-nf-call-iptables` | 브릿지 네트워크의 패킷도 `iptables`로 필터링 가능하게 설정 |
| `ip_forward = 1` | IP 포워딩 허용 (Pod 간 통신, 외부 접근 필수) |
| `sysctl --system` | 위 설정 파일들을 실제 커널 파라미터에 반영 |
| ❗ 왜 필요한가? | Kubernetes는 Pod 간 통신, NAT 등 다양한 네트워크 처리를 하는데 이 설정들이 없으면 **CNI(예: Calico, Flannel)가 제대로 작동하지 않고, Pod 간 네트워크가 끊깁니다.** |

### 2.3 containerd 설치 및 systemd 연동 (Master + Worker)

🔹 1. containerd 설치

```bash
bash
복사편집
sudo apt update
sudo apt install -y containerd
```

| 항목 | 설명 |
| --- | --- |
| ❗ 왜 필요한가? | Kubernetes는 Pod을 실행하기 위해 컨테이너 런타임이 필요합니다. |
| `containerd` | 쿠버네티스가 사용하는 **컨테이너 런타임** (Docker의 내부 컴포넌트에서 분리된 것) |

🔹 2. containerd 기본 설정파일 생성

```bash
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

| 항목 | 설명 |
| --- | --- |
| `/etc/containerd/config.toml` | containerd의 모든 동작을 제어하는 설정파일입니다. |
| 없으면 기본값으로 동작하지만, Kubernetes와 호환성 위해 직접 생성해줍니다. |  |

---

🔹 3. systemd cgroup 드라이버 설정

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

| 항목 | 설명 |
| --- | --- |
| ❗ 왜 필요한가? | 이 설정이 다르면 **Pod 실행 시 오류 발생 가능** (특히 고부하 시 문제 생김) |
| `SystemdCgroup = true` | kubelet과 containerd가 **같은 방식(systemd)으로 리소스를 관리**하도록 맞추는 설정 |

---

🔹4. containerd 재시작 및 부팅 시 자동 실행 설정

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

| 항목 | 설명 |
| --- | --- |
| `restart` | 변경된 설정을 반영하며 containerd 재시작 |
| `enable` | 시스템 부팅 시 자동으로 containerd 실행되게 설정 |

### 2.4. kubeadm, kubelet, kubectl 설치  (Master + Worker)

---

🔹1. 새로운 GPG 키 등록 (v1.28 기준)

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

🔹2. Kubernetes 저장소 추가

```bash
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | \
sudo tee /etc/apt/sources.list.d/kubernetes.list
```

🔹3. 설치 및 버전 고정

```bash
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

---

### 2.5. 클러스터 초기화 (Master)

> 이 작업은 마스터 노드 1대에서만 실행합니다.
> 

---

🔹 1. `kubeadm init` 실행

```bash
sudo kubeadm init \
  --pod-network-cidr=**10.244.0.0/16** \
  --kubernetes-version=1.28.0
```

| 옵션 | 설명 |
| --- | --- |
| `--pod-network-cidr` | 네트워크 플러그인(CNI)이 사용할 Pod IP 범위.  |
| `--kubernetes-version` | 설치할 쿠버네티스 버전 (생략해도 됨, 현재 v1.28 설치 중이므로 일치시킴) |

**!! 무조건 t3.small 이상은 되어야 kubeadm 이 정상적으로 동작합니다.  (2 vCPU, 2GB RAM)**

```html
ubuntu@ip-10-20-2-203:~$ sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --kubernetes-version=1.28.0
[init] Using Kubernetes version: v1.28.0
[preflight] Running pre-flight checks
error execution phase preflight: [preflight] Some fatal errors occurred:
        [ERROR NumCPU]: the number of available CPUs 1 is less than the required 2
        [ERROR Mem]: the system RAM (957 MB) is less than the minimum 1700 MB
[preflight] If you know what you are doing, you can make a check non-fatal with `--ignore-preflight-errors=...`
To see the stack trace of this error execute with --v=5 or higher
```

⏳ 출력 예시 (중요)

설치 완료되면 다음과 같은 메시지가 나옵니다:

```
bash
복사편집
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Then you can join any number of worker nodes by running the following on each as root:
  **kubeadm join 10.20.2.203:6443 --token 9m368f.146dujmbdmr6ukfo \
        --discovery-token-ca-cert-hash sha256:b84b602883851737567862146c873f0331802b463e718fe674d35bedfc131140** 
```

🔹 2. kubectl 사용 준비

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

🔹 3. Worker 조인 명령 복사

🔹4. 마스터 초기화 확인

```bash
kubectl get nodes
```

→ 마스터 노드 1개가 `NotReady` 상태로 보이는데 CNI 설치 전까진 NotReady가 정상

🔹5. Worker 노드에서  kubeadm 조인 

```bash
sudo kubeadm join <마스터-IP>:6443 --token <...> \
    --discovery-token-ca-cert-hash sha256:<...>
```

—> 방화벽 설정도 확인! 

| 유형 | 프로토콜 | 포트 범위 | 소스 |
| --- | --- | --- | --- |
| **Custom TCP** | TCP | **6443** | **프라이빗 서브넷 CIDR** (예: `10.20.0.0/16`) or **Worker 보안 그룹 ID** |

> ⛔ 절대 0.0.0.0/0 열지 마세요! (K8s API는 외부로 노출되면 위험)
> 

마스터 노드에서:

```
ubuntu@ip-10-20-2-203:~$ kubectl get nodes
NAME             STATUS   ROLES           AGE     VERSION
ip-10-20-2-203   Ready    control-plane   5h43m   v1.28.15
ip-10-20-2-21    Ready    <none>          5h42m   v1.28.15
ip-10-20-2-42    Ready    <none>          5h42m   v1.28.15
ubuntu@ip-10-20-2-203:~$ 

```

> 모두 STATUS=Ready면 클러스터 완성! 🎉
> 

---

### 2.6: Calico 설치 (Pod 네트워크 구성)

> kubeadm init 이후에 마스터 노드는 기본적으로 NotReady 상태입니다.
> 
> 
> ➜ **CNI (Container Network Interface)** 플러그인을 설치해야 노드가 Ready 상태가 됩니다
> 

---

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

kubectl get pods -n kube-system

calico-kube-controllers-...
calico-node-...
coredns-...
kube-proxy-...
```

> 이 명령어는 Calico의 모든 리소스를 설치합니다:
> 
> - Calico 컨트롤러
> - CNI 설정
> - `kube-system` 네임스페이스 내 데몬셋 구성

---

```html
ubuntu@ip-10-20-2-203:~$ kubectl get pods -n kube-system -o wide
NAME                                       READY   STATUS    RESTARTS   AGE     IP              NODE             NOMINATED NODE   READINESS GATES
calico-kube-controllers-5fc7d6cf67-thlnl   1/1     Running   0          47m     192.168.183.1   ip-10-20-2-203   <none>           <none>
calico-node-c4pw8                          0/1     Running   0          3m8s    10.20.2.21      ip-10-20-2-21    <none>           <none>
calico-node-fkzt6                          0/1     Running   0          3m10s   10.20.2.42      ip-10-20-2-42    <none>           <none>
calico-node-sdq7t                          0/1     Running   0          47m     10.20.2.203     ip-10-20-2-203   <none>           <none>
coredns-5dd5756b68-hr5f9                   1/1     Running   0          60m     192.168.183.2   ip-10-20-2-203   <none>           <none>
coredns-5dd5756b68-wfbnh                   1/1     Running   0          60m     192.168.183.3   ip-10-20-2-203   <none>           <none>
etcd-ip-10-20-2-203                        1/1     Running   0          60m     10.20.2.203     ip-10-20-2-203   <none>           <none>
kube-apiserver-ip-10-20-2-203              1/1     Running   0          60m     10.20.2.203     ip-10-20-2-203   <none>           <none>
kube-controller-manager-ip-10-20-2-203     1/1     Running   0          60m     10.20.2.203     ip-10-20-2-203   <none>           <none>
kube-proxy-2dngl                           1/1     Running   0          3m8s    10.20.2.21      ip-10-20-2-21    <none>           <none>
kube-proxy-pt9ft                           1/1     Running   0          3m10s   10.20.2.42      ip-10-20-2-42    <none>           <none>
kube-proxy-qnjpl                           1/1     Running   0          60m     10.20.2.203     ip-10-20-2-203   <none>           <none>
kube-scheduler-ip-10-20-2-203              1/1     Running   0          60m     10.20.2.203     ip-10-20-2-203   <none>           <none>
ubuntu@ip-10-20-2-203:~$ kubectl get nodes
NAME             STATUS   ROLES           AGE     VERSION
ip-10-20-2-203   Ready    control-plane   60m     v1.28.15
ip-10-20-2-21    Ready    <none>          3m16s   v1.28.15
ip-10-20-2-42    Ready    <none>          3m18s   v1.28.15
ubuntu@ip-10-20-2-203:~$ 
```

## 3. Kubeadm 기반 클러스터 세부 설계

![dfdfddfdf drawio](https://github.com/user-attachments/assets/b5704aa8-f3cf-4665-953b-2ef6f429ea35)


### 3-1. Bastion Host(퍼블릭)

기본적으로 모든 노드들은 프라이빗 서브넷에 존재하기 때문에 ssh 접속을 하기 위해서는 Bastion Host를 통해서 접근해야합니다. 

```html
	Host bastion
  Hostname 3.34.223.153
  User  ubuntu
  IdentityFile /Users/sanghyunjun/Desktop/FIles/mykey.pem

  Host master
  HostName 10.20.2.203
  User ubuntu
  IdentityFile /Users/sanghyunjun/Desktop/FIles/mykey.pem
  ProxyJump bastion

  # 워커 노드 1
  Host worker-1
  Hostname 10.20.2.21
  User ubuntu
  IdentityFile /Users/sanghyunjun/Desktop/FIles/mykey.pem
  ProxyJump bastion

	# 워커 노드 2
	Host worker-2
  Hostname 10.20.2.42
  User ubuntu
  IdentityFile /Users/sanghyunjun/Desktop/FIles/mykey.pem
  ProxyJump bastion
```

### **3-2. Master Node**

- **Master Node**는 Kubernetes 클러스터의 Control Plane으로서  클러스터 전반의 **상태 관리, 스케줄링, 클러스터 이벤트 조정**을 책임진다.
- 사용자의 요청(kubectl 명령어, API 호출 등)을 처리하고, 클러스터 리소스(Pod, Service 등)를 생성, 관리, 감시하는 기능을 수행한다.
- Master Node가 일시적으로 장애가 발생하더라도, 기존에 실행 중인 워커 노드와 파드들은 동작을 유지할 수 있지만, 새로운 배포나 스케줄링, 클러스터 설정 변경은 불가능해진다.

▪️ Master Node를 주요 컴포넌트

| 구성 요소 | 설명 |
| --- | --- |
| **etcd** | 클러스터의 모든 상태 정보를 저장하는 고가용성 분산 키-값 저장소. 클러스터의 단일 소스 오브 트루스(Source of Truth) 역할. |
| **kube-apiserver (api)** | Kubernetes API 요청을 받아 처리하는 핵심 컴포넌트. 인증, 인가, 데이터 유효성 검사, 클러스터 상태 제공. |
| **kube-scheduler (sched)** | 생성된 Pod들을 어떤 워커 노드에 배치할지 결정하는 컴포넌트. 자원 사용량, 정책 등을 고려해 최적의 노드를 선정. |
| **kube-controller-manager (c-m)** | 여러 종류의 컨트롤러(예: ReplicaSet Controller, Node Controller)를 관리하여 클러스터 상태를 실제 원하는 상태로 유지시킨다. |
| **cloud-controller-manager (c-c-m)** | 클라우드 벤더(AWS, GCP 등)와 관련된 컨트롤러를 관리하는 별도 컴포넌트. (예: 로드밸런서 생성, VM 상태 감시 등) |

> 그림에서 보인 것처럼 etcd, sched, c-m, c-c-m은 Master Node 내부에 있으며, API 서버를 통해 상호작용한다.
> 

### **3-3. Worker Node 1 (FE)**

→ Worker Node 1에서는 Namespace로 구분하여 Next.js와 Spring Boot를 각각 운영한다. 

### 📄 `namespace.yaml`

```yaml
yaml
복사편집
apiVersion: v1
kind: Namespace
metadata:
  name: frontend
---
apiVersion: v1
kind: Namespace
metadata:
  name: backend

```

1. **Next.js 서비스** 

`: Next.js`는 **Ingress 리소스, Service, Deployment**를 모두 구성하여, **HTTPS 기반 외부 트래픽을 받아 클러스터 내부로 연결**하는 구조이다.

- **Deployment**: 실제 실행되는 Pod를 정의하고 관리한다.
- → 여기서 ECR에 올라가있던 도커 이미지를가지고 온다.
    
    단! ECR Private 이미지인 경우에는 AWS ECR 에 접근하기 위해 인증 정보가 필요 
    
    ```html
    sudo apt update
    sudo apt install -y awscli
    
    ubuntu@ip-10-20-2-203:~$ aws configure
    AWS Access Key ID [None]: --------------------
    AWS Secret Access Key [None]: -----------------------------------
    Default region name [None]:  ap-northeast-2
    Default output format [None]: json
    ubuntu@ip-10-20-2-203:~$ aws ecr get-login-password --region ap-northeast-2 | \
    kubectl create secret docker-registry ecr-creds \
    --docker-server=084375578827.dkr.ecr.ap-northeast-2.amazonaws.com \
    --docker-username=AWS \
    --docker-password="$(aws ecr get-login-password --region ap-northeast-2)" \
    --namespace=backend
    secret/ecr-creds created
    ubuntu@ip-10-20-2-203:~$ kubectl get secret -n backend
    NAME        TYPE                             DATA   AGE
    ecr-creds   kubernetes.io/dockerconfigjson   1      4s
    ubuntu@ip-10-20-2-203:~$ 
    
    aws ecr get-login-password --region ap-northeast-2 | \
    kubectl create secret docker-registry ecr-creds \
    --docker-server=084375578827.dkr.ecr.ap-northeast-2.amazonaws.com \
    --docker-username=AWS \
    --docker-password="$(aws ecr get-login-password --region ap-northeast-2)" \
    --namespace=backend
    ```
    
    - 📄 `deployment.yaml`
        
        ```html
        # backend-deployment.yaml
        apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: next-deployment
          namespace: frontend
        spec:
          replicas: 2
          selector:         # 어떤 Pod를 관리할지 정의 (label 기준)
            matchLabels:
              app: next   # 아래 template의 label과 일치해야 함
          template:          # 생성될 Pod의 템플릿 정의
            metadata:
              labels:
                app: next  # Pod에 붙는 label (Service에서 이걸로 찾음)
                
            spec:
              containers:
              - name: next
                image: 084375578827.dkr.ecr.ap-northeast-2.amazonaws.com/my-app-frontend:frontend-latest # 사용할 Docker 이미지 (ECR 주소 + 태그)
                ports:
                - containerPort: 3000   # 컨테이너가 노출하는 포트 (Spring Boot 기본 포트)
              imagePullSecrets:
                - name: ecr-creds          # 컨테이너가 노출하는 포트 (Spring Boot 기본 포트)
        ```
        
- **Service**: 내부 Kubernetes 네트워크 상에서 Pod에 안정적으로 접근할 수 있도록 연결해주는 가상 IP를 제공한다.
    - 📄 `service.yaml`
        
        ```html
        # backend-service.yaml
        apiVersion: v1
        kind: Service
        metadata:
          name: next-service
          namespace: frontend
        spec:
          selector:
            app: next
          ports:
          - port: 80              # 클러스터 내에서 노출할 포트 (Service의 포트)
            targetPort: 3000       # 실제 연결될 Pod 내 컨테이너 포트
        
        ```
        
- **Ingress**: 외부 트래픽(HTTP/HTTPS 요청)을 Kubernetes 클러스터 내부의 특정 Service로 라우팅하는 역할을 한다.
    - 📄 `ingress.yaml`
        
        ```html
        metadata:
          name: frontend-ingress
          namespace: frontend
          annotations:
            nginx.ingress.kubernetes.io/rewrite-target: /
        spec:
          ingressClassName: nginx
          rules:
            - http:
                paths:
                  - path: /
                    pathType: Prefix
                    backend:
                      service:
                        name: next-service
                        port:
                          number: 3000
        ```
        

### **3-4. Worker Node 1 (BE)**

- **Deployment**: Spring Boot 어플리케이션 Pod을 정의하고 관리한다.
    
    → 여기서 ECR에 올라가있던 도커 이미지를가지고 온다. 
    
    단! ECR Private 이미지인 경우에는 AWS ECR 에 접근하기 위해 인증 정보가 필요 
    
    - 📄 `deployment.yaml`
        
        ```html
        # backend-deployment.yaml
        apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: spring-deployment
          namespace: backend
        spec:
          replicas: 2
          selector:         # 어떤 Pod를 관리할지 정의 (label 기준)
            matchLabels:
              app: spring   # 아래 template의 label과 일치해야 함
          template:          # 생성될 Pod의 템플릿 정의
            metadata:
              labels:
                app: spring   # Pod에 붙는 label (Service에서 이걸로 찾음)  
            spec:
              containers:
                - name: spring
                  image: 084375578827.dkr.ecr.ap-northeast-2.amazonaws.com/my-app-backend:backend-latest
                  ports:
                    - containerPort: 8080   # 컨테이너가 노출하는 포트 (Spring Boot 기본 포트)
              imagePullSecrets:
                - name: ecr-creds          # 컨테이너가 노출하는 포트 (Spring Boot 기본 포트)
        ```
        
- **Service**: 내부 통신용으로만 설정 (8080포트 사용)
    - 📄 `service.yaml`
    
    ```html
    # backend-service.yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: spring-service
      namespace: backend
    spec:
      selector:
        app: spring 
      ports:
      - port: 80              # 클러스터 내에서 노출할 포트 (Service의 포트)
        targetPort: 8080       # 실제 연결될 Pod 내 컨테이너 포트
    ```
    
- **Ingress:**
    - **SpringBoot는 ingress  리소스를 사용하지 않고**, Service를 통해서만 Pod에 접근하도록 설계되었음 → 이는 **Spring Boot 서비스가 외부에 직접 노출되지 않고**, 클러스터 내부의 다른 서비스와만 통신하기 위해 **내부 전용 서비스**로 설정되었음을 의미한다.

### **3-5. Worker Node 2 (NGINX Ingress Controller + NLB)**

**✅ NGINX Ingress Controller + NLB를 함께 도입한 이유** 

: Kubernetes에서는 Ingress Controller가 있어야 도메인 경로 기반 라우팅이 가능함. 즉, **도메인 또는 경로 기반으로 트래픽을 제어**하려면 Ingress Controller가 필요합니다. 대표적으로 AWS ALB Ingress Controller와 NGINX Ingress Controller가 있는데 요금적인 측면과 클러스터 내부 pod 를 활용할 수 있다는 점에서 NGNIX를 선택하게 되었습니다. 

| **항목** | **AWS ALB Ingress Controller** | **NGINX Ingress Controller** |
| --- | --- | --- |
| **설치 위치** | AWS 외부 리소스(ALB) | 클러스터 내부 Pod |
| **로드 밸런서 비용** | **ALB 1개당 요금 발생** | 단일 Ingress Controller Pod, 비용 없음 |
| **라우팅** | Host/Path 기반 지원 (제한적 커스터마이징) | 매우 정교한 라우팅 설정 가능 |
| **커스터마이징** | 제한적 (AWS annotation 위주) | ConfigMap, annotation, lua, custom template 등 **매우 유연** |
| **TLS/HTTPS 설정** | ACM 기반 (관리 편리함) | 자체 인증서 적용 가능 (cert-manager 등) |
| **복잡한 환경** | 멀티 클러스터/하이브리드 비효율 | 클러스터 내부 구조에 맞게 최적화 용이 |
| **실행 위치** | AWS 리소스(외부) | Pod(내부), **Private 네트워크 내 보안 유지 가능** |
- **Ingress Controller**는 Kubernetes 클러스터에서 생성된 **Ingress 리소스**를 감시(watch)하고, 해당 리소스에 맞게 트래픽 라우팅 규칙을 동적으로 설정하는 컴포넌트다.
- 이 프로젝트에서는 **NGINX Ingress Controller**를 사용하여 외부에서 들어오는 HTTP/HTTPS 요청을 Kubernetes 클러스터 내부 Service로 적절히 전달.
- NGINX는 단순한 웹 서버가 아니라, **Ingress 리소스를 해석해서 동적으로 리버스 프록시 역할**을 수행함.
    
    ```html
    kubectl label node <워커노드2의 이름> ingress=enabled
    
    helm repo update
      
    helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
      --namespace ingress-nginx \
      --create-namespace \
      --set controller.replicaCount=1 \
      --set controller.service.type=NodePort \
      --set controller.nodeSelector.ingress=enabled \
      --set controller.admissionWebhooks.enabled=false
      
    
    ```
    

**2. 외부 트래픽 수신(NLB 역할)**

클러스터 외부에서 Ingress로 접근하려면 **퍼블릭 IP가 있는 Load Balancer**가 필요합니다.

AWS에서는 **NGINX Ingress Service를 NodePort로 열고**,

그 위에 **Network Load Balancer (NLB)**를 올려서 트래픽을 받습니다.

NLB를 쓰는 이유는:

- **고정된 퍼블릭 IP를 제공**
- **L4 수준의 빠르고 가벼운 로드 밸런싱**
- **NodePort와 잘 연동**되며, 여러 AZ에 걸쳐도 고가용성 제공

![ㄴㅇㄹㄴㄹㅇㄴㄹㄴㅇ drawio](https://github.com/user-attachments/assets/70ff6301-3229-409e-9d5b-15d4c209b63c)


### 3-6. MySQL (Database 구성)

**MySQL**은 상태 저장형(Stateful) 애플리케이션으로, Pod가 재시작되거나 다른 노드로 이동하더라도 데이터의 영속성을 유지해야 한다.

- 이를 위해 Kubernetes에서는 PVC(Persistent Volume Claim)와 PV(Persistent Volume)를 사용해 안정적인 스토리지 연결을 보장해야함.
- 실제 데이터 저장소는 AWS의 EBS(Elastic Block Store)를 활용한다.

### ▪️ 구성 흐름

1. **PVC (Persistent Volume Claim)**:
    - MySQL Pod가 요구하는 스토리지 요청을 선언한다. (예: 스토리지 크기, 접근 모드 등)
2. **PV (Persistent Volume)**:
    - PVC 요청을 수락하고, AWS EBS 기반으로 실제 스토리지 볼륨을 프로비저닝한다.
3. **EBS (Elastic Block Store)**:
    - AWS 클라우드에서 제공하는 고가용성 Block Storage.
    - 고정된 물리 서버에 의존하지 않고, AZ 내에서 데이터 내구성과 복원성을 보장한다.

### ▪️ 구성 이유

| 항목 | 설명 |
| --- | --- |
| **데이터 영속성 확보** | Pod가 재시작되거나 다른 노드로 이동해도 데이터가 유지된다. |
| **고가용성** | EBS는 AZ 내 높은 내구성과 가용성을 보장한다. |
| **백업/복원 용이** | 스냅샷 기능을 통해 주기적 백업 및 복원이 가능하다. |
| **운영 편의성** | PVC/PV를 통해 Kubernetes 자원 관점에서 일괄적으로 스토리지를 관리할 수 있다. |

> 따라서 MySQL과 같은 Database 워크로드는 Stateless 애플리케이션과 달리 반드시 PVC-PV-EBS 기반 구조를 통해 안정적인 데이터 저장과 운영이 필요하다.
> 

### 3-7. Kafka 기반 알림톡 서비스 흐름

### 🔹 Spring Boot (Kafka Producer)

- **Namespace, Secret, Service, Deployment, Pod 구성**
- Kafka Producer 역할 명확히 표현됨
- 내부적으로 Kafka Broker로 메시지를 발행하는 화살표 적절함

### 🔹 Kafka Broker + Zookeeper

- Kafka Broker는 여러 개의 Pod로 구성됨 (StatefulSet 유추 가능)
- Zookeeper가 Kafka 메타데이터 및 클러스터 제어를 담당
- 위치와 방향성 모두 적절함

### 🔹 Kafka Consumer

- 카카오 알림톡 아이콘과 함께 배치된 Consumer 영역 명확함
- 여러 개의 Pod로 구성되어 소비 처리 병렬 가능성 표현됨
- Broker → Consumer 방향 흐름도 잘 반영됨

→ `Spring Boot`는 Kafka **Producer 역할**을 하며, 사용자의 요청이나 이벤트가 발생했을 때 메시지를 Kafka Broker에 발행한다.

→ Kafka Broker는 이 메시지를 큐에 저장하고, 적절한 Kafka **Consumer**가 이를 비동기적으로 구독하여 처리한다.

→ 이 구조는 **알림톡 서비스**와 같은 메시지 기반 이벤트 처리에 매우 적합하다.

→ Kafka Consumer는 메시지를 수신한 후 외부 알림 시스템(예: 카카오톡 API)을 호출하여 실시간 알림을 전송한다.

**→ Zookeeper**: Kafka의 메타데이터 관리 및 클러스터 노드 간 동기화를 위한 핵심 구성 요소이다.

## 4. 오케스트레이션 및 배포 전략

### 4-1. 오케스트레이션 구성

| 항목 | 방식 |
| --- | --- |
| 배포 관리 | Helm Chart를 이용하여 모든 서비스 배포                                                                    |
| CD 파이프라인 | GitHub Actions → ArgoCD 자동 연동 |
| 오토스케일링 | Metrics Server + HPA(Horizontal Pod Autoscaler) 사용 |
| 업데이트 전략 | Deployment 오브젝트 기반 Rolling Update |
| 장애 복구 | Deployment 자동 재시작 정책(RestartPolicy: Always) 설정 |
- Helm Chart 구조

```
helm/
  next/
    Chart.yaml
    values.yaml
    templates/
      deployment.yaml
      service.yaml
      ingress.yaml
  spring/
    Chart.yaml
    values.yaml
    templates/
      deployment.yaml
      service.yaml
      ingress.yaml
  nginx-ingress/
    Chart.yaml
    values.yaml
    templates/
      deployment.yaml
      service.yaml
      ingress.yaml
  argocd/
    Chart.yaml
    values.yaml
    templates/
      deployment.yaml
      service.yaml
      ingress.yaml

```

**→ GitHub Actions를 통해 Chart 업데이트 시 ArgoCD가 자동 배포 트리거**

- 서비스 세부 구성

| 서비스 | 파드 복제본 수 | 포트 | 볼륨 구성 |
| --- | --- | --- | --- |
| Next.js Frontend | 3 개 | 3000 | 없음 |
| Spring Boot Backend | 3 개 | 8080 | 없음 |
| MySQL DB | 3개 (Leader + Replica 2개)  | 3306 | PV + PVC 구성 (EBS) |
| Redis | 3개(Master + Slave 2개 )      | 6379 | PV + PVC 구성 (EBS) |
| FastAPI AI 서버 (GCP) | 2 개 | 8000 | 없음 |
| ChromaDB (GCP) | 2 개  | 8001 | PV + PVC 구성 (GCP Persistent Disk) |
| Kafka/Zookeeper | 3개 이상  | 동적 포트  |  |

### 4-2. CI/CD 및 운영 자동화 상세 흐름

모든 서비스는 각기 **독립된 GitHub Repository**에서 관리되며, GitHub Actions 기반의 CI 파이프라인을 통해 운영된다.
![CI_CD_v4 drawio](https://github.com/user-attachments/assets/ab79312e-a717-4a79-a079-7662d2bc893a)

1. **CI 단계:**
    - 개발자가 `main` 또는 `develop` 브랜치에 코드를 Push하면 GitHub Actions가 트리거됨
    - 애플리케이션을 빌드하고, `Docker Image`를 생성하여 GCP의 `GCR` 또는 AWS의 `ECR`에 Push한다.
2. **CD 단계:**
    - Kubernetes 클러스터에 설치된 ArgoCD가 Helm Chart 저장소를 지속적으로 감시
    - 개발자가 Helm Chart의 `values.yaml` 또는 이미지 태그를 수정하여 Git에 Push하면
    - ArgoCD가 변경을 감지하고, Helm 기반으로 클러스터에 배포
3. **운영 이점:**
    - 서비스별 레포가 분리되어 있음에도 불구하고, Helm Chart를 통해 공통적인 배포 전략을 적용
    - Rollback이나 재배포 같은 경우에도  Helm + ArgoCD 조합으로 유연하게 대응 가능
    - GitOps 기반으로 구성되어 배포 히스토리 및 감사 추적이 용이
4. **장애 격리 및 확장성:**
    - 각 서비스는 **서로 독립적인 Deployment 및 Service 리소스**로 구성되어 있어
    → 특정 서비스 장애 시 다른 서비스에 영향 없음
    - Pod 단위로 수평 확장이 가능하며, HPA(Metrics 기반 오토스케일러)도 적용되어 부하 자동 대응 가능
5. **모니터링 체계 구축** 
    - 클러스터 및 서비스 메트릭은 **Prometheus**를 통해 수집된다.
    - 수집된 메트릭은 **Grafana 대시보드**에서 시각화하여 서비스 상태(트래픽, CPU/메모리 사용량, 에러율 등)를 실시간으로 모니터링한다.
    - 경고(Alerting)는 Prometheus AlertManager를 통해 Slack, Discord 등 외부 시스템으로 전송 가능하게 설정할 수 있다.