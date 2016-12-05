# MyPosts
----
  Returns json data about MyPosts
* **URL**  

  서버주소/post/my/
  
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** 

| 변수명 | 값 |
|--------------------|----------------------------|
| id | \<post의 id값\> |
| content | \<post의 본문\> |
| like\_user\_counts | \<글에 좋아요 한 사람 수\> |
| created\_date | \<글을 처음 저장한 시간\> |
| modified\_date | \<수정 시간\> |
| author | \<유저의 이메일\> |
| comment\_counts | \<댓글 수\> |
|  |  |
|  |  |

* **Error Response:**

  * **Code:** 401 Unauthorized <br />
    **Content: ** `{ "detail": "Invalid token" }`
    



