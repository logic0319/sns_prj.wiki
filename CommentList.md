# CommentList
----
  Returns json data about CommentList

* **URL**  
  서버주소/post/\<post pk값>/comment/
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br/>
    **Content:** 

| 외부 변수 | 내부 변수    | 값                    |
|-----------|--------------|-----------------------|
| next      |              | \<다음 10개 comment\> |
| previous  |              | \<이전 10개 comment\> |
| results   | id           | \<comment id\>        |
|           | post         | \<post id\>           |
|           | content      | \<content 내용\>      |
|           | author       | \<comment 저자 id\>   |
|           | created_date | \<생성 날짜\>         |

* **Error Response:**

  * **Code:** 400 BAD Request <br />
    **Content:** `{ ["content": "This field is required."] }`
  
  * **Code:** 401 Unauthorized <br />
    **Content:** `{ "detail": "Invalid token"}`

  

