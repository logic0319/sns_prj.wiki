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


| 변수명             | 값                  |
|--------------------|---------------------|
| id                 | <글 id>             |
| content            | <본문>              |
| author             | <유저 id>           |
| created\_date      | <작성 시간>         |
| modified\_date     | <수정 시간>         |
| view\_counts       | <조회수>            |
| like\_user\_counts | <좋아요 한 유저 수> |
| distance           | <거리값>            |
| is_bookmarked      | <북마크 했나요>     |
| is_like            | <좋아요 했나요>     |
| comment\_counts    | <댓글 수>           |
| hashtags           | <해쉬태그들>        |
| img                | <img url주소>       |
|                    |                     |

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "detail": "Not Found" }`
    
