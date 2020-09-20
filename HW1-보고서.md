1. doRegister.java
- request에서 form에 입력되었던 인자들을 다 가져와서 Customer객체를 생성하고
 CustomerService객체의 addCustomer()함수로 데이터를 저장해준 뒤에 포워딩

2. registerForm.jsp
- 테이블을 만들고 radiobutton만 type="radio" 하는 것 말고는 loginForm과 유사함

3. registerSuccess.jsp
- 리스트 태그에 expression 언어를 활용해서 화면에 출력
