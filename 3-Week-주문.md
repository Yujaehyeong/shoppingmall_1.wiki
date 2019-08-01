# Shopping Mall 3rd Week -주문

------





### 1.주문관련 기능



#### 주문하기 API

- **Request**

  - POST
  - PARAMETER
    - orderVo = 주문객체

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

- **동작코드**

  - OrderAPIController.java

  ```java
  @ApiOperation(value = "주문하기")
  	@RequestMapping(value="/add", method=RequestMethod.POST)
  public JSONResult add(@RequestBody OrderVo orderVo) {
  		
  	System.out.println(orderVo);
  		boolean orderAddResult = OrderService.add(orderVo);
  	
  		return JSONResult.success(orderAddResult);
  }
  ```

  - OrderService.java

  ```java
  public boolean add(OrderVo orderVo) {
  
  		System.out.println(orderVo);
  		if (1 == orderDao.insertOrder(orderVo)) {
  			for (OrderProductVo orderProductVo : orderVo.getOrderProductVos()) {
  				System.out.println(orderProductVo);
  				if (orderDao.insertOrderProduct(orderProductVo) != 1)
  					return false;
  			}
  		}else {
  			return false;
  		}
  		return true;
  	}
  ```

  

- **TC CODE** 

  - OrderControllerTest.java

    ```java
    @Test
    	public void putOrderTest() throws Exception {
    	
    		OrderVo orderVo = new OrderVo();
    	orderVo.setNo(1L);
    		orderVo.setOrderNo("ASD123213");
    	orderVo.setTitle("절개나시티 외 3개의 상품");
    		orderVo.setDescription("절개나시티및  반팔티 청바지등");
    	orderVo.setDestination("서울시 관악구 봉천로 13길 1");
    		orderVo.setDetailAddress("105동 2103호");
    	orderVo.setPostalCode("380-1231");
    		orderVo.setRequirement("빠른배송 부탁드립니다.");
    		orderVo.setPhoneNumber("010-7754-3213");
    		orderVo.setContact("010-7653-1141");
    		orderVo.setEmail("abc@naver.com");
    		orderVo.setPassword("주문123");
    		orderVo.setOrderStatus("주문");
    		orderVo.setDeliverStatus("배송준비중");
    		orderVo.setOrderDate("2019-07-18");
    		orderVo.setRefundBank("기업은행");
    		orderVo.setRefundAccount("11085631432");
    		orderVo.setTotalPrice(78500);
    		orderVo.setDeliverNumber("GYTD19434222AE");
    		orderVo.setTrackingNumber("S704549545123");
    		orderVo.setUserId("hgdkkk");
    		
    		OrderProductVo orderProductVo = new OrderProductVo();
    		orderProductVo.setAmount(2);
    		orderProductVo.setPrice(50000);
    		orderProductVo.setDisplayedProductNo(1L);
    		orderProductVo.setOrderNo(orderVo.getNo());
    		OrderProductVo orderProductVo2 = new OrderProductVo();
    		orderProductVo2.setAmount(1);
    		orderProductVo2.setPrice(38000);
    		orderProductVo2.setDisplayedProductNo(2L);
    		orderProductVo2.setOrderNo(orderVo.getNo());
    		
    		List<OrderProductVo> orderProductVos = new ArrayList<OrderProductVo>();
    		
    		orderProductVos.add(orderProductVo);
    		orderProductVos.add(orderProductVo2);
    		orderVo.setOrderProductVos(orderProductVos);
    		
    		ResultActions resultActions = mockMvc.perform(
    				post("/order/add")
    				.contentType(MediaType.APPLICATION_JSON)
    				.content(new Gson().toJson(orderVo)));
    		
    		resultActions.andExpect(status().isOk()).andDo(print())
    				.andExpect(jsonPath("$.result", is("success")))
    				.andExpect(jsonPath("$.data.orderProductVos[0].orderNo", is(1)));
    	}
    ```

  - 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : {
      "no" : 1,
      "orderNo" : "ASD123213",
      "title" : "절개나시티 외 3개의 상품",
      "description" : "절개나시티및  반팔티 청바지등",
      "destination" : "서울시 관악구 봉천로 13길 1",
      "detailAddress" : "105동 2103호",
      "postalCode" : "380-1231",
      "requirement" : "빠른배송 부탁드립니다.",
      "phoneNumber" : "010-7754-3213",
      "contact" : "010-7653-1141",
      "email" : "abc@naver.com",
      "password" : "주문123",
      "orderStatus" : "주문",
      "orderDate" : "2019-07-18",
      "refundBank" : "기업은행",
      "refundAccount" : "11085631432",
      "totalPrice" : 78500,
      "deliverStatus" : "배송준비중",
      "deliverNumber" : "GYTD19434222AE",
      "trackingNumber" : "S704549545123",
      "completeDeliverDate" : null,
      "userId" : "hgdkkk",
      "orderProductVos" : [ {
        "orderNo" : 1,
        "displayedProductNo" : 1,
        "amount" : 2,
        "price" : 50000,
        "displayedProductVo" : null,
        "displayedProducts" : null
      }, {
        "orderNo" : 1,
        "displayedProductNo" : 2,
        "amount" : 1,
        "price" : 38000,
        "displayedProductVo" : null,
        "displayedProducts" : null
      } ]
    }
  ```

  

  #### 설계방식 및 이슈리스트           

  ```markdown
  - 주문이 됐을때 진열상품과 주문_상품 연결되어 있기때문에 주문테이블과 주문_상품 테이블에 모두 INSERT 해준다. 
  
  - 주문_상품 테이블에 데이터가 들어왔을때 해당 진열상품의 번호를 이용하여 진열상품의 개수를 -1 해줄 계획이었지만, 쿼리문으로 처리하는 방식이 미숙하여 자바코드로 직접 처리해줄 예정이다.
  ```

  

  

  



------



#### 주문목록보기 API

- **Request**

  - GET
  - PARAMETER
    - userId = 주문자ID

- **Response**

  - 200: 성공
    - "result" : "success"
  - "message" : null
    - "data" : [ {
      "no" : 4,
          "orderNo" : 주문번호,
        "title" : "주문 제목",
          "description" : null,
          "destination" : null,
          "detailAddress" : null,
          "postalCode" : null,
          "requirement" : null,
          "phoneNumber" : null,
          "contact" : null,
          "email" : null,
          "password" : null,
          "orderStatus" : "주문",
          "orderDate" : "주문날짜",
          "refundBank" : null,
          "refundAccount" : null,
          "totalPrice" : 총가격,
          "deliverStatus" : null,
          "deliverNumber" : null,
          "trackingNumber" : null,
          "completeDeliverDate" : null,
          "userId" : null,
          "orderProductVos" : null
        }]

- **동작코드**

  - OrderAPIController.java

  ```java
  	@ApiOperation(value = "주문목록")
  	@RequestMapping(value="/list/{userId}", method=RequestMethod.GET)
  	public JSONResult list(@PathVariable String userId) {
  		
  		List<OrderVo> orderAddResult = OrderService.getOrderListByUserId(userId);
  		
  		return JSONResult.success(orderAddResult);
  	}
  ```

  

- **TC CODE** 

  - OrderControllerTest.java

  ```java
  	@Test
  	public void getOrderListTest() throws Exception {
  		
  		String userId = "hgdkkk";
  		
  		ResultActions resultActions = mockMvc.perform(
  				get("/order/list/{userId}", userId)
  				.contentType(MediaType.APPLICATION_JSON));
  		
  		resultActions.andExpect(status().isOk()).andDo(print())
  				.andExpect(jsonPath("$.result", is("success")));
  	}
  ```

  

  - 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : [ {
      "no" : 4,
      "orderNo" : "ASD123213",
      "title" : "절개나시티 외 3개의 상품",
      "description" : null,
      "destination" : null,
      "detailAddress" : null,
      "postalCode" : null,
      "requirement" : null,
      "phoneNumber" : null,
      "contact" : null,
      "email" : null,
      "password" : null,
      "orderStatus" : "주문",
      "orderDate" : "2019-07-22 14:00:47.0",
      "refundBank" : null,
      "refundAccount" : null,
      "totalPrice" : 78500,
      "deliverStatus" : null,
      "deliverNumber" : null,
      "trackingNumber" : null,
      "completeDeliverDate" : null,
      "userId" : null,
      "orderProductVos" : null
    }]
  ```

  #### 설계방식 및 이슈리스트           

  ```markdown
  - 주문목록을 보여줄때에는 주문테이블에 있는 데이터만 찾아와서 처리해줄 수 있기때문에 join없이 처리하였다.
  - 주문 역시도 상황별로 DTO를 생성해주기에는 시간이 부족하다고 판단되어 OrderVo 하나만 사용하였다.
  ```

  

------



#### 주문상세보기 API

- **Request**

- GET

  - PARAMETER
    - orderNo = 주문번호

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : {
        "no" : 1,
        "orderNo" : null,
        "title" : "주문제목,
        "description" : "주문설명,
        "destination" : "배송지,
        "detailAddress" : "상세주소",
        "postalCode" : "우편번호",
        "requirement" : "요구사항",
        "phoneNumber" : "핸드폰번호",
        "contact" : "연락처",
        "email" : "이메일",
        "password" : null,
        "orderStatus" : "주문상태",
        "orderDate" : "주문날짜",
        "refundBank" : "환불은행",
        "refundAccount" : "환불계좌",
        "totalPrice" : 총가격,
        "deliverStatus" : "배송상태",
        "deliverNumber" : null,
        "trackingNumber" : "송장번호",
        "completeDeliverDate" : null,
        "userId" : "주문자아이디",
        "orderProducts" : [ {
          "orderNo" : 주문번호,
          "displayedProductNo" : 주문상품번호,
          "amount" : 수량,
          "price" : 50000,
          "displayedProductVo" : {
            "no" : null,
            "code" : "진열상품코드",
            "name" : "진열상품명",
            "option" : "진열상품옵션",
            "mainImagePath" : "대표이미지저장경로",
            "amount" : 0,
            "stockCheck" : null,
            "additionalFee" : 추가비용,
            "price" : 진열상품가격,
            "productVo" : null,
            "productNo" : 상품번호
          }
        } ]
      }

- **동작코드**

  - OrderAPIController.java

  ```java
  @ApiOperation(value = "주문상세보기")
  	@RequestMapping(value="/{orderNo}", method=RequestMethod.GET)
  	public JSONResult detail(@PathVariable Long orderNo) {
  		
  		OrderVo orderVo = OrderService.getOrderByOrderNo(orderNo);
  		
  		return JSONResult.success(orderVo);
  	}
  ```

  

  

- **TC CODE** 

  - OrderControllerTest.java

  ```java
  	@Test
  	public void getOrderDetailTest() throws Exception {
  
  		Long orderNo = 1L;
  
  		ResultActions resultActions = mockMvc
  				.perform(get("/order/{orderNo}", orderNo)
  						.contentType(MediaType.APPLICATION_JSON));
  
  		resultActions
  		.andExpect(status().isOk())
  		.andDo(print())
  		.andExpect(jsonPath("$.result", is("success")));
  ```

  

  - 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : {
      "no" : 1,
      "orderNo" : null,
      "title" : "절개나시티 외 3개의 상품",
      "description" : "절개나시티및  반팔티 청바지등",
      "destination" : "서울시 관악구 봉천로 13길 1",
      "detailAddress" : "105동 2103호",
      "postalCode" : "380-1231",
      "requirement" : "빠른배송 부탁드립니다.",
      "phoneNumber" : "010-7754-3213",
      "contact" : "010-7653-1141",
      "email" : "abc@naver.com",
      "password" : null,
      "orderStatus" : "주문",
      "orderDate" : "2019-07-19 16:49:15.0",
      "refundBank" : "기업은행",
      "refundAccount" : "11085631432",
      "totalPrice" : 78500,
      "deliverStatus" : "배송준비중",
      "deliverNumber" : null,
      "trackingNumber" : "S704549545123",
      "completeDeliverDate" : null,
      "userId" : "hgdkkk",
      "orderProducts" : [ {
        "orderNo" : 1,
        "displayedProductNo" : 1,
        "amount" : 2,
        "price" : 50000,
        "displayedProductVo" : {
          "no" : null,
          "code" : "P001PKT23BKL",
          "name" : "절개나시티",
          "option" : "블랙/L",
          "mainImagePath" : "d:/shop/top/abc",
          "amount" : 0,
          "stockCheck" : null,
          "additionalFee" : 0,
          "price" : 36000,
          "productVo" : null,
          "productNo" : 1
        }
      }, {
        "orderNo" : 1,
        "displayedProductNo" : 2,
        "amount" : 1,
        "price" : 38000,
        "displayedProductVo" : {
          "no" : null,
          "code" : "P001PKT23BKM",
          "name" : "기본반바지",
          "option" : "블랙/M",
          "mainImagePath" : "d:/shop/bottom/abc",
          "amount" : 0,
          "stockCheck" : null,
          "additionalFee" : 0,
          "price" : 35000,
          "productVo" : null,
          "productNo" : 2
        }
      } ]
    }
  ```



- #### 설계방식 및 이슈리스트           

  ```markdown
  - 주문상세보기를 할때에는 주문 - 주문_상품 - 진열상품 - 상품 테이블의 있는 데이터가 모두 필요하여 4개의 테이블을 join하였다. 
  ```

  

------





------

