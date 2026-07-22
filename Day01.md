git
git status
git add
안녕하세요
반갑습니다
!
git --version #Git이 설치되어 있는지, 버전이 무엇인지 확인한다.
git config --global user.name
git config --global user.email #커밋 작성자 이름과 이메일을 설정한다.
git config --global --list #전체 설정 확인
git config --list #현재 저장소에 적용되는 설정 확인
git init #현재 폴더 안에 .git 폴더를 만들고 Git 관리를 시작
git status #현재 상태 확인
git add 파일명 #특정 파일 변경 내용을 staging area에 올리기
git add . #현재 폴더의 모든 변경 내용을 staging area에 올리기
git diff #아직 add 하지 않은 변경확인
git diff --staged #아직 commit하지 않은 변경 확인
git commit -m "commit message" #commit 만들기
git log #commit #이력확인
git log --oneline #간단한 이력확인
git branch -M main #기존 master 브랜치를 main으로 변경
git remote add origin https://github.com/roleflobot/TIL.git #github 저장소 연결
git remote -v #원격저장소 확인
git push -u origin main #github에 처음 올리기
