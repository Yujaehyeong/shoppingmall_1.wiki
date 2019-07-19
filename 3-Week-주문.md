

# Shopping Mall 3rd Week -주문

------





### 1.회원관련 기능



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

    

    

    



------



#### 주문목록보기 API

- **Request**

  - GET
  - PARAMETER
    - userId = 주문자 아이디

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

- **동작코드**

  - OrderAPIController.java
  - OrderService.java

- **TC CODE** 
  - OrderControllerTest.java
  - 성공결과

------



#### 주문상세보기 API

- **Request**

  - GET
  - PARAMETER
    - orderNo = 주문번호

  - 200: 성공
    - "result" : "success"
    - "message" : null
    - "data" : true

- **동작코드**

  - OrderAPIController.java
  - OrderService.java

- **TC CODE** 
  - OrderControllerTest.java
  - 성공결과

------

