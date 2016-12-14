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
    **Content:** 
|                          |                                       |
|--------------------------|---------------------------------------|
| key                      | \<토큰\>                              |
| user                     | \<유저고유pk\>                    |
| email                    | \<yunsu@naver.com\>                   |
| gender                   | \<M or F\>                            |
| age                      | \<1993-07-14\>                        |
| latitude                 | \<0.00300\>                           |
| hardness                 | \<0.00021\>                           |
| registration_id          | \<FCM 기기 고유값\> |
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content: ** `{ "non_field_errors": [ "The two password fields didn't match." ] }`
    
  * **Code: ** 404 NOT FOUND <br />
  **Content: ** `{ "email": ["Enter a valid email address."]}`

