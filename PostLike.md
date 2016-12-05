# PostLikeView
----
  Returns json data about PostLikeView. 좋아요를 생성하는 view.


* **URL**  
  서버주소/post/\<post의 pk값\>/like/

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
| like_user 	| \<user_pk\> 	|
| post 	| \<post_pk\> 	|
* **Error Response:**

 **Code:** 500 INTERNAL_SERVER_ERROR <br />
 **Content: ** `{ "errors": "이미 좋아요한 글입니다" }`
    
