# PostDetailView
----
  Returns json data about DetailView.

* **URL**  
  서버주소/post/\<post의 id값>/

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />

    **Content:**  
| 변수명 	| 값 	|
|-------------------	|--------------------------------------------------------------------------------------------------------------------------------------------	|
| id 	| \<post의 id값\> 	|
| content 	| \<post의 본문\> 	|
| like_users_counts 	| \<글에 좋아요 한 사람 수\> 	|
| created_date 	| \<글을 처음 저장한 시간\> 	|
| modified_date 	| \<글 수정시간\> 	|
| view_counts 	| \<글 조회횟수\> 	|
| background_img 	| \<미정\> 	|
| hashtags 	| [{ "name": "\<tag1\>"}, { "name": "\<tag2\>"}, ..] 	|
| author 	| \<글쓴이 pk\> 	|
| comments 	| [{ "id" : "\<댓글 작성자의 pk\>", "author": "\<댓글 작성자의 pk\>", "contents": "\<댓글 내용\>","created_date":"\<댓글 생성 시간\>" }, ..] 	|
|  	|  	|
|  	|  	|
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "detail": "Not Found" }`
    
