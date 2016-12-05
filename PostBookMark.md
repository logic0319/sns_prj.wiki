# PostLikeView
----
  Returns json data about PostBookMark. 북마크를 생성하는 view.


* **URL**  
  서버주소/post/\<post의 pk값\>/bookmark/

* **Method:**

  `POST`
  
*  **URL Params**

  `None`

* **Data Params**

  `None`

* **Success Response:**

  * **Code:** 201 Created <br />

| 변수명 	| 값 	|
|:---------:	|:---------:	|
| bookmark_user 	| \<user_pk\> 	|
| post 	| \<post_pk\> 	|
* **Error Response:**

 **Code:** 500 INTERNAL_SERVER_ERROR <br />
 **Content: ** `{ "errors": "이미 북마크한 글입니다" }`
    
