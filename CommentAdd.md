# CommentAdd
----
  Returns json data about CommentAdd

* **URL**  
  서버주소/post/\<post pk값>/comment/
* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**

  `content`

* **Success Response:**

  * **Code:** 201 Created <br/>
    **Content:** `{ "id": "<comment의 id값>", "post": "<post의 id값>", "content": "<댓글 내용>",  "author": "<유저 pk>", "created_date": "<댓글 생성 날짜>" }`
 
* **Error Response:**

  * **Code:** 400 BAD Request <br />
    **Content:** `{ ["content": "This field is required."] }`
  
  * **Code:** 400 Not found <br />
    **Content:** `{ "post": "Invalid pk \"3\" - object does not exist."}`
  
  * **Code:** 401 Unauthorized <br />
    **Content:** `{ "detail": "Invalid token"}`

  

