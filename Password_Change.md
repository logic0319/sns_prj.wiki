
#Password change
------
  if you logined and want to change password you can use this View. you must include token in your header.
* **URL**

  /member/change_pw/

* **Method:**

  `PATCH` 
  
*  **URL Params**

  None

* **Data Params**

  `password1` `password2`

* **Success Response:**

  * **Code:** 200 OK <br  />
    **Content:**  {"email" : "<email>"}
 
* **Error Response:**

  * **Code:** 400 Bad Request <br />
    **Content:** `{"non_field_errors":[
    "The two password fields didn't match."]}`
