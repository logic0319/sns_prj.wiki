
#login
------
  Returns json data about login.

* **URL**

  /member/login/

* **Method:**

  `POST` 
  
*  **URL Params**

  None

* **Data Params**

  `email` `password`

* **Success Response:**

  * **Code:** 200 OK <br  />
    **Content:** 

| 변수명 | 값 |
|-------------|----------------|
| key | \<token 값\> |
| user | \<user_pk\> |
| user\_email | \<useremail\> |
| user_gender | \<usergender\> |
| user_age | \<user_age\> |
|  |  |
 
* **Error Response:**

  * **Code:** 400 Bad Request <br />
    **Content:** `{"non_field_errors":["Unable to log in with provided credentials"]}`
