# 🌐 AWS 기반 3-Tier 엔터프라이즈 아키텍처 구축 프로젝트

> **AWS 가상 네트워크 환경(VPC) 위에 프레젠테이션(Nginx), 애플리케이션(Tomcat), 데이터베이스(RDS MySQL) 계층을 완전히 분리하고, ALB 및 Route 53을 연동하여 고가용성과 보안성을 극대화한 정석적 3-Tier 인프라 구축 프로젝트입니다.**

---

## 📄 프로젝트 보고서 원본
* [AWS 3-Tier Project 보고서 (PPTX) 보러가기](https://github.com/taehwan12/AWS-3-Tier-Project/blob/main/aws%203-tier.pptx)

<br>

## 👥 Team Information (4rsenal)
- **조장:** 전병욱
- **조원:** 신재섭, 정태환, 이은석, 권승빈

<br>

## 🛠️ Tech Stack & Environment
- **Cloud Infrastructure:** `AWS (VPC, Route 53, ALB, RDS MySQL)`
- **Server Architecture:** `Nginx (Web)`, `Apache Tomcat (WAS)`, `Bastion Host`
- **Languages & Tools:** `Ubuntu Server`, `Xshell`, `MySQL Workbench`, `Java / JSP`

---

## 📌 주요 수행 내용 (Key Features)

### 1️⃣ 고가용성 네트워크 인프라(VPC) 수동 설계
* [cite_start]**VPC 기본 네트워크 수립:** 핵심 가상 네트워크 대역인 `4RSENAL-VPC`($10.250.0.0/16$) 생성 [cite: 4461, 4462]
* [cite_start]**다중 가용 영역(AZ 2A, 2C) 기반 서브넷 격리 배정:** [cite: 4465, 4470]
  * [cite_start]**Public 계층 (Web):** `NGINX-PUB-2A` ($10.250.1.0/24$), `NGINX-PUB-2C` ($10.250.11.0/24$) [cite: 4466, 4467]
  * [cite_start]**Private 계층 (WAS):** `TOMCAT-PRI-2A` ($10.250.2.0/24$), `TOMCAT-PRI-2C` ($10.250.12.0/24$) [cite: 4471, 4472]
  * [cite_start]**Private 계층 (DB):** `DB-PRI-2A` ($10.250.3.0/24$), `DB-PRI-2C` ($10.250.13.0/24$) [cite: 4644]
* [cite_start]**게이트웨이 및 라우팅 설정:** 퍼블릭 외부 통신을 위한 인터넷 게이트웨이(`4RSENAL-IGW`)와 프라이빗 서버들의 아웃바운드 패치/통신을 위한 NAT 게이트웨이(`4RSENAL-NGW-2A`)를 각각 맞춤형 라우팅 테이블(`4RSENAL-RT-PUB / PRI`)에 바인딩 매핑 완료 [cite: 4475, 4480, 4484, 4489]

### 2️⃣ 배스천 호스트(Bastion) 구축 및 보안 터널링
* [cite_start]**진입점 서버 보안:** 전용 서브넷 대역에 `4RSENAL-VPC-Bastion-PUB-2A` 호스트를 빌드하여 프라이빗 인프라를 위한 철저한 단일 진입점 가동 [cite: 4547, 4555]
* [cite_start]**인증 키 페어 이관:** 로컬 마스터 환경에서 외부 노출이 차단된 안전한 SFTP 채널을 통해 대상 EC2용 프라이빗 키(`4RSENAL.pem`)를 배스천 서버의 내부 `.ssh/` 경로로 은밀하게 복사 처리 [cite: 4574, 4598, 4599]
* [cite_start]**내부 망 망결합 터널링:** 내부 CLI 프롬프트 상에서 config 프로필 자동화를 수행하여 퍼블릭 IP가 없는 프라이빗 WAS 서버군으로의 SSH 보안 우회 세션 관리 최적화 [cite: 4521, 4526, 4597]

### 3️⃣ 3-Tier 계층별 서비스 구축 및 연동 연계 (Nginx - Tomcat - RDS)
[cite_start]프로젝트의 목표인 멀티 티어 서비스의 유기적 통신을 위해 각 레이어별 전용 패키지를 커스텀 엔지니어링했습니다. [cite: 4631, 4657, 4668]

| 계층 (Layer) | 주요 구성 및 설정 파일 관리 내용 | 연동 처리 기술 |
| :--- | :--- | :--- |
| **Presentation** | [cite_start]다중 퍼블릭 서브넷에 Nginx 웹서버 이중화 구성, 프록시 설정 수정을 통해 프라이빗 WAS로 트래픽 토스 [cite: 4449, 4603, 4633] | [cite_start]`Nginx CLI`, `index.html` [cite: 4602, 4610] |
| **Application** | [cite_start]프라이빗 서브넷 내 Java/Tomcat 구동 환경 수립, `tomcat.service` 유닛 등록 및 시스템 최적화 [cite: 4450, 4623, 4630] | [cite_start]`JDK`, `Tomcat`, `server.xml` [cite: 4625, 4664] |
| **Data Access** | [cite_start]고가용성 DB 서브넷 그룹 지정 후 RDS 인스턴스 전개, Workbench를 통해 스키마 정의 및 초기 데이터 적재 [cite: 4650, 4659, 4662] | [cite_start]`RDS MySQL`, `Workbench` [cite: 4442, 4654, 4661] |

### 4️⃣ ALB 부하분산 및 Route 53 도메인 포워딩
* [cite_start]**Application Load Balancer 연동:** HTTP(80번 포트) 인바운드를 전면 수신하는 퍼블릭 로드밸런서 `4RSENAL-ALB` 생성 및 전용 방화벽(`4RSENAL-ALB-SG`) 바인딩 [cite: 4578, 4579, 4587]
* [cite_start]**대상 그룹(Target Group) 묶음:** 이중화 가동 중인 퍼블릭 웹서버 가상머신(`NGINX-PUB-2A`, `PUB-2C`)을 그룹(`4RSENAL-ALB-TG`)에 바인딩하여 라운드로빈 기반 로드밸런싱 인프라 확보 [cite: 4582, 4584, 4620]
* [cite_start]**Route 53 별칭 DNS 관리:** 가비아에서 연동한 퍼블릭 호스팅 영역 `je0nbang.shop` 및 서브도메인 `www.je0nbang.shop` 레코드를 생성하여 트래픽 유입 채널 최종 다이렉트 매핑 [cite: 4494, 4495, 4590]

### 5️⃣ 종단 간(End-to-End) 트래픽 검증 및 동작 확인
* [cite_start]**리버스 프록시 연동 확인:** 사용자가 도메인 주소로 인바운드 접근 시 퍼블릭 웹 서버가 프라이빗 계층의 톰캣 웹 애플리케이션 컨텍스트를 정상 로드하는지 확인 [cite: 4634, 4637]
* [cite_start]**트랜잭션 파이프라인 최종 검증:** 웹 어플리케이션 내 실제 게시글 작성(Write) 테스트를 수행하여 Tomcat 서비스와 RDS 데이터베이스 인스턴스 간 가상 네트워크 커넥션 풀 통신이 완벽하게 트랜잭션을 체결하고 영구 적재하는 동작 검증 성공 [cite: 4671, 4672, 4674, 4675]

---

## 📈 배운 점 및 성과 (Retrospective)
- [cite_start]**웹/앱/DB 3-Tier 원리 완벽 습득:** 각 컴퓨팅 계층을 물리·논리적으로 격리 배치하고 리버스 프록시 및 자바 커넥션을 결합하며 모던 엔터프라이즈의 표준 아키텍처 구조 체계를 완벽히 파악했습니다. [cite: 4434, 4455, 4457]
- [cite_start]**배스천 호스트 기반 보안 역량 강화:** 내부망 프라이빗 서브넷의 자원을 철저히 격리하고, 키 페어 이관 및 SSH 터널링 제어를 실무 수준으로 구현하며 클라우드 방화벽 체계를 체득했습니다. [cite: 4452, 4572, 4574]
- [cite_start]**고가용성 부하 분산 및 DNS 아키텍처 설계:** 로드 밸런서(ALB)와 대상 그룹 연동, Route 53 도메인 포워딩 연계를 통해 대규모 인바운드 트래픽에 대응하는 실무적 인프라 자동 가용 역량을 내재화했습니다. [cite: 4451, 4492, 4585]
