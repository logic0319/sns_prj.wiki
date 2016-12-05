# PostEdit
----
  Returns json data about PostDetailAdd

* **URL**  
  서버주소/post/\<post의 id값>/
* **Method:**

  `PUT`
  
*  **URL Params**

  None

* **Data Params**

 `content`, `hashtags` 



* **Success Response:**

  
  * **Code:** 200 <br />
    **Content:**  
 `{"id" : "<post의 id값>", "content": "<post의 본문>, "like_users_counts": "<이글에 좋아요 한 사람 수>", "created_date": "<글을 처음 저장한 시간>", "modified_date": "<수정을 했다면 수정 시간>", "view_counts": "<이글을 본 사람>", "background_img": "<아직 형식 미정>", "hashtags": "[{ "name": "<tag1>"}, { "name": "<tag2>"}, ..]", "author": "<유저의 pk>", "comments":[{ "id" : "<comment의 id값>", "author": "<댓글 작성자의 pk>", "contents": "<댓글 내용>","created_date":"<댓글 생성 시간>" }, ..] } `
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "detail": "Not Found" }`


