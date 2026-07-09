# AWS-EC2-GitLab-
# 🚀 AWS EC2 기반 GitLab 구축 및 로컬 인프라 파이프라인 연동 가이드

AWS EC2 가상 서버에 Docker를 사용하여 독립적인 GitLab 환경을 구축하고, 로컬 개발 환경(IntelliJ)과 원격으로 연동하여 소스코드를 안전하게 Push하는 인프라 실습 과정을 정리한 저장소입니다.

---

## 📌 전체 흐름 한눈에 보기
1. **AWS EC2 인스턴스 생성** 및 방화벽(보안 그룹) 설정
2. **Docker 기반 GitLab CE 설치** 및 컨테이너 구동
3. **AWS 로드밸런서(ALB) 연결** 및 대상 그룹 헬스 체크 예외 처리
4. **GitLab 초기 비밀번호 추출** 및 관리자 로그인
5. **로컬 컴퓨터(IntelliJ) SSH 키 등록** 및 Personal Access Token 발급
6. **Git 원격 저장소 주소 매핑 및 첫 소스코드 Push**

---

## 🛠️ Step-by-Step 구축 가이드

### STEP 1. AWS EC2 인스턴스 생성 & 보안 그룹 설정
GitLab 서버를 안정적으로 구동하기 위한 클라우드 인프라의 뼈대를 만듭니다.

* **인스턴스 사양 권장:** 최소 `c5a.xlarge` 이상 (GitLab 엔진 구동을 위해 최소 4GB~8GB RAM 필수)
* **보안 그룹 인바운드 규칙 (Inbound Rules):** 외부 접근 및 웹 서비스 개방을 위해 아래 포트를 무조건 `0.0.0.0/0` (Anywhere)으로 개방합니다.

| 프로토콜 | 포트 범위 | 설명 |
| :--- | :--- | :--- |
| **SSH** | `22` | 로컬 터미널에서 EC2 리눅스 서버로 원격 제어 접속하는 문 |
| **HTTP** | `80` | 웹 브라우저 창에 주소를 입력해 GitLab GUI 웹사이트에 접속하는 문 |
| **HTTPS** | `443` | SSL 보안 웹 접속용 웹 표준 포트 |

---

### STEP 2. EC2 서버 내 Docker 기반 GitLab 설치
EC2 리눅스 내부에서 Docker 가상화 컨테이너 기술을 활용해 GitLab을 초고속으로 빌드하고 구동합니다.

```bash
# 1. 호스트 서버의 Docker 엔진 가동
sudo systemctl start docker

# 2. Docker 구동 옵션을 지정하여 GitLab 최신 이미지 다운로드 및 컨테이너 실행
sudo docker run --detach \
  --hostname gitlab.example.com \
  --publish 443:443 --publish 80:80 --publish 2222:22 \
  --name gitlab \
  --restart always \
  --volume $GITLAB_HOME/config:/etc/gitlab \
  --volume $GITLAB_HOME/logs:/var/log/gitlab \
  --volume $GITLAB_HOME/data:/var/opt/gitlab \
  --shm-size 256m \
  gitlab/gitlab-ce:latest


