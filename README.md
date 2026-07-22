# TIL (*Today I Learned*)

**Git과 GitHub를 공부하며 배운 내용을 정리한 저장소입니다.**


## 학습 내용

1. Git 기초
2. Markdown
3. 실습

### 1. Git 명령어 
![Git logo](https://git-scm.com/images/logo@2x.png)

#### *Git에서 가장 자주 사용하는 기본 명령어를 정리했습니다.*

```
| No. | 명령어 | 설명 |
|:---:|---|---|
| 1 | `git --version` | Git 설치 여부와 버전 확인 |
| 2 | `git config --global user.name "사용자명"` | 전역 사용자 이름 설정 |
| 3 | `git config --global user.email "you@example.com"` | 전역 사용자 이메일 설정 |
| 4 | `git config --global --list` | 전체 전역 설정 확인 |
| 5 | `git config --list` | 현재 저장소에 적용되는 설정 확인 |
| 6 | `git init` | 현재 폴더를 Git 저장소로 초기화 |
| 7 | `git status` | 현재 저장소 상태 확인 |
| 8 | `git add 파일명` | 특정 파일을 staging area에 추가 |
| 9 | `git add .` | 모든 변경 내용을 staging area에 추가 |
| 10 | `git diff` | 아직 `add`하지 않은 변경 내용 확인 |
| 11 | `git diff --staged` | `add`했지만 아직 `commit`하지 않은 변경 내용 확인 |
| 12 | `git commit -m "commit message"` | 새로운 커밋 생성 |
| 13 | `git log` | 전체 커밋 이력 확인 |
| 14 | `git log --oneline` | 커밋 이력을 한 줄씩 간단히 확인 |
| 15 | `git branch -M main` | 현재 브랜치 이름을 `main`으로 변경 |
| 16 | `git remote add origin 저장소주소` | GitHub 원격 저장소 연결 |
| 17 | `git remote -v` | 연결된 원격 저장소 확인 |
| 18 | `git push -u origin main` | 처음으로 GitHub에 업로드 |


### 2. 학습 진행 상황

- [x] Git 설치
- [x] GitHub 저장소 생성
- [x] Git Clone
- [x] README 작성
- [ ] Branch 실습

### 3. Git 명령어 참고 사이트 링크
[Git 명령어 정리](https://gurumii.com/computing/tools/git-commands)