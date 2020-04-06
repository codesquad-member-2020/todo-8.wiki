### 2page, 기본
- build에 추가를 해야함. 어떤 라이브러리 쓸지 결정해야하고
- JWT token 생성하는 클래스가 있어야하고,
- 인터셉터 만들어야 하고
- 인터셉터에서 컨트롤러 전달하기 전에, decode하는 과정이 있어야하고,
- decode 과정을 거쳐서, 객체로 맵핑하여 전달해줘야할 듯

### 3page, TODO 서비스
- todo, doing, done 에 해당하는 컬럼은 반드시 있어야 할듯.
- todo 컬럼별로 테이블을 구성하는 방법이 있을 것이고
  - 하나의 테이블의, 컬럼의 상태를 저장해서 내용을 작성한 방법도 있을 것이고,
- Spring data jdbc One to Many annotaiton을 사용하는 방법도 있을것이고,
   - 직접 쿼리를 다 작성해보는 방법도 있음.
- card에 해당하는 객체의 변수는 title, author, createdTimed, modifiedTime
- _card 움직임도 기록을해야하는데 이 부분을 어떻게 해야할지_

### 4page, add Card
- POST, header token값이 있어야 겠죠?
- body content가 있을 것이고
- _글자수 제한이 500자니까, DB varchar2(500)_
- card 갯수를 세는 것은 프론트에서 해주면 좋을듯.

### 5page, delete Card
- delete 사용하는 것이 아니라, 되돌릴수 있게 필드 isDeleted라는 상태를 업데이트하는 컨셉

### 6page, modify Card
- GET 을 통해서 수정 버튼을 눌렀을 때, DB에서 자원을 가져다 줘야하고
- Save note 버튼을 클릭했을 떄는, PUT 요청을 통해서 해당 자원을 수정하는 방식으로 이뤄질듯함.

### 7page, Drag Drop Card
- prestatus, currentstatus같은 변수가 card 객체 있어야, 구별이 가능할듯 함.

### 8page, Acivitiy
- 몇시간 전까지의 로그를 제공할 것인지 결정해야할듯
- acivities 테이블이 있으면
  - 예시:  userid, action,  contents , time

###  9, 10은 선택기능.
- 일주일 간 개발을 진행을 해보고, 괜찮으면 다음주에 도전한다. 안되면 안함.

