git을 사용하는 이유 
: 형상유지 , 버전관리 , 다른 사람들과 협력 프로젝트 진행시 유용하게 사용 가능 

git 연동 방법

$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com

# Git 명령어 

- git branch  : 현재 어디 브랜치에 있는지
- git branch <브랜치이름> : 현재 브랜치를 기준으로 새로운 브랜치를 생성
- git checkout <브랜치 이름> : 해당 브랜치로 저장소 변경
- git status : 변경사항을 보여줘

- git log : 로그 보기
- git add . - > 변경내용  스테이징 추가 
- git commit -m "message" - > 스테이징 커밋 

# git 병합 방법

커맨드 :" $ git merge <commit> " 

* 다른 branch 에서 작업한 결과물을 master 또는 다른 branch로 변경하는법 *
- 병합할 branch 로 이동한다 ( git checkout <브랜치 이름> )
- 해당 branch 에서 $ git merge <업데이트한 branch 이름 >  을 친다.

