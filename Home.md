## controller
###  1. DoLogin.java
로그인 시 사용자가 입력한 id, password를 받는다<br>
`String id = request.getParameter("id");`<br>
`String password = request.getParameter("password");`<br><br>
CustomerService에서 작성한 login메소드를 이용하여 customer에 값을 저장한다<br>
`Customer customer = service.login(id, password);`
### 2. DoRegister.java
회원가입 시 사용자가 입력한 id, password, name, gender, email을 받는다<br>
`String id = request.getParameter("id");`<br>
`String password = request.getParameter("password");`<br>
`String name = request.getParameter("name");`<br>
`String gender = request.getParameter("gender");`<br>
`String email = request.getParameter("email");`<br><br>
CustomerService에서 작성한 register메소드를 이용하여 customer에 값을 저장한다<br>
`Customer customer = service.register(id, password, name, gender, email);`
### 3. Home.java
login을 누르면 action값에 login이 들어간다<br>
`String action = request.getParameter("action");`<br><br>
**DoLogin.java, DoRegister.java**에서<br> `CustomerService service = (CustomerService) CustomerService.getInstance();`<br>
의 코드로 객체를 생성하는 것이 아니라 getInstance로 주소 값을 받아 사용한다<br>
**DoLogin.java, DoRegister.java, Home.java**에서<br>
`RequestDispatcher dispatcher = request.getRequestDispatcher(page);`<br>
`dispatcher.forward(request, response);` &nbsp;의 코드로 페이지를 포워딩한다

***

## model
### Customer.java
Getter와 Setter를 수행<br>
`public class Customer {`

	private String id;
	private String password;
	private String name;
	private String gender;
	private String email;

`}`

***

## service
### CustomerService.java
singleton지향<br>
`	public static CustomerService getInstance() {return instance;}`<br><br>
특정 id의 사용자 정보를 보는 메소드인 findCustomer를 이용하여 해당 id의 password를 비교한다.<br>
id와 password값이 같으면 login success, 다르면 login failed<br>
` 	public Customer login(String id, String password) {`<br>
		`Customer customer = findCustomer(id);`

		if(customer != null) {
			if( password.equals(customer.getPassword())  ) {
				System.out.println("login success");
				return customer;
			}
					
			else {
				System.out.println("login failed");
				return null;
			}
		}
		return null;
         }
addCustomer메소드를 이용하여 사용자의 정보를 저장한다<br>
`	public Customer register(String id, String password, String name, String gender, String email) {`<br>
		`addCustomer(new Customer(id, password, name, gender, email));`<br>
		`Customer customer = findCustomer(id);`<br>
	
		if(customer != null) {
				System.out.println("register success");
				return customer;
			}
					
			else {
				System.out.println("register failed");
				return null;
			}
	`}`

***

## view
### error.jsp
페이지 에러 시 이동하는 페이지
### loginFail
로그인 실패 시 이동하는 페이지로 실패한 id를 화면에 띄운다<br>
`Login Failed: ${id} is not present` 
### loginForm
"/hw1-helloMVC/doLogin"로 id, password를 전달한다<br>
`<form action="/hw1-helloMVC/doLogin" method="post">` 
### loginSuccess
로그인 성공 시 이동하는 페이지로 성공한 사용자의 name을 화면에 띄운다<br>
`${customer.name} logged in successfully.` 
### registerForm
"/hw1-helloMVC/doLogin"로 id, password, name, gender, email을 전달한다<br>
`<form action="/hw1-helloMVC/doRegister" method="post">`
### registerSuccess
회원정보 입력 후 입력받은 id, password, name, gender, email의 값을 화면에 띄운다<br>
		`<li>id: ${customer.id}</li>`<br>
		`<li>password: ${customer.password}</li>`<br>
		`<li>gender: ${customer.name}</li>`<br>
		`<li>Name: ${customer.gender}</li>`<br>
		`<li>Email: ${customer.email}</li>`<br>