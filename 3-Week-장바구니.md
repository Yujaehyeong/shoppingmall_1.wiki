

# Shopping Mall 3rd Week -장바구니

------





### 장바구니 관련 기능



#### 장바구니담기 API

- **Request**

  - POST
  - PARAMETER
  - cartVo = 장바구니담기할 객체

- **Response**

  - 200: 성공

    - "result" : "success"

    - "message" : null

    - "data" : true

      

  - 400: 실패 -  장바구니담기 실패

    - "result" : "fail"

    - "message" : "장바구니담기가 실패했습니다."

    - "data" : null

      

- **동작코드**

  - CartAPIController.java

  ![ì»¨í¸ë¡¤ë¬_ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)

  

  - DisplayedProductVo.java

    ![DisplayedProductVo.class.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/valid/DisplayedProductVo.class.PNG?raw=true)



- **TC CODE** 

  - CartControllerTest.java

    ![junit_ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)

  - 성공결과

    ![junit_ì¥ë°êµ¬ëë´ê¸°_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(장바구니 담기 실패)

    ![junit_ì¥ë°êµ¬ëë´ê¸°_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0_%EC%8B%A4%ED%8C%A8.PNG?raw=true)



------



#### 장바구니 목록보기 API

- **Request**

  - GET
  - PARAMETER
    - userId = 회원아이디

- **Response**

  - 200: 성공
    - "result" : "success"
    - "message" : null
    - "data" : [ {
          "no" : 장바구니번호,
          "amount" : 상품수량,
          "userId" : null,
          "displayedProductNo" : null,
          "displayedProduct" : {
            "no" : null,
            "code" : "진열상품코드",
            "option" : "진열상품옵션",
            "amount" : 진열상품수량,
            "stockCheck" : "Y" / "N",
            "additionalFee" : 0,
            "productVo" : {
              "no" : 상품번호,
              "code" : "상품코드",
              "name" : null,
              "material" : null,
              "description" : null,
              "detailDescription" : null,
              "supplyPrice" : 0,
              "consumerPrice" : 상품소비자가격,
              "manufacturer" : null,
              "supplier" : null,
              "home" : null,
              "restockCheck" : null,
              "purchaseCount" : null,
              "displayCheck" : null,
              "saleCheck" : null,
              "hits" : null,
              "preferenceScore" : 0,
              "postPriority" : 0,
              "categoryNo" : null
            }
          }
        }]

- **동작코드**

  - CartAPIController.java

    ![ì»¨í¸ë¡¤ë¬_ì¥ë°êµ¬ëëª©ë¡.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC/%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D.PNG?raw=true)

- **TC CODE** 

  - CartControllerTest.java

    ![junit_ì¥ë°êµ¬ëëª©ë¡.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D.PNG?raw=true)

  - 성공결과

    ![junit_ì¥ë°êµ¬ëëª©ë¡_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%AA%A9%EB%A1%9D_%EC%84%B1%EA%B3%B5.PNG?raw=true)

    

    



------

#### 장바구니 삭제 API

- **Request**
  - DELETE
  - PARAMETER
    - cartId = 장바구니아이디
- **Response**
  - 200: 성공
    - "result" : "success"
    - "message" : null
    - "data" : true
- **동작코드**
  - CartAPIController.java

- **TC CODE** 

  - CartControllerTest.java

  - 성공결과

    

------



------

#### 장바구니 수정 API

- **Request**
  - PUT
  - PARAMETER
    - "cartId" : 장바구니 아이디
    - "amount" : 진열상품수량
- **Response**
  - 200: 성공
    - "result" : "success"
    - "message" : null
    - "data" : true
- **동작코드**
  - CartAPIController.java

- **TC CODE** 
  - CartControllerTest.java
  - 성공결과