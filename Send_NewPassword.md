
#Send_new password
------
  When Someone cannot remember Password, this View gives temporal New password by email. 

* **URL**

  /member/send_pw/\<email\>/

* **Method:**

  `GET` 
  
*  **URL Params**

  \<email\> for instance \<yunsu@naver.com\>

* **Data Params**

  `None`
 
* **Success Response:**

  * **Code:** 200 OK <br  />  
    **Content:**  {"success":"성공했습니다"}
 
* **Error Response:**

  * **Code:** 404 Not Found <br />
    **Content:** `{"detail":"입력하신 이메일은 존재하지 않습니다."}`
