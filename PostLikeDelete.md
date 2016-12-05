# PostLikeView
----
  Returns json data about PostLikeView. 좋아요를 다시 누를 때 좋아요를 삭제해주는 View입니다.

* **URL**  
  서버주소/post/\<post의 pk값\>/like/

* **Method:**

  `DELETE`
  
*  **URL Params**

  `None`

* **Data Params**

  `None`

* **Success Response:**

  * **Code:** 201 Created <br />
  `None`

* **Error Response:**

 **Code:** 500 INTERNAL_SERVER_ERROR <br />
 **Content: ** `{ "errors": "이미 좋아요한 글입니다" }`
    
