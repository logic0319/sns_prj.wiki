
#AlarmList
------
  현재 유저에게 도착한 알람 리스트를 json 데이터로 반환 합니다.(내글에 댓글이 추가될 때마다 알람을 보내줍니다.) 

* **URL**

  /member/alarm/

* **Method:**

  `GET` 
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br/>
  * **Content** 

     | 변수명 | 값 |
     |-------------|----------------|
     | pk | \<alarm_pk\> |
     | post | \<post_pk\> |
     | comment_author | \<user_pk\> |
     | get_content | \<post_title\> |

* **Error Response:**

  * **Code:** 401 Unauthorized <br />
    **Content:** `{"detail": "자격 인증데이터(authentication credentials)가 제공되지 않았습니다."}`
