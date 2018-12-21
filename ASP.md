# ASP 기본 상식

## 1. 서버와 클라이 언트

요청 : 클라이언트, 제공 : 서버

## 2. 웹서버

웹 상에 있는 서버이기 때문에 인터넷만 연결되어 있다면 누구나 접근 가능하다.

## 3. IIS
Internet Infomation Services 의 약자로 ASP페이지가 실행 될 수 있는 환경을 제공하는 웹 서버 프로그램이름

##  4. ASP란?
  ASP (Active Server Page)의 약자로 동적으로 서버에서 작동하는 페이지이다.
  
  ASP의처리 과정은?
    ㄴ 클라이언트의 요청을 받아 서버의 asp.dll 에서 로직을 수행 후 결과를 클라이언트에게 뿌려준다. 
    
              asp 문서 확인       요청  
          
          ASP.DLL  <----> SERVER <----> Client
                    처리           결과
                     
##  5. ASP는 어디서 쓰는지?
  ASP 페이지에서는 방문한 사람들(Client)에게 글을 입력 받아서 그것을 저장소(DB)를 통해 정보를 저장 및 조회 하여 보여주게 된다.

### EX) ASP 사진찍기 예제
 now라는 함수를 사용해 현재의 시간과 날짜를 찍어줌
    
      <HTML> 
       <HEAD>ASP 연습</HEAD>
         <BODY>
           <%=now%>
         </BODY>
      </HTML>

***
