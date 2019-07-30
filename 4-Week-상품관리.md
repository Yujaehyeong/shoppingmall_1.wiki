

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
  /** TODO Message - 상품추가하기
  	  * 
  	  * 저장 할 json 형태의 데이터를 상품객체인 ProductVo 타입의 파라미터로 받아서 사용한다.
  	  * ProductVo 객체에는 진열상품객체의 리스트인  displayedProducts, 옵션객체 리스트인 options,
  	  * 이미지 객체 리스트인 productImages 필드가 존재한다. 
  	  * 해당리스트들은 productService 객체에서 각각 DB와 연결된 insert 메소드를 호출하여 저장된다. 
  	  * */
  	@ApiOperation(value = "상품추가하기")
  	@RequestMapping(value="", method=RequestMethod.POST)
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
    		
    		// ProductVo 객체생성 및 데이터 세팅
    		ProductVo productVo = new ProductVo();
    		productVo.setNo(13L);
    		productVo.setCode("P001PHG");
    		productVo.setName("댄디자켓");
    		productVo.setCompleteCategory("상의/자켓");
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
    		
    		// 사전에 저장된 카테고리를 선택한 다음에 상품을 등록하기 때문에 카테고리 목록보기 api를 호출한다.
    		ResultActions categoryResult = mockMvc.perform(get("/category/list", productVo)
    				.contentType(MediaType.APPLICATION_JSON));
    		
    		// 카테고리 목록보기 api의 호출결과를 Gson을 통해 원하는 데이터를 추출한다.
    		String resultString = categoryResult.andReturn().getResponse().getContentAsString();
    		
    		// json을 Obejct 형태로 변경하기 위한 Gson 객체생성 
    		Gson gson = new Gson();
    		
    		// 결과가 직접 선언한 JSONResult 클래스 형태의 Json String이기 때문에 JSONResult형태의 객체로 변환한다. 
    		JSONResult jsonResult = gson.fromJson(resultString, JSONResult.class);
    		
    		// 카테고리형태의 List중 0번째 index에 해당하는 카테고리의 번호를 선택했다고 가정한 후, ProductVo에 저장한다.
    		List<CategoryVo> list = gson.fromJson(gson.toJson(jsonResult.getData()),
    				new TypeToken<List<CategoryVo>>() {}.getType());
    		productVo.setCategoryNo(list.get(0).getNo());
    		
    		// 상품을 등록할때에는 진열상품, 옵션, 이미지 리스트도 같이 저장이 되기때문에 ProductVo 객체에 필요한 데이터를 저장한다.
    		List<DisplayedProductVo> displayedProducts = new ArrayList<DisplayedProductVo>();
    		displayedProducts.add(new DisplayedProductVo(null, "fdsfdsf123", "댄디자켓", "블랙/M", "d:/top/jacket/abc.jpg", 200,
    				"N", 0, 52000, null));
    		List<OptionVo> options = new ArrayList<OptionVo>();
    		options.add(new OptionVo(null, "PHG", "색상", "블랙/화이트/오트밀", null));
    		List<ProductImage> productImages = new ArrayList<ProductImage>();
    		productImages.add(new ProductImage(null, "d:/top/jacket/abc.jpg", "Y", null));
    		
    		productVo.setDisplayedProducts(displayedProducts);
    		productVo.setOptions(options);
    		productVo.setProductImages(productImages);
    		
    		// POST 방식의 상품추가하기 API를 호출한다.
    		ResultActions resultActions = mockMvc.perform(post("/product", productVo)
    				.contentType(MediaType.APPLICATION_JSON).content(gson.toJson(productVo)));
    		
    		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
    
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



#### 상품목록보기 API

- **Request**

  - GET
  - PARAMETER
    - keyword =  상품명
    - categoryNo = 카테고리번호
    - curpageNum = 현재페이지번호
    - showProductNo = 보여줄 상품개수

- **Response**

  - 200: 성공

    - "result" : "success"
    - "message" : null

    - "data" : [ {
          "no" : 상품번호,
          "code" : null,
          "name" : "상품명",
          "completeCategory" : "상품완성카테고리",
          "material" : null,
          "description" : null,
          "detailDescription" : null,
          "supplyPrice" : 0,
          "consumerPrice" : 소비가격,
          "manufacturer" : null,
          "supplier" : null,
          "home" : null,
          "manufactureDate" : null,
          "restockCheck" : null,
          "purchaseCount" : null,
          "displayCheck" : "Y/N",
          "saleCheck" : "Y/N",
          "hits" : null,
          "preferenceScore" : 0,
          "postPriority" : 0,
          "regDate" : "상품등록일",
          "categoryNo" : null,
          "mainImage" : "상품대표이미지",
          "displayedProducts" : null,
          "options" : null,
          "productImages" : null
        }]

- **동작코드**

  - ProductAPIController.java

  ```java
  /** TODO Message - 상품목록보기
  	  * 
  	  * 검색 할 상품명에 포함되어있는 keyword, 카테고리번호인 categoryNo, 사용자가 클릭한 페이지번호인 curPageNum,
  	  * 한페이지당 화면에 나타낼 상품의 개수인 showProductNum을 파라미터로 받아서 사용한다.
  	  * 페이징 처리를 할 Paging 클래스를 이용하여 찾아올 상품들의 구간 및 개수를 설정한다.
  	  * service 및 repository 구간의 메소드는 단순한 SELECT 형태의 메소드이다. 
  	  * 보여줄 첫번째 상품의 인덱스와, 보여줄 개수를 인자로 넣어주면서 상품리스트를 찾아온다
  	  * */
  	@ApiOperation(value = "상품목록보기")
  	@RequestMapping(value="/list/{keyword}/{categoryNo}/{curPageNum}/{showProductNum}", method=RequestMethod.GET)
  	public JSONResult list(@PathVariable (value="keyword") String keyword,
  			@PathVariable(value="categoryNo") Long categoryNo,
  			@PathVariable(value="curPageNum") int curPageNum,
  			@PathVariable(value="showProductNum") int showProductNum) {
  		
  		if("empty".equals(keyword)) keyword = "";
  		
  		Long productCount = productService.getProductCount(keyword, categoryNo);
  		Paging paging = new Paging();
  		paging.pagingSetting(productCount, showProductNum , curPageNum);
  		
  		List<ProductVo> list = productService.getSearchProductList(keyword, categoryNo, paging.getStartPageNum(), showProductNum);
  		
  		return JSONResult.success(list);
  	}
  ```

  

- **TC CODE** 

  - ProductControllerTest.java

  ```java
  @Test
  	public void getProductListTest() throws Exception {
  		// 검색 조건에서 필요한 데이터 세팅
  		String keyword = "댄디";
  		Long categoryNoLong = 0L;
  		int curPageNum = 1;
  		int showProductNum = 5;
  		
  		// GET 방식의 상품목록보기 API를 호출한다.
  		ResultActions resultActions = mockMvc
  				.perform(get("/product/list/{keyword}/{categoryNo}/{curPageNum}/{showProductNum}",
  						keyword, categoryNoLong, curPageNum, showProductNum)
  						.contentType(MediaType.APPLICATION_JSON));
  		
  		resultActions.andExpect(status().isOk()).andDo(print()).andExpect(jsonPath("$.result", is("success")));
  		
  	}
  ```

  

- 성공결과

  ```json
  Body = {
    "result" : "success",
    "message" : null,
    "data" : [ {
      "no" : 39,
      "code" : null,
      "name" : "댄디자켓",
      "completeCategory" : "상의/자켓",
      "material" : null,
      "description" : null,
      "detailDescription" : null,
      "supplyPrice" : 0,
      "consumerPrice" : 25000,
      "manufacturer" : null,
      "supplier" : null,
      "home" : null,
      "manufactureDate" : null,
      "restockCheck" : null,
      "purchaseCount" : null,
      "displayCheck" : "Y",
      "saleCheck" : "Y",
      "hits" : null,
      "preferenceScore" : 0,
      "postPriority" : 0,
      "regDate" : "2019-07-30 17:37:38.0",
      "categoryNo" : null,
      "mainImage" : "d:/top/jacket/abc.jpg",
      "displayedProducts" : null,
      "options" : null,
      "productImages" : null
    }]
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
  /** TODO Message - 상품정보보기
  	  * 
  	  * 상세정보를 확인할 상품번호 productNo를 Long 형태의 파라미터로 받아서 사용한다.
  	  * service 및 repository 구간의 메소드도 단순한 READ 형태의 메소드이며
  	  * DB에서 SELECT할 때, 진열상품객체의 리스트인  displayedProducts, 옵션객체 리스트인 options,
  	  * 이미지 객체 리스트인 productImages를 mybatis의 ResultMap 기능으로 함께 읽어온다.
  	  * 
  	  * */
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
  		
  		// 상세보기를 할 상품번호 세팅
  		Long productNo = 1L;
  
  		// GET 방식의 상품삭제하기 API를 호출한다.
  		ResultActions resultActions = mockMvc
  				.perform(get("/product/{productNo}",
                               productNo).contentType(MediaType.APPLICATION_JSON));
  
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
  /** TODO Message - 상품삭제하기
  	  * 
  	  * 삭제 할 상품번호 productNo를 Long 형태의 파라미터로 받아서 사용한다.
  	  * 상품이 삭제되면 그에 관련된 정보들이 삭제되어야 하기 때문에 service 구간에서 
  	  * 옵션, 진열상품, 이미지를 삭제하는 메소드를 호출하여 모두삭제한다.
  	  *   
  	  * */
  	@ApiOperation(value = "상품삭제하기")
  	@RequestMapping(value="/{productNo}", method=RequestMethod.DELETE)
  	public JSONResult remove(@PathVariable Long productNo) {
  		boolean removeResult = productService.remove(productNo);
  		return JSONResult.success(removeResult);
  	}
  ```

  - ProductService.java

  ```java
  public boolean remove(Long productNo) {
  		return 1==productDao.deleteOptionByProductNo(productNo) && 
              1 == productDao.deleteDisplayedProductByProductNo(productNo)
  				&& 1 == productDao.deleteImageByProductNo(productNo) && 
              1 == productDao.deleteProduct(productNo);
  	}
  ```

  

- **TC CODE** 

  - ProductControllerTest.java

  ```java
  @Test
  	public void removeProductTest() throws Exception {
  		// 삭제할 상품번호 세팅
  		Long productNo = 41L;
  		
  		// DELETE 방식의 상품상세보기 API를 호출한다.
  		ResultActions resultActions = mockMvc
  				.perform(delete("/product/{productNo}", productNo).contentType(MediaType.APPLICATION_JSON));
  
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
  /** TODO Message - 상품수정하기
  	  * 
  	  * json 형태의 데이터를 상품객체인 ProductVo 타입의 파라미터로 받아서 사용한다.
  	  * service 및 repository 구간의 메소드도 단순한 UPDATE 형태의 메소드이다.  
  	  * 
  	  * */
  	@ApiOperation(value = "상품수정하기")
  	@RequestMapping(value="", method=RequestMethod.PUT)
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

  

  - ProductService

  ```java
  public boolean removeOption(Long productNo, Long optionNo, String optionValue) {
  		return 1==productDao.deleteOptionByOptionNo(optionNo) && 
  				1==productDao.deleteDisplayedProductByOption(productNo, optionValue);
  	}
  ```

------

