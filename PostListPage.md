# PostList
----
  Returns json data about PostList.

* **URL**  
  서버주소/post/
* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** 

| 변수명   | 내부 변수명        | 값                     |
|----------|--------------------|------------------------|
| next     |                    | <다음 10개 페이지 url> |
| previous |                    | <이전 10개 페이지 url> |
| results  | id                 | <글 id>                |
|          | content            | <본문>                 |
|          | author             | <유저 id>              |
|          | created\_date      | <작성 시간>            |
|          | modified\_date     | <수정 시간>            |
|          | like\_user\_counts | <좋아요 한 유저 수>    |
|          | comment\_counts    | <댓글 수>              |
|          | distance           | <거리값>               |
|          | img\_thumbnail     | <thumbnail_img url>    |
|          |                    |                        |

예시){
  "next": "http://127.0.0.1:8000/post/?cursor=cD0yMDE2LTEyLTA3KzExJTNBMTglM0EzOS44MTQ0NzklMkIwMCUzQTAw",
  "previous": null,
  "results": [
    {
      "id": 52,
      "content": "끼어드는 글",
      "author": 9,
      "created_date": "2016-12-07T11:22:29.071729Z",
      "modified_date": "2016-12-07T11:22:29.071766Z",
      "like_users_counts": 0,
      "comments_counts": 0,
      "distance": 0,
      "img_thumbnail": null
    },

* **Error Response:**

# hashtags 검색
----

* **URL**  
  서버주소/post/?hashtags__name=\<tag>/

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* 그외의 상황은 List와 동일 합니다.