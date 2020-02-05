>MVC패턴은 코드를 기능(역할)에 따라 Model, View, Controller 3가지 요소로 분리 <br />
Model: 어플리케이션의 데이터 <br />
View: Model의 정보를 사용자에게 표시. 하나의 Model을 다양한 View에서 사용 <br />
Controller: 사용자의 요청을 받아 Model에 변경된 상태를 반영하고, 다시 View에 넘기는 역할

MVC 패턴은 UI 코드와 비즈니스 코드를 분리함으로써 종속성을 줄이고, 재사용성을 높이고, 보다 쉬운 변경이 가능.

1. Client 요청이 들어오면 DispatchServlet이 가장 먼저 요청을 받는다. <br/>
DispatchServlet = spring MVC Framework의 Front Controller, 웹요청과 응답의 Life Cycle을 주관.

2. HandlerMapping이 요청에 해당하는 Controller를 return 한다.<br/>
HandlerMapping = 웹요청시 해당 URL을 어떤 Controller가 처리할지 결정.

3. Controller는 비즈니스 로직을 수행(호출)하고 결과 데이터를 Client에 다시 보낸다.<br/>
Controller = 비즈니스 로직을 수행하고 결과 데이터를 ModelAndView에 반영.

## SpringMVC 개요

### Controller
DispatcherServlet에 의해 호출되어 사용자의 Request를 전달받고, 해당 요청의 비즈니스 처리를 담당하는 서비스 객체를 Spring으로터 주입(Dependency Injection) 받아서 그 서비스 객체에 처리를 위임하고, 처리 결과와 결과 화면에 대한 정보를 DispatcherServlet에게 반환!

Controller코드
```
@Controller
@RequestMapping("/member")
public class MemberController {
	@Autowired MemberService memberService;
	
	@RequestMapping("/list")
	public void list(Model model) {model.addAttribute("list", memberService.list()); }
	
	@RequestMapping("/form")
	public void form(Model model) {model.addAttribute("member", new Member()); }
```
@Controller, @RequestMapping, @Autowired
서비스 처리 결과를 Model에 담으면, 컨트롤러 클래스의 RequestMapping값(/member)과 핸들러 메서드의 RequestMapping값(/list)을 기준으로, DispatcherServlet이 ViewResolver를 통해 화면 URL 생성

설정은 어디에? DispatcherServlet이 참조하는 XML (여기서는 context-mvc.xml)에 설정
```
<beans xmls="~~~" xmlns:context="~~~">
	<context:component-scan base-package="sample" use-default-filters="false">
		<context:include-filter expression="~~~"
	</context>
```
@Controller만 여기에서 Bean으로 등록


### Service
역할!! = Controller에 의해 호출되어 실제 비즈니스 로직과 트랜잭션을 처리, DB CRUD 를 담당하는 DAO 객체를 Spring으로부터 주입 받아서, DAO에 DB CRUD 처리를 위임하고, 처리 결과를 Controller에게 반환.

@Service, @Transactional, @Autowired 비즈니스로직과 트랜잭션 처리
설정은 ApplicationContext.xml에 @Service, @Repository 등은 모두 Bean으로 등록


### DAO
Service에 의해 호출되어 쿼리를 담당하는 sqlMapClientTemplate 객체를 Spring으로부터 주입받아서, SqlMapClientTemplate 객체에 쿼리 수행을 위임하고, 처리 결과를 Service에게 반환.

### SqlMapClientTemplate
Spring에서 제공되는 클래스!!
DAO에 의해 호출되어 SqlMapConfig.xml의 정보를 이용해서 실제 쿼리문을 읽어와서 CRUD 수행 후 결과 반환.

DB에 CRUD를 해야하니 DataSource 정보로 쿼리 수행

설정 ApplicationContext.xml에..

SqlMapConfig.xml 파일: 비즈니스 도메인별 쿼리가 저장된 xml 파일 정보 제공

Member.xml 파일: 비즈니스 도메인별 실제 쿼리 저장


## SpringMVC 상세
* 뷰 선택, 로케일, 테마 결정, 핸들러 맵핑 설정, 파일 업로드 등의 클라이언트의 요청(request)을 처리할 수 있도록 고안된 MVC 프레임워크
* 기본 핸들러는 @Controller와 @RequestMapping 어노테이션을 통해 HTTP 메소드(Get, Put, Post, Delete 등)을 유연하게 처리
* Spring 3.0
  * @PathVariable 어노테이션과 다른 기능을 통해 @Controller에서 RESTful 웹 사이트와 애플리케이션을 생성 가능하게 해 줌
  * Controller 구현체는 응답 스트림(response stream)을 직접 처리할 수도 있지만, 일반적으로는 ModelAndView 인스턴스를 사용하는데, 이는 뷰 이름과 Map으로 구성
  * MVC의 M은 java.util.Map 인터페이스로 구성되며, 뷰 기술을 추상화함으로써 JSP, Velocity 등과 통합 가능하도록 함