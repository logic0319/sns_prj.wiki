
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

  * **Code:** 200 <br OK />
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

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{"non_field_errors":["Unable to log in with provided credentials"]}`
