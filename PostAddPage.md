# PostAdd
----
  Returns json data about PostDetailAdd

* **URL**  
  서버주소/post/add/
* **Method:**

  `POST`
  
*  **URL Params**

  None

* **Data Params**

  `content`, `hashtags`, `img`

* 이미지를 넣지 않으면 랜덤으로 default이미지 중 한장이 반환 됩니다.

* **Success Response:**

  * **Code:** 201 Created <br/>
    **Content:** `{ "id": "<post의 id값>", "content": "<post의 본문>", "created_date": "<글을 처음 저장한 시간>",  "author": "<유저 pk>", "hashtags": "[{ "name": "<tag1>"}, { "name": "<tag2>"}, ..]", "img": "<이미지 url>", "img_thumbnail": "<썸네일 이미지 url>" }`
 
* **Error Response:**

  * **Code:** 400 BAD Request <br />
    **Content:** `{ ["content": "This field is required."] }`
    
  * **Code:** 401 Unauthorized <br />
    **Content:** `{ "detail": "Invalid token"}`


