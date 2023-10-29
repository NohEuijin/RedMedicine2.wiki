[구현 내용](https://github.com/donghyun3193/SpringRedMedicine/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8#%EA%B5%AC%ED%98%84-%EB%82%B4%EC%9A%A9)
[- 아이디와 비밀번호를 입력받아서 회원 번호를 비교 후 로그인](https://github.com/donghyun3193/SpringRedMedicine/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8#--%EC%95%84%EC%9D%B4%EB%94%94%EC%99%80-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%EB%A5%BC-%EC%9E%85%EB%A0%A5%EB%B0%9B%EC%95%84%EC%84%9C-%ED%9A%8C%EC%9B%90-%EB%B2%88%ED%98%B8%EB%A5%BC-%EB%B9%84%EA%B5%90-%ED%9B%84-%EB%A1%9C%EA%B7%B8%EC%9D%B8)
회원가입을 통하여 DB에 저장된 정보와 내가 입력한 정보를 비교 후 일치할 경우 로그인 완료
구현 화면
관련 코드 -> [해당 코드로 이동(java)](https://github.com/donghyun3193/SpringRedMedicine/blob/main/src/main/java/com/example/redmedicine/controller/UserController.java)
[아쉬웠던 점](https://github.com/donghyun3193/SpringRedMedicine/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8#%EC%95%84%EC%89%AC%EC%9B%A0%EB%8D%98-%EC%A0%90)
로그인 기능에서는 어려운 점이 없었다.

회원가입을 통하여 저장한 데이터를 로그인 페이지에서 입력받은 userId와 userPassword를 가져와서 userNumber를 select로 조회하고 userNumber가 일치한 경우만 로그인이 가능하도록 하였다.

단지, 발표를 진행한 후 다른 팀의 프로젝트 결과를 보면서 userId만이라도 유효성 검사 기능을 추가하여 회원이 입력한 아이디 값이 존재하는지를 확인할 수 있었으면 하는 아쉬움이 남았다.