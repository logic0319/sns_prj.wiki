# UserUpdate
----
  Returns json data about User's detail update.

* **URL**  
  서버주소/member/update/\<user_pk\>/
* **Method:**

  `PUT` `PATCH`
  
*  **URL Params**

  None

* **Data Params**

다음 중 택 1일경우 PATCH로 접근해주세요 `gender`, `age`, `latitude`, `hardness` `registration_id`
모두 선택일 경우 PUT으로 접근해주세요.

| params   | 입력 형식  |
|-----------------|------------|
| gender          | M or F     |
| age             | 1993-07-14 |
| latitude        | 0.1004     |
| hardness        | 0.0003     |
| registration_id | FCM 기기 등록 값 | 


* **Success Response:**

  
  * **Code:** 200 OK <br />
    **Content:**  
 
| 변수     | 출력 값         |
|----------|-----------------|
| email    | yunsu@naver.com |
| gender   | M or F          |
| age      | 1993-07-14      |
| latitude | 0.1004          |
| hardness | 0.0003          |

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "detail": "찾을 수 없습니다." }`

  * **Code:** 405 Method Not Allowed <br />
    **Content: ** `{ "detail": "Method~는 허용되지 않습니다." }`

  * **Code:** 401 Unauthorized <br />
    **Content: ** `{ "errors": "현재 유저와 수정 요청된 유저가 다릅니다. etc " }`






