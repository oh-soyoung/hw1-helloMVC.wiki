## controller
1. DoLogin.java
//id와 password를 받는다
String id = request.getParameter("id");
String password = request.getParameter("password");
//객체를 생성하는 것이 아니라 getInstance로 주소 값을 받아 사용한다
CustomerService service = (CustomerService) CustomerService.getInstance();
if(customer == null) { 
    page ="/view/loginFail.jsp"; //로그인 실패시  
    request.setAttribute("id", id);
}
    else {
    page ="/view/loginSuccess.jsp"; //로그인 성공시
    request.setAttribute("customer", customer);
}
//페이지를 포워딩하는 과정
RequestDispatcher dispatcher = request.getRequestDispatcher(page);
dispatcher.forward(request, response);
2. Home.java
String action = request.getParameter("action"); //login을 누르면 action값에 login이 들어간다
if (action.equals("login"))
    page = "/view/loginForm.jsp";
else if (action.equals("register"))
    page = "/view/registerForm.jsp";
else
    page = "/view/error.jsp";
//페이지를 포워딩하는 과정
RequestDispatcher dispatcher = request.getRequestDispatcher(page);
dispatcher.forward(request, response);