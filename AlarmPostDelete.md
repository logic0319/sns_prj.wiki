# AlarmPostDelete
----
  해당 포스트의 pk에 해당하는 알람을 모두 지웁니다.

* **URL**  
  서버주소/memeber/alarm/post/<포스트 id>/delete/

* **Method:**
  `DELETE`
  
*  **URL Params**

    `None`

* **Data Params**  

    `None`

* **Success Response:**

 * **Code:** 204 <br />
 * **Content:** No Content
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
  * **Content:** `{ "detail": "Not Found" }`
    
    

