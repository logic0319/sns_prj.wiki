# Posts_aroundme
----
  Returns json data about Postlist_aroundme

* **URL**  
  서버주소/post/nearlist/
* **Method:**

  `get`
  
*  **URL Params**

  None

* **Data Params**


* **Success Response:**

  
  * **Code:** 200 OK <br />
    **Content:**  


| 바깥 변수        | 내부 변수         | 출력 값                  |
|------------------|-------------------|--------------------------|
| next             |                   | 다음 page url주소        |
| previous         |                   | 이전 page url주소        |
| 만약 글이 없다면 | 이부분 위까지만   | 나옵니다.                |
| results          | id                | post_id                  |
|                  | content           | 글 내용                  |
|                  | author            | writing_user_id          |
|                  | created_date      | 작성 시간                |
|                  | modified_date     | 수정시간                 |
|                  | like_users_counts | 이글에 좋아요 한 사람 수 |
|                  | comments_counts   | 댓글 수                  |
|                  | distance          | 나와의 거리              |
|                  | img_thumbnail     | 이미지 썸네일 url        |

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "errors": "사용자의 위치정보가 없습니다." }`

  * **Code:** 405 Method Not Allowed <br />
    **Content: ** `{ "detail": "메소드는 허용되지 않습니다." }`


