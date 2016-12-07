# CommentDelete
----
  Returns json data about CommentDelete

* **URL**  
  서버주소/post/\<post pk값>/comment/\<comment pk값>
* **Method:**값

  `DELETE`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 204 No content <br/>
    
* **Error Response:**

  * **Code:** 400 Not found <br />
    **Content:** `{ "detail": "찾을 수 없습니다."}`
  
  * **Code:** 401 Unauthorized <br />
    **Content:** `{ "detail": "Invalid token"}`

  

