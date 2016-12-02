# PostEdit
----
  Returns json data about PostDetailAdd

* **URL**  
  서버주소/post/<글 id값>/
* **Method:**

  `PUT` `PATCH`
  
*  **URL Params**

  None

* **Data Params**

  if Method == PUT : `content`, `hashtags`, `background_img` 
  if Method == Patch : `content`, `hashtags`, `background_img` 중 수정할 항목들


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"id" : "<post의 id값>", "content": "<post의 본문>", "like_user_counts": "<이글에 좋아요 한 사람 수>",    "created_date": "<글을 처음 저장한 시간>", "modified_date": "<수정을 했다면 수정 시간>", "author": "<유저의 이메일>", "comment_counts": "<댓글 수>", "comments":{ "contents": "<댓글 내용>","created_date":"<댓글 생성 시간>" }} `
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "erros": "<error message>" }`
    
  * **Code: ** 404 NOT FOUND <br />
  **Content: ** `{ "errors": "<error message>"}`


