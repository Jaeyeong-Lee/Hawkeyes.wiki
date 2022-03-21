  ▶ 팀명 : Hawkeyes 
  * 올라온 코드 리뷰를 빠르게 한다.

### Ground Rule

  1. 올라온 리뷰는 늦어도 익일 오전까지 리뷰를 마친다.
  2. 안건에 대해 본인의 의견을 최소 1건 이상 이야기 한다.
  3. 코드리뷰를 받을 때는 코드에 대한 전반적인 설명(도메인 지식)을 적는다.
  4. 커밋/PR 시, 제목에 [Add], [Mod], [Hotfix] 등의 prefix를 사용한다. // JIRA Key
  5. 코멘트는 항상 존댓말/존칭을 사용한다.
  6. 코드리뷰 시 발생하는 문의는 3시간 이내 답변한다.
  7. 모닝 티타임은 10시로 한다.
  8. 퇴근 후에는 연락하지 않기, 정시 퇴근하기


### Project
* JDK Version : JDK 1.8
* IDE : IntelliJ
* UML : PUML(*), STAR UML (불편)
* jUnit: junit 5.8.1 
* mock : mockito-all-1.10.19 버전 사용

### 코딩 스타일
* Google Style : 기본 제공
* Formatter Check Style XML 
* 처음에 미완성인 채로 만들어 PR 거리를 제공


### 리뷰 정책
* PR Request가 Review 2건 완료 확인 후 직접 Merge 진행한다.
* ..


### branch Naming Rule
* master (deploy)
* feature_DB, 

1) *
master
 - develop_jy / develop_yh / develop_wk

2) 
master
 - hotfix : rebase 필요
 - develop
 - feature_개발단위 : PR 시 delete 


master
 - feature

### 커밋
 - 변경사항에 대해서 코멘트 추가
 - 200 LOC / 1 commit
  : [Add], [Mod], [Hotfix], [Refactoring], [Setup] ...
 - ammend commit..

PR
master
[Hotfix]_MOD변경 : 전화번호 변경하는데 에러가 있어서
 - 전화번호 찾는 부분 수정 (asb) 
 - 자료구조 반영 부분 개발 (dfe3) X 👎 : 오타 정도..?
 - 테스트 코드 개발 (fff)
----------------- (코드리뷰) -----------------
 - 자료구조 반영 부분 수정 dfe3 지적받았음 (9e2)
   revert : 커밋을 없애버림
   .. cherrypick(**)
----------------- (코드리뷰) ----------------


push : 몰아서
commit history : local repository 


### 요구 사항 분배 / 설계 
## 가독성, 유지보수성 ##

* input 
* parse

 * add
 * mod / search / delete
  * option

* output

+ sort // 저장 시점, print 시점


* 자료구조 : treemap<K(사번), V(Employ)> 여러 개 
TDD 메소드 별 여러 개, 기능 별, mock 사용 경우 <가점>



  




### 구현 시 협업 등

