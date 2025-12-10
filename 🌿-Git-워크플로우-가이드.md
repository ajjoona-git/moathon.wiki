## 🚀 단계별 작업 가이드 (Step-by-Step)

작업을 시작할 때마다 아래 단계를 순서대로 따라주세요.

<br>

### 1. 작업 시작 전: 최신 코드 동기화 (Sync)

내가 작업하기 전에, 팀원이 올려둔 최신 코드를 내 로컬로 가져와야 충돌(Conflict)을 방지할 수 있습니다.

1. dev 브랜치로 이동
2. 원격 저장소(github)의 최신 내용을 가져오기

```bash
git checkout dev
git pull origin dev
```
<br>

### 2-A. 작업 중인 브랜치 최신화하기 (Merge Branch)

내가 작업 중인 브랜치가 있는 경우, 업데이트한 dev의 내용을 합쳐야 합니다.

```bash
git checkout feat/작업중인브랜치이름
git merge dev
```

### 2-B. 작업 브랜치 생성 (Create Branch)

기능 개발을 위한 전용 브랜치를 생성하고, 생성한 브랜치로 이동합니다. 브랜치명은 명확해야 합니다.

**네이밍 규칙:** `타입/기능요약`
* `feat/login` (새로운 기능)
* `fix/header-css` (버그 수정)
* `docs/readme` (문서 작업)

```bash
git checkout -b feat/로그인기능
```
<br>

### 3. 작업 및 커밋 (Coding & Commit)

열심히 코드를 작성합니다. 커밋은 **의미 있는 단위**로 자주 하는 것이 좋습니다.

**커밋 메시지 규칙:** `[태그] 작업 내용`
* `[FE] 로그인 페이지 UI 구현`
* `[BE] 유저 모델 생성`
* `[AI] 데이터 전처리 로직 수정`

```bash
git add .
git commit -m "[FE] 로그인 페이지 입력 폼 구현"
```
<br>

### 4. [선택사항] 작업 중 dev가 업데이트 되었다면?

내가 작업하는 동안 팀원이 `dev`에 코드를 합쳤을 수 있습니다. 내 브랜치에 최신 `dev` 내용을 반영해줍니다.

```bash
# 내 작업 브랜치(feat/...)에 있는 상태에서
git pull origin dev
# 충돌이 있다면 해결 후 commit
```
<br>

### 5. 작업 완료 및 푸시 (Push)

작업이 끝났으면 내 브랜치를 깃허브에 올립니다.

```bash
git push origin feat/로그인기능
```
<br>

### 6. Pull Request (PR) 생성

깃허브 웹사이트로 이동합니다.

1.  `Compare & pull request` 버튼 클릭.
2.  **Base:** `dev`  ←  **Compare:** `feat/로그인기능` (방향 확인 필수\!)
3.  PR 템플릿 작성 (관련 Issue 번호 연결: `Closes #1`).
4.  팀원을 **Reviewer**로 지정.
<br>

### 7. 코드 리뷰 및 머지 (Merge)

1.  팀원이 코드를 리뷰하고 `Approve`를 합니다.
2.  수정이 필요하면 코드를 수정하고 다시 `Push`합니다 (PR이 자동 갱신됨).
3.  리뷰 통과 시 `Merge pull request` 버튼을 눌러 `dev`에 합칩니다.
<br>

### 8. 로컬 정리 (Cleanup)

머지가 완료된 브랜치는 더 이상 필요 없으므로 삭제합니다.
1. 다시 dev로 이동
2. 최신 상태로 갱신 (합쳐진 내 코드 받아오기)
3. 다 쓴 브랜치 삭제

```bash
git checkout dev
git pull origin dev
git branch -d feat/로그인기능
```
-----

### Tip

1.  **브랜치 이름**은 영어 소문자로 작성하는 것을 추천합니다. (예: `feat/signup-api`)
2.  `dev` 브랜치에서는 **절대 직접 작업(`commit`)하지 않습니다.**
3.  **하루에 최소 1번**은 PR을 날리고 퇴근하는 것을 목표로 하세요. 코드가 너무 많이 쌓이면 리뷰하기 힘듭니다.

-----

## 🌿 Git 브랜치 전략 및 작업 워크플로우

**핵심 원칙:**
1.  모든 개발은 `dev` 브랜치에서 시작해서 `dev` 브랜치로 돌아옵니다.
2.  `main` 브랜치는 건드리지 않습니다 (배포 시에만 사용).
3.  하나의 이슈(Issue)는 하나의 브랜치(`feat/...`)와 1:1로 대응됩니다.
<br>

**브랜치 흐름도 (Flowchart):**

```mermaid
gitGraph
    commit id: "Init"
    branch dev
    checkout dev
    commit id: "Base Code"
    
    branch feat/login
    checkout feat/login
    commit id: "Working..."
    commit id: "Working..."
    
    checkout dev
    merge feat/login id: "Merge PR"
    
    branch feat/mypage
    checkout feat/mypage
    commit id: "Start Mypage"
```
