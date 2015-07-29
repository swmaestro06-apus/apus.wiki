# 기본 사용법
### 파일을 추가하기

    git add <디렉터리 or 파일>

### 기존 파일 중 수정된 것만 추가하기

    git add --update

### 추가한 것 되돌리기

    git reset

### 수정한 내용 버리기

    git reset --hard

혹은

    git checkout -- <파일>

### 추가한 것 커밋하기

    git commit

### 커밋 메시지 바꾸기

    git commit --amend

### 커밋 내용 보기

    git show

### 커밋 로그 보기

    git log

### 잃어버린 커밋 찾기

    git reflog

### 임의의 커밋 반영하기

    git cherry-pick <commit id>

# 브랜치 다루기
### 브랜치 확인하기

    git branch

혹은

    git branch --column

### 브랜치 만들기

    git branch <브랜치 이름>

### 브랜치 바꾸기

    git checkout <브랜치 이름>

### 브랜치 만들고 바로 바꾸기

    git checkout -b <브랜치 이름>

### 브랜치 지우기

    git branch -D <브랜치 이름>

### 브랜치 서버에 올리기

    git push <서버이름> <로컬브랜치>:<서버브랜치>

# Alias
자주 쓰는 alias 있으면 공유합시다!

    git config alias.au  add --update
    git config alias.ci  commit
    git config alias.ln  log --online
    git config alias.br  branch --column
    git config alias.co  checkout