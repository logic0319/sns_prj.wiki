# PostList
----
  Returns json data about PostList.

* **URL**  
  서버주소/post/
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** 

| 변수명   | 내부 변수명        | 값                     |
|----------|--------------------|------------------------|
| next     |                    | <다음 10개 페이지 url> |
| previous |                    | <이전 10개 페이지 url> |
| results  | id                 | <글 id>                |
|          | content            | <본문>                 |
|          | author             | <유저 id>              |
|          | created\_date      | <작성 시간>            |
|          | modified\_date     | <수정 시간>            |
|          | like\_user\_counts | <좋아요 한 유저 수>    |
|          | comment\_counts    | <댓글 수>              |
|          | distance           | <거리값>               |
|          | img\_thumbnail     | <thumbnail_img url>    |
|          |                    |                        |


* **Error Response:**

# hashtags 검색
----

* **URL**  
  서버주소/post/?hashtags__name=\<tag>/

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* 그외의 상황은 List와 동일 합니다.