### 1. 브랜치 전략 개요 (Branch Strategy)
우리 **모아톤(Moathon)** 팀은 기민한 개발을 위해 **Git Flow**를 간소화한 **Feature Branch Workflow**를 따릅니다.

```mermaid
gitGraph
    commit id: "Init"
    branch dev
    checkout dev
    commit id: "Project Setup"
    
    branch feat/login
    checkout feat/login
    commit id: "Login UI"
    commit id: "Login Logic"
    
    branch feat/recomm
    checkout feat/recomm
    commit id: "AI Model"
    
    checkout dev
    merge feat/login id: "Merge PR #1"
    
    checkout dev
    merge feat/recomm id: "Merge PR #2"
    
    checkout main
    merge dev tag: "v1.0"
```
<br/>

### 2. 브랜치 종류 및 역할

브랜치 이름 | 역할 및 설명 | 관리 규칙
-- | -- | --
`main` | 배포용 브랜치실제 사용자에게 서비스되는 가장 안정적인 상태의 코드입니다. | • 직접 Push 금지<br/>• dev에서만 Merge 가능
`dev` | 개발계 메인 브랜치팀원들의 모든 코드가 합쳐지는 곳입니다. <br> 다음 배포를 위한 기준점이 됩니다. | • 직접 Push 금지<br/>• PR을 통해서만 코드 반영
`feat/...` | 기능 개발 브랜치새로운 기능을 개발하거나 대규모 리팩토링을 할 때 사용합니다. | • dev에서 분기(Branch off)<br/>• 작업 완료 후 dev로 PR
`fix/...` | 버그 수정 브랜치개발 중 발생한 버그를 수정할 때 사용합니다. | • dev에서 분기<br/>• 작업 완료 후 dev로 PR
`docs/...` | 문서 작업 브랜치README, Wiki 등 문서 작업만 수행할 때 사용합니다. | • 코드 변경 없음<br/>• dev에서 분기(Branch off)<br/>• 작업 완료 후 dev로 PR
`refactor/...` | 기능 변화 없이 코드를 개선할 때 사용합니다. | • dev에서 분기(Branch off)<br/>• 작업 완료 후 dev로 PR
`chore/...` | 빌드 설정, 패키지 관리 등 기능과 관련 없는 간단한 작업을 수행할 때 사용합니다. | • dev에서 분기(Branch off)<br/>• 작업 완료 후 dev로 PR
<br/>

### 3. 브랜치 네이밍 규칙 (Naming Convention)
브랜치 이름만 봐도 어떤 작업을 하는지 알 수 있어야 합니다.

**형식:** `타입/기능-요약`

**규칙:** 소문자와 하이픈(-)만 사용

**예시:**
- `feat/user-login` (로그인 기능 개발)
- `feat/deposit-product-api` (예금 상품 API 연동)
- `fix/navbar-responsive` (네비게이션 반응형 버그 수정)
- `docs/readme-update` (README 업데이트)
- `refactor/auth-middleware` (인증 미들웨어 코드 개선)
- `Feature/Login` (X) -> 대문자 금지