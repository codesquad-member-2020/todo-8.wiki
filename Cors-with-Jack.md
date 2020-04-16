### Cors?
- Cross-Origin Resource Sharing
- 동일한 출러가 아니여도, 자원을 요청해서 쓸 수 있도록 허용하는 구조를 뜻함.
- SOP(Single-Origin Policy) 를 우회하기 위한 기술!
- 기본적으로 프로젝트에는 SOP가 적용되어 있음.
- Orgin?
  - URI schema (http, https) + hostname (localhost...) + port (8080, 3000,5500)
  - 이 세가지를 조합해서 나온 것이 하나의 Origin이라고 불린다.
- 그래서 REST API를 제공하는 localhost:8080에서는 localhost:5500의 자원 REST하게 을 **호출 할 수 없다!**
  - 이렇게 요청하는 것은 기본적인 SOP 위반이기 때문!
 


### 1. Access-Control-Allow-Origin Credential Issue

#### 문제
![](https://raw.githubusercontent.com/kses1010/img/master/cors.png)

#### 해결
```java
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        long MAX_AGE_SECS = 3600;
        registry.addMapping("/**")
                .allowedOrigins("*")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(MAX_AGE_SECS);
    }
```
- configuration 에 추가적으로 정의해준다.

### 2. Access-Control-Allow-Origin header

#### 문제
![](https://raw.githubusercontent.com/kses1010/img/master/cors1.png)

#### 해결
```java

@Component
public class SimpleCorsFilter implements Filter {

    private final Logger log = LoggerFactory.getLogger(SimpleCorsFilter.class);

    public SimpleCorsFilter() {
        log.info("SimpleCORSFilter init");
    }

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) req;
        HttpServletResponse response = (HttpServletResponse) res;
        response.setHeader("Access-Control-Allow-Origin", request.getHeader("Origin"));
        response.setHeader("Access-Control-Allow-Credentials", "true");
        response.setHeader("Access-Control-Allow-Methods", "POST, GET, OPTIONS, DELETE, PUT, PATCH");
        response.setHeader("Access-Control-Max-Age", "3600");
        response.setHeader("Access-Control-Allow-Headers", "Content-Type, Accept, X-Requested-With, remember-me");
        chain.doFilter(req, res);
    }

    @Override
    public void init(FilterConfig filterConfig) {
    }

    @Override
    public void destroy() {
    }

}
```
- 응답 서블렛에 요청된 헤더를 추가해준다.

### 3. CORS preflight Issue

#### 문제
```html
Access to fetch at '주소' from origin 'http://127.0.0.1:5500' has been blocked by CORS policy:
Response to preflight request doesn't pass access control check: It does not have HTTP ok status.
```
- CORS시에는 클라이언트(browser)에서 API를 받는 서버가 요청을 받을 수 있을 지 없을지를, `OPTION` 을 통해 먼저 호출함으로써 알아본다.
- 그런데, 위 요청을 보낼 때, JWT가 헤더에 없어서 발생하는 문제..?

#### 해결
```java
public class LoginInterceptor extends HandlerInterceptorAdapter {

    private Logger logger = LoggerFactory.getLogger(LoginInterceptor.class);

    @Autowired
    private TodoService todoService;

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        logger.info("preHandle Interceptor");
        logger.info("method : {}", request.getMethod());
        logger.info("method type : {}", request.getMethod().getClass());

        if (request.getMethod().equals("OPTIONS")) {
            logger.info("options 메서드는 통과");
            return true;
        }
```
- 해당 요청 메서드는 그냥 통과하도록 설정해주면 됨.




> 참고
- https://gist.github.com/kses1010/0a544fb0c8b4ca0b659e7d355698b060
- https://www.popit.kr/cors-preflight-%EC%9D%B8%EC%A6%9D-%EC%B2%98%EB%A6%AC-%EA%B4%80%EB%A0%A8-%EC%82%BD%EC%A7%88/