내가 뭘했냐, 내가 오늘 한 작업물 관리하는게 깃
분산 버전 관리 시스템
버전 관리 -> 변화를 기록하고 추적하는 것
메이저 버전이 업데이트 -> 대격변
django 5.2
마이너 버전 업데이트 -> 보완, 추가
SWEA 환경이 3.7까지 지원해서 알고리즘 수업에서는 이버전 씀
프로젝트마다 내가 쓰는 버전이 다를 수 있다.
버그가 어디에서 발생한건지 추적할 수 있기 때문

파일명으로 최종본 버전 관리하면 버전간 차이를 알 수 없음
변경사항만 모아서 최종 형식으로

분산은 뭔데?

원드라이브 - 중앙 집중식
버전은 중앙서버에 저장되고 중앙서버에서 파일을 가져와 다시 중앙에 업로드

분산식 - 버전을 여러개의 복제된 저장소에 저장 및 관리
중복된거 merge -> git이 해줌

git의 역할
코드의 버전(히스토리)를 관리

git hub, lab, bucket은 포함되지 않음 -> 

Git의 3가지 영역
- Working Direc
- Staging Area 다음 버전에 포함시킬 파일들만 준비시키는 중간단계
- Repository 수정사항만 commit
버전준비 - 버전찍어

Git의 동작

Staging Area의 파일은 실제로 숨김파일 어딘가에 저장되어 있음 -> 가상의 공간이 아님

global -> 전역설정
-> 자리 바꿀 때 마다 지워주고 가야함
git config --global user.email "serim38@gmail.com"
 git config --global user.name "Serim"
code ~/.gitconfig



i, a, -> 수정모드
커밋 -> 버전을 남긴다(무엇을 수정햇는지 설명)
insert
esc
:wq -> 그냥 저장하고 나갈거야
wd - sa-repo

git init
git add
git commit
git log
-> 모든거 status로 확인

 git commit -m "git.md 파일 추가 - git 기초 필기"
따옴표 안에는 string 문장으로 묶어주고 명령어가 아님

git log --oneline
gitlog --oneline --graph

하위 디렉토리에서 파일을 관리하지 않도록 주의

서브모듈 -> 하나의 큰 프로젝트 안에 여러개의 작은 프로젝트 관리할 때
하위디렉토리 사용해서 git 관리
전체를 총괄하는건 부모 디렉토리
