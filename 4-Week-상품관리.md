

# Shopping Mall 4rd Week -상품

------





### 1.상품관련 기능



#### 상품(상품, 진열상품, 옵션, 이미지) 추가하기 API

- **Request**

  - POST
  - PARAMETER
    - ProductVo = 상품객체

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품추가하기")
  	@RequestMapping(value="/add", method=RequestMethod.POST)
  	public JSONResult add(@RequestBody ProductVo productVo) {
  		boolean addResult = productService.add(productVo);
  		
  		return JSONResult.success(addResult);
  	}
  ```

  

  - ProductService.java

  ```java
  public boolean add(ProductVo productVo) {
  		
  		int productInsertResult = productDao.insertProduct(productVo);
  		
  		if(productInsertResult != 1) return false;
  		
  		for (DisplayedProductVo displayedProductVo : productVo.getDisplayedProducts()) {
  			displayedProductVo.setProductNo(productVo.getNo());
  			int insertResult = productDao.insertDisplayedProduct(displayedProductVo);
  			
  			if(1!=insertResult) return false;
  		}
  		
  		for (OptionVo optionVo : productVo.getOptions()) {
  			optionVo.setProductNo(productVo.getNo());
  			int insertResult = productDao.insertOption(optionVo);
  			
  			if(1!=insertResult) return false;
  		}
  		
  		for (ProductImage image : productVo.getProductImages()) {
  			image.setProductNo(productVo.getNo());
  			int insertResult = productDao.insertImage(image);
  			
  			if(1!=insertResult) return false;
  		}
  		
  		return true;
  	}
  ```



- **TC CODE** 

  - ProductControllerTest.java

    ```java
    @Test
    	public void addProductTest() throws Exception {
    
    		ProductVo productVo = new ProductVo();
    		productVo.setCode("P001PKT78");
    		productVo.setName("슬라브티셔츠");
    		productVo.setMaterial("나일론 100%");
    		productVo.setDescription("##%#%%#");
    		productVo.setDetailDescription("detail!@#!#!@");
    		productVo.setSupplyPrice(43000);
    		productVo.setConsumerPrice(25000);
    		productVo.setManufacturer("나이스");
    		productVo.setSupplier("나이스");
    		productVo.setHome("미국");
    		productVo.setManufactureDate("2019-07-21");
    		productVo.setRestockCheck("N");
    		productVo.setPurchaseCount(126L);
    		productVo.setDisplayCheck("Y");
    		productVo.setSaleCheck("Y");
    		productVo.setHits(219L);
    		productVo.setPreferenceScore(9);
    		productVo.setPostPriority(0);
    		productVo.setCategoryNo(1L);
    		
    		
    		ResultActions resultActions = mockMvc
    				.perform(post("/product/add", productVo)
    						.contentType(MediaType.APPLICATION_JSON)
    						.content(new Gson().toJson(productVo)));
    		
    		resultActions.andExpect(status().isOk())
    		.andDo(print())
    		.andExpect(jsonPath("$.result", is("success")));
    		
    	}
    ```

    

  - 성공결과

    ```json
    Body = {
      "result" : "success",
      "message" : null,
      "data" : true
    }
    ```

    

    

    



------



#### 상품정보보기 API

- **Request**

  - GET
  - PARAMETER
    - productNo= 상품번호

- **Response**

  - 200: 성공
    - "result" : "success"
  - "message" : null
    - "data" : {
          "no" : 상품번호,
          "code" : "상품코드",
          "name" : "상품명",
          "material" : "상품소재",
          "description" : "상품설명",
          "detailDescription" : "상품상세설명",
          "supplyPrice" : 공급가격,
          "consumerPrice" : 소비자가격,
          "manufacturer" : 제조업체,
          "supplier" : "공급업체",
          "home" : "생산지",
          "manufactureDate" : "제조일자",
          "restockCheck" : "Y/N",
          "purchaseCount" : 구매횟수,
          "displayCheck" : "Y/N",
          "saleCheck" : "Y/N",
          "hits" : 조회수,
          "preferenceScore" : 선호점수,
          "postPriority" : 게시우선순위,
          "categoryNo" : 카테고리번호,
          "displayedProducts" : [ {
            "no" : 진열상품번호,
            "code" : "진열상품코드",
            "name" : "상품명",
            "option" : "진열상품옵션",
            "mainImagePath" : "대표이미지경로",
            "amount" : 진열상품수량,
            "stockCheck" : "Y/N",
            "additionalFee" : 추가금액,
            "price" : 가격,
            "productVo" : null,
            "productNo" : 상품번호
          } ],
          "options" : [ {
            "no" : 옵션번호,
            "code" : "옵션코드",
            "optionKey" : "옵션명",
            "optionValues" : "옵션값",
            "productNo" : 상품번호
          } ],
          "productImages" : [ {
            "no" : 이미지번호,
            "imagePath" : "이미지경로",
            "mainImageCheck" : "Y/N"
          } ]
        }

- **동작코드**

  - ProductAPIController.java

  ```java
  	@ApiOperation(value = "상품정보보기")
  	@RequestMapping(value="/{productNo}", method=RequestMethod.GET)
  	public JSONResult get(@PathVariable Long productNo) {
  		
  		ProductVo productVo = productService.getProductByProductNo(productNo);
  		
  		return JSONResult.success(productVo);
  	}
  ```

  

- **TC CODE** 

  - ProductControllerTest.java

  ```java
  	@Test
  	public void getProductTest() throws Exception {
  
  		Long productNo = 1L;
  
  		ResultActions resultActions = mockMvc
  				.perform(get("/product/{productNo}", productNo).contentType(MediaType.APPLICATION_JSON));
  
  		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
  
  	}
  ```

  

- 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : {
      "no" : 1,
      "code" : "P001PKT23",
      "name" : "절개티셔츠",
      "material" : "면 100%",
      "description" : "~~~~~~~~~~~~",
      "detailDescription" : "!!!!!!!!!!!!!111",
      "supplyPrice" : 40000,
      "consumerPrice" : 35000,
      "manufacturer" : "마루",
      "supplier" : "마루",
      "home" : "베트남",
      "manufactureDate" : "2019-06-23 00:00:00.0",
      "restockCheck" : "N",
      "purchaseCount" : 21,
      "displayCheck" : "Y",
      "saleCheck" : "Y",
      "hits" : 212,
      "preferenceScore" : 9,
      "postPriority" : 0,
      "categoryNo" : 1,
      "displayedProducts" : [ {
        "no" : 1,
        "code" : "P001PKT23BKL",
        "name" : "절개나시티",
        "option" : "블랙/L",
        "mainImagePath" : "d:/shop/top/abc",
        "amount" : 157,
        "stockCheck" : "N",
        "additionalFee" : 1000,
        "price" : 36000,
        "productVo" : null,
        "productNo" : 1
      } ],
      "options" : [ {
        "no" : 1,
        "code" : "CBT",
        "optionKey" : "색상",
        "optionValues" : "블랙/화이트/그린",
        "productNo" : 1
      }, {
        "no" : 2,
        "code" : "SBY",
        "optionKey" : "사이즈",
        "optionValues" : "S/M/L",
        "productNo" : 1
      } ],
      "productImages" : [ {
        "no" : 1,
        "imagePath" : "d:/shop/top/abc",
        "mainImageCheck" : "Y"
      } ]
    }
  ```

  

------



#### 상품삭제하기 API

- **Request**

- DELETE

  - PARAMETER
    - productNo= 상품번호

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품삭제하기")
  	@RequestMapping(value="/remove/{productNo}", method=RequestMethod.DELETE)
  	public JSONResult remove(@PathVariable Long productNo) {
  		
  		boolean removeResult = productService.remove(productNo);
  		return JSONResult.success(removeResult);
  	}
  ```

  

- **TC CODE** 

  - ProductControllerTest.java

  ```java
  @Test
  	public void removeProductTest() throws Exception {
  
  		Long productNo = 41L;
  		ResultActions resultActions = mockMvc
  				.perform(delete("/product/remove/{productNo}", productNo).contentType(MediaType.APPLICATION_JSON));
  		
  		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
  
  	}
  ```

  

- 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : true
  ```

  

------

#### 상품수정하기 API

- **Request**

- PUT

  - PARAMETER
    - ProductVo = 상품객체

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품수정하기")
  	@RequestMapping(value="/modify", method=RequestMethod.PUT)
  	public JSONResult modify(@RequestBody ProductVo productVo) {
  		boolean modifyResult = productService.modify(productVo);
  		return JSONResult.success(modifyResult);
  	}
  ```

  

- **TC CODE** 

  - ProductControllerTest.java

  ```java
  @Test
  	public void modifyProductTest() throws Exception {
  
  		ProductVo productVo = new ProductVo();
  		productVo.setNo(38L);
  		productVo.setCode("P001TBT");
  		productVo.setName("투버튼자켓");
  		productVo.setMaterial("캐시미어 100%");
  		productVo.setDescription("!@#@!#@!");
  		productVo.setDetailDescription("detail!@#!#!@");
  		productVo.setSupplyPrice(43000);
  		productVo.setConsumerPrice(25000);
  		productVo.setManufacturer("나이스"); 
  		productVo.setSupplier("나이스");
  		productVo.setHome("미국");
  		productVo.setManufactureDate("2019-07-21");
  		productVo.setRestockCheck("N");
  		productVo.setPurchaseCount(126L);
  		productVo.setDisplayCheck("Y");
  		productVo.setSaleCheck("Y");
  		productVo.setHits(219L);
  		productVo.setPreferenceScore(9);
  		productVo.setPostPriority(0);
  		productVo.setCategoryNo(1L);
  		
  		
  		ResultActions resultActions = mockMvc
  				.perform(put("/product/modify", productVo)
  						.contentType(MediaType.APPLICATION_JSON)
  						.content(new Gson().toJson(productVo)));
  		
  		resultActions.andExpect(status().isOk())
  		.andDo(print())
  		.andExpect(jsonPath("$.result", is("success")));
  		
  	}
  ```

  

- 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : true
  }
  ```

  

------



#### 상품이미지 추가하기 API

- **Request**

- POST

  - PARAMETER
    - productImage = 상품이미지객체

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품이미지 추가하기")
  	@RequestMapping(value="image/add", method=RequestMethod.POST)
  	public JSONResult addImage(@RequestBody ProductImage productImage) {
  		boolean addResult = productService.addImage(productImage);
  		return JSONResult.success(addResult);
  	}
  ```

  

------

#### 상품이미지 삭제하기 API

- **Request**

- DELETE

  - PARAMETER
    - imageNo = 상품이미지번호

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품이미지 삭제하기")
  	@RequestMapping(value="image/remove/{imageNo}", method=RequestMethod.DELETE)
  	public JSONResult removeImage(@PathVariable Long imageNo) {
  		boolean removeResult = productService.removeImage(imageNo);
  		return JSONResult.success(removeResult);
  	}
  ```

  

------

#### 상품옵션 추가하기 API

- **Request**

- POST

  - PARAMETER
    - optionVo = 상품옵션객체

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품옵션 추가하기")
  	@RequestMapping(value="option/add", method=RequestMethod.POST)
  	public JSONResult addOption(@RequestBody OptionVo optionVo) {
  		boolean addResult = productService.addOption(optionVo);
  		return JSONResult.success(addResult);
  	}
  ```

  

------

#### 상품옵션 삭제하기 API

- **Request**

- DELETE

  - PARAMETER
    - imageNo = 상품이미지번호

- 200: 성공

  - "result" : "success"
  - "message" : null
  - "data" : true
        

- **동작코드**

  - ProductAPIController.java

  ```java
  @ApiOperation(value = "상품옵션 삭제하기")
  	@RequestMapping(value="option/remove/{productNo}/{optionNo}/{optionValue}", method=RequestMethod.DELETE)
  	public JSONResult removeOption( @PathVariable Long productNo , @PathVariable Long optionNo, @PathVariable String optionValue) {
  		boolean removeResult = productService.removeOption(productNo, optionNo, optionValue);
  		return JSONResult.success(removeResult);
  	}
  ```

------

