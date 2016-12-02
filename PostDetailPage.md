# PostDetailView
----
  Returns json data about DetailView.

* **URL**  
  서버주소/post/<post의 id값>/
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**  
 `{"id" : "<post의 id값>", "content": "<post의 본문>, "like_user_counts": "<이글에 좋아요 한 사람 수>","created_date": "<글을 처음 저장한 시간>", "modified_date": "<수정을 했다면 수정 시간>", "background_img": "<아직 형식 미정>", "hashtags": "[형식 미정]", "author": "<유저의 이메일>", "comment_counts": "<댓글 수>", "comments":{ "contents": "<댓글 내용>","created_date":"<댓글 생성 시간>" }} `
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "erros": "<error message>" }`
    
  * **Code: ** 404 NOT FOUND <br />
  **Content: ** `{ "errors": "<error message>"}`


