# UserProfile
----
  Return UserProfile.
* **URL**  

  서버주소/post/userprofile/
  
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** 

| email                    | \<email\>                                                              |
|--------------------------|------------------------------------------------------------------------|
| gender                   | \<gender\>                                                             |
| age                      | \<birthday\>                                                           |
| latitude                 | \<위도값 (float)\>                                                     |
| hardness                 | \<경도값 (float)\>                                                     |
| my_post_counts           | \<내가 쓴 글 개수\>                                                    |
| my_bookmark_counts       | \<내가 북마크한 글 개수\>                                              |
| received_like_counts     | \<내 글이 받은 좋아요 총 개수\>                                        |
| my_post_commented_counts | \<내 글에 달린 총 댓글 개수\>                                          |
| my_recent_posts          | \<\[나의 최근 10개의 글 내용, 해당 글의 pk값\]\>                       |
| my_bookmark_posts        | \<\[나의 최근 10개의 북마크 내용, 해당 글의 pk\]\>                     |
| my_recent_comments       | \<\[나의 최근 10개의 댓글 내용, 해당 댓글의id, 댓글이 달린 글의 pk\]\> |
|                          |                                                       

* **Error Response:**

  * **Code:** 401 Unauthorized <br />
    **Content: ** `{ "detail": "Invalid token" }`
    



