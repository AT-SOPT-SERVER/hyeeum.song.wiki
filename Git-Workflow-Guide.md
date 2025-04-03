# 🚀 Git Workflow Guide

## 1️⃣ 이슈 생성
```
[Type] 작업 내용
```
✅ 예시: `[Init] add readme file`


## 2️⃣ 브랜치 생성
```
BranchType/#IssueNumber-작업 내용
```
✅ 예시: `init/#1-project-init`


## 3️⃣ 작업하기 - 커밋 메시지
```
[Type/#IssueNumber] 작업 내용
```
✅ 예시: `[Init/#1] project init`


## 4️⃣ PR 올리기
```
[Type]/#IssueNumber: 작업 내용
```
✅ 예시: `[Add/#1] add readme.md`


## 5️⃣ Merge 하기
```
merge #IssueNumber -> branch name
```


## ✅ BranchType
- `main`
- `develop`
- `feature`
- `release`
- `hotfix`


## ✅ Type 정의
- **[init]** : 기초 세팅
- **[feature]** : 기능 구현
- **[add]** : 새 파일 생성
- **[mod]** : 큰 단위의 코드 수정 (로직 수정 등)
- **[chore]** : 작은 단위의 코드 수정 (변수/함수명 수정 등)
- **[delete]** : 코드 삭제
- **[fix]** : 버그 수정
- **[merge]** : 브랜치 병합
- **[refactor]** : 코드 리팩토링
- **[docs]** : GitHub README/wiki 문서 작성
