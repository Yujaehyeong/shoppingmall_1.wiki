

# Shopping Mall 3rd Week -회원

------





### 1.회원관련 기능



#### 아이디 중복체크 API

- **Request**

  - GET
  - PARAMETER
  - id = 중복을 확인할 사용자ID

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

  - 400: 실패 -  아이디중복

    - "result" : "fail"

    - "message" : "중복된 아이디가 있습니다!!"

    - "data" : null

      

  - 400: 실패 -  유효성검사

    - "result" : "fail"
    - "message" : "아이디를 다시입력 해주세요!! 아이디는 4-12자 영어로만 이루어져야 합니다."
    - "data" : null

- **동작코드**

  - UserAPIController.java

  ```java
  /** TODO Message
  	 * 
  	 * 아이디 중복을 확인하는 메소드이며 String 형태의 id를 파라미터로받는다.
  	 * 유효성검사를 실시한다.
  	 */
  	@ApiOperation(value = "아이디 존재 여부")
  	@RequestMapping(value = "/checkid/{id}", method = RequestMethod.GET)
  	public ResponseEntity<JSONResult> checkId(@PathVariable(value = "id") String id) {
  		
  		Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
  		
  		Set<ConstraintViolation<UserVo>> validatorResults = validator.validateProperty(new UserVo(id), "id");
  		
  		HttpStatus status = HttpStatus.OK;
  		String message = null;
  		JSONResult jsonResult = JSONResult.success(true);
  		
  		if(validatorResults.isEmpty() == false) {
  			for(ConstraintViolation<UserVo> validatorResult : validatorResults ) {
  				message = validatorResult.getMessage();
  				status = HttpStatus.BAD_REQUEST;
  				jsonResult = JSONResult.fail(message);
  				return makeResponseEntity(status, jsonResult);
  			}
  		}
  		boolean overlapCheckResult = userService.checkOverapId(id);
  		if(overlapCheckResult) {
  			message = "중복된 아이디가 있습니다!!";
  			status = HttpStatus.BAD_REQUEST;
  			jsonResult = JSONResult.fail(message);
  		}
  		return makeResponseEntity(status, jsonResult);
  	}
  ```

  

  - UserIdValidator.java

  ```java
  public class UserIdValidator implements ConstraintValidator<ValidUserId, String> {
  
  	// 4 - 12 글자이며 영어 대소문자로 이루어져야함  
  	private Pattern pattern = Pattern.compile("^[a-zA-Z]{4,12}$");
  	
  	public void initialize(ValidUserId constraintAnnotation) {
  	}
  
  	public boolean isValid(String value, ConstraintValidatorContext context) {
  		if (value == null || value.length() == 0 || "".contentEquals(value)) {
  			return false;
  		}
  		return pattern.matcher(value).matches();
  	}
  
  }
  ```

  

  

  - ValidUserId.java

  ```java
  @Retention(RetentionPolicy.RUNTIME)
  @Target(FIELD)
  @Constraint(validatedBy = UserIdValidator.class)
  public @interface ValidUserId {
  	
  	// 결과에대한 출력메세지
  	String message() default "아이디를 다시입력 해주세요!! 아이디는 4-12자 영어로만 이루어져야 합니다.";
  
  	Class<?>[] groups() default {};
  	Class<? extends Payload>[] payload() default {};
  
  }
  ```

  

- **TC CODE** 

  - UserControllerTest.java

  ```java
  @Test
  	public void checkOverlapIdTest() throws Exception {
  		ResultActions resultActions = mockMvc
  						.perform(get("/user/checkid/{id}", "hgdkk")
  						.contentType(MediaType.APPLICATION_JSON));
  		
  		resultActions.andExpect(status().isOk()).andDo(print())
  		.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

  

  - 성공결과

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(아이디 중복)

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì¤í¨2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%8B%A4%ED%8C%A82.PNG?raw=true)

  - 실패결과(유효성검사)

    ![junit_ìì´ëì¤ë³µì²´í¬ê²°ê³¼_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC%EA%B2%B0%EA%B3%BC_%EC%8B%A4%ED%8C%A8.PNG?raw=true)



------



#### 회원가입 API

- **Request**

  - POST
  - PARAMETER
    - userVo = 회원정보가 담긴 객체

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

  - 400: 실패 -  회원가입실패

    - "result" : "fail"

    - "message" : "회원가입에 실패하였습니다."

    - "data" : null

      

  - 400: 실패 -  유효성검사

    - "result" : "fail"

    - "message" : defaultMessage()

    - "data" : null

      

- **동작코드**

  - UserAPIController.java

  ```java
  /** TODO Message
  	 * 
  	 * 회원정보를 등록하는 메소드이면 회원객체인 UserVo와 유효성검사 결과가 저장되는 BindingResult 객체를 파라미터로 받는다.
  	 * 유효성검사를 실시한다.
  	 */
  	@ApiOperation(value = "회원가입")
  	@RequestMapping(value = "/join", method = RequestMethod.POST)
  	public ResponseEntity<JSONResult> join(@RequestBody @Valid UserVo userVo , BindingResult result) {
  		
  		HttpStatus status = HttpStatus.OK;
  		JSONResult jsonResult = JSONResult.success(true);
  		String message = null;
  		
  		if( result.hasErrors() ) {
  			List<ObjectError> list = result.getAllErrors();
  			for(ObjectError error : list) {
  				status = HttpStatus.BAD_REQUEST;
  				message = error.getDefaultMessage();
  				jsonResult = JSONResult.fail(message);
  				return makeResponseEntity(status, jsonResult);
  			}
  		}
  		
  		boolean emailOverlapCheckResult = userService.join(userVo);
  		if(!emailOverlapCheckResult) {
  			status = HttpStatus.BAD_REQUEST;
  			message = "회원가입에 실패하였습니다.";
  			jsonResult = JSONResult.fail(message);
  		}
  		
  		return makeResponseEntity(status, jsonResult);
  	}
  ```

  

  

  - UserVo.java

    ![UserVo.class.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/valid/UserVo.class.PNG?raw=true)

    

    



- **TC CODE** 

  - UserControllerTest.java

  ```java
  @Test
  	public void joinTest() throws Exception {
  		UserVo userVo = new UserVo();
  		userVo.setId("hhhbbb");
  		userVo.setName("하이홍");
  		userVo.setPassword("1234aaaa@@");
  		userVo.setGender("M");
  		userVo.setIsWithdrawal("Y");
  		userVo.setBirth("2019-07-29");
  		userVo.setContact("010-0000-0000");
  		userVo.setEmail("hgd888@cafe24.com");
  		
  		ResultActions resultActions = mockMvc
  						.perform(post("/user/join")
  						.contentType(MediaType.APPLICATION_JSON)
  						.content(new Gson().toJson(userVo)));
  
  		resultActions.andExpect(status().isOk()).andDo(print())
  		.andExpect(jsonPath("$.result", is("success")))
  		.andExpect(jsonPath("$.data", is(true)));
  	}
  ```

  

  - 성공결과

    ![junit_íìê°ì_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(회원가입 실패)

    ![junit_íìê°ì_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_%EC%8B%A4%ED%8C%A8.PNG?raw=true)

  - 실패결과(유효성검사)

    ![junit_íìê°ì_ì¤í¨2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85_%EC%8B%A4%ED%8C%A82.PNG?raw=true)



------



#### 로그인 API

- **Request**

  - POST
  - PARAMETER
    - userVo = 회원아이디, 패스워드가 담긴 객체

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : {

      ​	 "id" : 회원아이디,
      ​    "email" : null,
      ​    "password" : null,
      ​    "name" : 회원이름,
      ​    "birth" : null,
      ​    "contact" : null,
      ​    "gender" : null,
      ​    "withdrawal" : false

      }

  - 400: 실패 -  로그인실패

    - "result" : "fail"

    - "message" : "아이디와 비밀번호를 확인하세요."

    - "data" : null

      

  - 400: 실패 -  유효성검사

    - "result" : "fail"

    - "message" : "아이디를 다시입력 해주세요!! 아이디는 4-12자 영어로만 이루어져야 합니다."

    - "data" : null

      

- **동작코드**

  - UserAPIController.java

  ```java
  @Test
  	public void loginTest() throws Exception {
  		UserVo userVo = new UserVo();
  		userVo.setId("hgdddd");
  		userVo.setPassword("1234aaaa@@");
  		
  		ResultActions resultActions = mockMvc
  						.perform(post("/user/login")
  						.contentType(MediaType.APPLICATION_JSON)
  						.content(new Gson().toJson(userVo)));
  		
  		resultActions.andExpect(status().isOk()).andDo(print())
  		.andExpect(jsonPath("$.result", is("success")))
  		.andExpect(jsonPath("$.data.id", is("hgdddd")))
  		.andExpect(jsonPath("$.data.name", is("홍길동")));
  	}
  ```

  

  - UserVo.java

  ```java
  public class UserVo {
  	
  	@ValidUserId
  	private String id;
  	
  	@Email
  	@NotEmpty
  	private String email;
  	
  	@NotEmpty
  	@Pattern(regexp="(?=.*[A-Za-z])(?=.*\\d)(?=.*[$@$!%*#?&])[A-Za-z\\d$@$!%*#?&]{8,20}",
  		message="비밀번호는 8자 이상 20자 이하의 알파벳, 숫자, 특수문자를 조합하여 작성해야 합니다.") 
  	@Length(min=8, max=20, message="비밀번호는 8자 이상 20자 이하로 입력해야 합니다.")
  	private String password;
  	
  	@NotEmpty
  	@Length(min =2, max =8)
  	private String name;
  	
  	@NotEmpty
  	private String birth;
  	
  	@NotEmpty
  	private String contact;
  	
  	@NotEmpty
  	private String gender;
  	private String isWithdrawal;
  
  	public UserVo() {}
  	
  	public UserVo(String id, String password) {
  		this.id = id;
  		this.password = password;
  	}
  
  	public UserVo(String id) {
  		this.id = id;
  	}
  	
  	public String getId() {
  		return id;
  	}
  
  	public void setId(String id) {
  		this.id = id;
  	}
  
  	public String getEmail() {
  		return email;
  	}
  
  	public void setEmail(String email) {
  		this.email = email;
  	}
  
  	public String getPassword() {
  		return password;
  	}
  
  	public void setPassword(String password) {
  		this.password = password;
  	}
  
  	public String getName() {
  		return name;
  	}
  
  	public void setName(String name) {
  		this.name = name;
  	}
  
  	public String getBirth() {
  		return birth;
  	}
  
  	public void setBirth(String birth) {
  		this.birth = birth;
  	}
  
  	public String getContact() {
  		return contact;
  	}
  
  	public void setContact(String contact) {
  		this.contact = contact;
  	}
  
  	public String getGender() {
  		return gender;
  	}
  
  	public void setGender(String gender) {
  		this.gender = gender;
  	}
  
  	public String getIsWithdrawal() {
  		return isWithdrawal;
  	}
  
  	public void setIsWithdrawal(String isWithdrawal) {
  		this.isWithdrawal = isWithdrawal;
  	}
  
  	@Override
  	public String toString() {
  		return "UserVo [id=" + id + ", email=" + email + ", password=" + password + ", name=" + name + ", birth="
  				+ birth + ", contact=" + contact + ", gender=" + gender + ", isWithdrawal=" + isWithdrawal + "]";
  	}
  
  }
  ```

  

  

- **TC CODE** 

  - UserControllerTest.java

  ```java
  @Test
  	public void loginTest() throws Exception {
  		UserVo userVo = new UserVo();
  		userVo.setId("hgdddd");
  		userVo.setPassword("1234aaaa@@");
  		
  		ResultActions resultActions = mockMvc
  						.perform(post("/user/login")
  						.contentType(MediaType.APPLICATION_JSON)
  						.content(new Gson().toJson(userVo)));
  		
  		resultActions.andExpect(status().isOk()).andDo(print())
  		.andExpect(jsonPath("$.result", is("success")))
  		.andExpect(jsonPath("$.data.id", is("hgdddd")))
  		.andExpect(jsonPath("$.data.name", is("홍길동")));
  	}
  ```

  

  - 성공결과

    ![junit_ë¡ê·¸ì¸_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EB%A1%9C%EA%B7%B8%EC%9D%B8_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(로그인 실패)

    ![junit_ë¡ê·¸ì¸_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EB%A1%9C%EA%B7%B8%EC%9D%B8_%EC%8B%A4%ED%8C%A8.PNG?raw=true)

  - 실패결과(유효성검사)

    ![junit_ë¡ê·¸ì¸_ì¤í¨2.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EB%A1%9C%EA%B7%B8%EC%9D%B8_%EC%8B%A4%ED%8C%A82.PNG?raw=true)



------

