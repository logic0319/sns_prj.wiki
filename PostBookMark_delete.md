# PostLikeView
----
  Returns json data about PostBookMarkView.북마크를 다시 누를 때 북마크를 삭제해주는 View입니다.

* **URL**  
  서버주소/post/\<post의 pk값\>/bookmark/

* **Method:**

  `DELETE`
  
*  **URL Params**

  `None`

* **Data Params**

  `None`

* **Success Response:**

  * **Code:** 204 No Content <br />

* **Error Response:**

 **Code:** 500 INTERNAL_SERVER_ERROR <br />
 **Content: ** `{ "errors": "아직 북마크하지 않은 글입니다." }`
    
