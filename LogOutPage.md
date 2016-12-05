
# logout
------
  Returns json data about Logout.

* **URL**

  /member/logout/

* **Method:**

  `POST` 
  
*  **URL Params**

  None

* **Data Params**


* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ "success": "Successfully logged out." }`
 
* **Error Response:**

  * **Code:** 404 Unauthorized <br />
    **Content:** `{ "detail": "Invalid token." }`




