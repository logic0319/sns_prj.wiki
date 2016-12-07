# MyPosts
----
  Returns json data about MyPosts
* **URL**  

  서버주소/post/mylist/
  
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{"id" : "<post의 id값>", "content": "<post의 본문>, "like_user_counts": "<이글에 좋아요 한 사람 수>",created_date": "<글을 처음 저장한 시간>", modified_date": "<수정을 했다면 수정 시간>", "author": "<유저의 pk>" "comment_counts": "<댓글 수>", "distance": "<글쓴 유저와 접속한 유저의 거리>", "img_thumbnail": "<썸 네일 이미지 url>" }, .. ]`

* **Error Response:**

  * **Code:** 401 Unauthorized <br />
    **Content: ** `{ "detail": "Invalid token" }`
    



