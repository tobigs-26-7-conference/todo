# Git 협업 가이드

Git이 처음인 팀원을 위한 실전 가이드입니다. 규칙만 빠르게 보려면 [`CONTRIBUTING.md`](../CONTRIBUTING.md)를 보세요.

---

## 0. 처음 한 번만

**① 초대 수락**
메일로 온 초대를 수락하거나 https://github.com/tobigs-26-7-conference 에 들어가 **Join**을 누릅니다.

**② Git 설치 확인**

```bash
git --version
```

버전이 안 나오면 https://git-scm.com 에서 설치합니다.

**③ 이름·이메일 설정** (GitHub 계정 이메일과 같게)

```bash
git config --global user.name "홍길동"
git config --global user.email "you@example.com"
git config --global pull.rebase false
git config --global init.defaultBranch main
```

**④ GitHub 로그인 연결**
공개 저장소라 clone은 로그인 없이 되지만, **push 하려면 인증이 필요합니다.** GitHub 비밀번호로는 안 됩니다. 가장 쉬운 방법은 [GitHub CLI](https://cli.github.com)를 설치하고 아래 명령을 실행하는 것입니다.

```bash
gh auth login
# GitHub.com → HTTPS → Authenticate Git with your GitHub credentials? Yes → Login with a web browser
```

**⑤ 저장소 받기**: [README의 시작하기](../README.md#시작하기)를 따라 합니다.

---

## 1. 매번 하는 작업 흐름

### Step 1. 이슈 만들기
GitHub → **Issues** → **New issue** → 템플릿(작업·실험·버그) 선택 → 작성. 이슈 번호를 확인합니다. (예: `#12`)

### Step 2. 최신 main 받고 브랜치 만들기

```bash
git switch main
git pull
git switch -c feat/12-review-category
```

### Step 3. 작업하고 커밋하기 (작게, 자주)

```bash
git status                                   # 무엇이 바뀌었는지 확인
git add review/category.py                   # 올릴 파일 선택
git commit -m "feat: 리뷰 기능 범주 추출 프롬프트 추가 (#12)"
```

> `git add .`을 쓸 때는 **반드시 `git status`로** `data/`, `share/`, `.env`가 들어가지 않았는지 확인하세요.

### Step 4. 브랜치 push (중간 저장·공유)

```bash
git push -u origin feat/12-review-category   # 처음 한 번
git push                                     # 그 다음부터
```

> 작업 중에도 자주 push 해 두면 내 컴퓨터에 문제가 생겨도 안전하고, 팀원이 진행 상황을 볼 수 있습니다.

### Step 5. 최신 main을 내 브랜치에 먼저 합치기

작업이 끝났으면, 그사이 다른 팀원이 main에 올린 내용을 먼저 받아옵니다. **충돌은 여기서 해결합니다.**

```bash
git switch feat/12-review-category
git pull origin main
```

충돌이 없으면 다음 단계로 넘어갑니다. 충돌이 나면 [3. 충돌 해결](#3-충돌-해결)을 보고 해결한 뒤 넘어갑니다.

### Step 6. main에 합치고 push

```bash
git switch main
git pull
git merge feat/12-review-category
git push
```

> push가 `rejected`로 거부되면 그사이 누가 먼저 올린 것입니다. `git pull` 후 다시 `git push` 하세요.

### Step 7. 다 쓴 브랜치 정리

```bash
git branch -d feat/12-review-category              # 내 컴퓨터에서 삭제
git push origin --delete feat/12-review-category   # GitHub에서 삭제
```

---

## 2. 리뷰를 받고 싶을 때 (선택)

Step 6 대신 PR을 엽니다.

1. Step 4까지 한 뒤 GitHub 저장소에 뜨는 **Compare & pull request** 버튼을 누릅니다.
2. 템플릿을 채우고 오른쪽 **Reviewers**에 봐 줄 사람을 지정한 뒤 **Create pull request**를 누릅니다.
3. 코멘트를 반영할 때는 같은 브랜치에서 커밋·push 하면 PR에 자동으로 반영됩니다.
4. 끝나면 본인이 **Merge pull request** → **Delete branch**를 누릅니다.

---

## 3. 충돌 해결

충돌난 파일을 열면 이렇게 보입니다.

```
<<<<<<< HEAD
내가 고친 코드
=======
main에 있던 코드
>>>>>>> main
```

1. 둘 중 하나를 남기거나 둘을 합치고, `<<<<<<<`, `=======`, `>>>>>>>` 줄을 지웁니다.
   VS Code에서는 위에 뜨는 **Accept Current / Accept Incoming / Accept Both** 버튼을 누르면 됩니다.
2. 저장한 뒤 마무리합니다.

```bash
git add 충돌난_파일
git commit
git push
```

**노트북(.ipynb) 충돌**은 손으로 풀기 어렵습니다. 한쪽 버전을 통째로 고릅니다.

```bash
git checkout --ours   review/파일.ipynb   # 내 버전으로
git checkout --theirs review/파일.ipynb   # main 버전으로
git add review/파일.ipynb
git commit
```

모르겠으면 혼자 해결하지 말고 PM에게 물어보세요.

---

## 4. 자주 하는 실수와 해결

| 상황 | 해결 |
|---|---|
| main에서 작업을 시작해 버림 (커밋 전) | `git switch -c feat/12-xxx` → 고친 내용이 새 브랜치로 그대로 따라옵니다 |
| main에 커밋까지 해 버림 (push 전) | `git branch feat/12-xxx` → `git reset --hard origin/main` → `git switch feat/12-xxx` |
| 커밋 메시지 오타 (push 전) | `git commit --amend -m "새 메시지"` |
| 파일 하나를 빠뜨림 (push 전) | `git add 파일` → `git commit --amend --no-edit` |
| 고친 파일을 원래대로 되돌리기 | `git restore 파일` |
| `git add` 취소 | `git restore --staged 파일` |
| 작업 중 잠깐 다른 브랜치로 가야 함 | `git stash` → 이동 → 돌아와서 `git stash pop` |
| `.env`·데이터를 커밋함 (push 전) | `git rm --cached 파일` → `git commit --amend --no-edit` |
| `.env`를 push 해 버림 | 공개 저장소라 바로 노출됩니다. **즉시 PM에게 알리고 키 폐기·재발급** |
| push가 `rejected`로 거부됨 | 원격에 새 커밋이 있다는 뜻 → `git pull` 후 다시 `git push` |

> 이미 push한 커밋에는 `--amend`, `reset`을 쓰지 마세요. 다른 팀원의 기록과 어긋납니다.

---

## 5. 용어 정리

| 용어 | 뜻 |
|---|---|
| 저장소 (repository) | 프로젝트 폴더 + 모든 변경 기록 |
| clone | 저장소를 내 컴퓨터로 복사 |
| branch | main을 건드리지 않고 따로 작업하는 갈래 |
| commit | 변경 내용을 하나의 기록으로 저장 |
| push / pull | 내 커밋을 GitHub에 올리기 / GitHub의 새 커밋을 받기 |
| Pull Request (PR) | 내 브랜치를 main에 합쳐 달라는 요청 + 리뷰하는 공간 |
| merge | 브랜치를 합치기 |
| conflict | 같은 줄을 서로 다르게 고쳐서 Git이 자동으로 못 합친 상태 |

---

## 6. 명령어가 부담스럽다면

같은 흐름을 버튼으로 할 수 있습니다.

- **VS Code**: 왼쪽 Source Control 탭에서 브랜치 전환, 커밋, push, 충돌 해결
- **GitHub Desktop**: https://desktop.github.com
