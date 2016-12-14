# signup
----
  Returns json data about Signup.

* **URL**

  /member/signup/

* **Method:**

  `POST` 
  
*  **URL Params**

  None

* **Data Params**

  필수 : `email` `password1` `password2` | 선택 : `age` `gender` `latitude`, `hardness`, `registration_id`
* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ "key":"<token 값>",   
    "user":"<user_pk>","user_email":"<useremail>",  
    "user_gender":"<M or F>",  
    "user_age":"<1993-07-14>",   
    "registration_id":"akjdskfjalsdjfwqerj",  
}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "non_field_errors": [ "The two password fields didn't match." ] }`
    
  * **Code: ** 404 NOT FOUND <br />
  **Content: ** `{ "email": ["Enter a valid email address."]}`

