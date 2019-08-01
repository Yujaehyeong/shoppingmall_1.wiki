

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

  

  - CartVo.java

  ```java
  public class CartVo {
  
  	private Long no;
  	private int amount;
  	private String userId;
  	private Long displayedProductNo;
  	private DisplayedProductVo displayedProduct;
  	
  	// set, get, toString 메소드 편의상 생략 (실제코드에는 있음)
  }
  ```

  

- **TC CODE** 

  - CartControllerTest.java

    ![junit_ì¥ë°êµ¬ëë´ê¸°.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0.PNG?raw=true)

  - 성공결과

    ![junit_ì¥ë°êµ¬ëë´ê¸°_ì±ê³µ.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0_%EC%84%B1%EA%B3%B5.PNG?raw=true)

  - 실패결과(장바구니 담기 실패)

    ![junit_ì¥ë°êµ¬ëë´ê¸°_ì¤í¨.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/3week/junit/junit_%EC%9E%A5%EB%B0%94%EA%B5%AC%EB%8B%88%EB%8B%B4%EA%B8%B0_%EC%8B%A4%ED%8C%A8.PNG?raw=true)



#### 설계방식 및 이슈리스트

 

​                           

```markdown
- 장바구니 담기를 할때 API 서버로 장바구니 객체인 CartVo인데 이때 userId에 넘어오는 값은 회원일때는 Session에 저장된 회원의 아이디이다.

- 비회원일 경우, Frontend-Server에서 중복되지 않는 key를 생성하여 cookieId로 지정해주고 장바구니 담기 요청이 왔을때 해당 cookieId를 userId로 사용하도록 설계하였다.

- 실질적으로라면 장바구니 담기를 할때는 DisplayedProductVo가 필요가 없다. 장바구니목록을 찾아올때만 필요한 Vo지만 일일히 상황에 맞춰서 DTO를 생성하기에는 시간이 부족하다고 판단되어 하나의 Vo안에 만들어 사용하였다.
```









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



#### 설계방식 및 이슈리스트

| ![ì§ì´ìííì´ë¸_ì .PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/5week/%EC%A7%84%EC%97%B4%EC%83%81%ED%92%88%ED%85%8C%EC%9D%B4%EB%B8%94_%EC%A0%84.PNG?raw=true) | ![ì§ì´ìííì´ë¸_í.PNG](https://github.com/Yujaehyeong/shoppingmall_1/blob/master/5week/%EC%A7%84%EC%97%B4%EC%83%81%ED%92%88%ED%85%8C%EC%9D%B4%EB%B8%94_%ED%9B%84.PNG?raw=true) |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
|                     진열상품 TABLE - 전                      |                     진열상품 TABLE - 후                      |

​                             

```markdown
- 장바구니 목록을 불러올때 장바구니 - 진열상품 - 상품 - 이미지 순으로 엮여있는 테이블들을 join하여 불러오는 것이 비효율적이라 판단되었다. 그래서 장바구니 목록에서 필요한 데이터인 상품 테이블의 상품명, 상품_이미지 테이블의 대표이미지 경로를 진열상품 테이블에 추가하여 장바구니 - 진열상품 만 join하도록 하였다.

- 이 기능도 장바구니 담기를 할때 API 서버로 userID가 같이 넘어오는데, 회원일때는 Session에 저장된 회원의 아이디이고 비회원일 경우, Frontend-Server에서 중복되지 않는 key를 생성하여 cookieId로 지정해주고 해당값을 userId로 사용한다.
```





------

#### 장바구니 삭제 API(추가구현예정 or 취소)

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

#### 장바구니 수정 API(추가구현예정 or 취소)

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