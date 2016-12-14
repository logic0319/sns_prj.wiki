# HashtagList
----
  Returns json data about all existing Hashtag names and related_posts_number

* **URL**  
  서버주소/post/hashtags/

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK<br />

    **Content:**  


| 변수명             | 값                  |
|--------------------|---------------------|
| name               | \<hashtagname\>     |
| related_posts_counts | \<해시태그에 연관된 글 개수\>|


* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "detail": "Not Found" }`
    
