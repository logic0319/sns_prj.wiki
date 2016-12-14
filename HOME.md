#API_TUTORIAL

### 설명서 
#### 이 API 설명 문서는 다른 스쿨의 API 이해를 돕기위해 만들었습니다. 읽으시면서 이해가 안가시는 부분은 알려주세요.  
#### 기본적으로 로그인 이후의 API에 접근하는 모든 시도에는 **Headers**에 `{ "Authorization": "Token <token값>" }`를 포함시켜야 합니다.
#### API 문서내에 있는 <>은 서로의 입력 혹은 출력값을 나타내는 기호입니다. 실제로 입력할 때는 빼고 입력하셔야 합니다.
#### 글과 유저에는 기본적으로 데이터베이스에 저장되면 지워지기전까지 불변하는 고유한 숫자를 부여받습니다. 그 값을 id 라고 부르는데 pk도 id와 같은 것이라고 생각하셔도 무방합니다. 
#### 아직 형식이 정해지지 않은 부분은 미정이라고 명시해 두었으며, 뷰를 완성하기 전이기 때문에 변화가 있을 수 있습니다. 양해 부탁드려요. 
#### Done은 API 서버에 올라간 기능을 말합니다. Doing은 API 문서 설계를 하고 있는 문서들입니다. 


## 다음 작업 사항
### 에러 내용 메시지는 현재 key값이 errors와 detail이 혼용되고 있는데 detail로 다음 버전에서 통일할 예정입니다.

##1.0 User
- 1.1 [Signup](https://github.com/YongPilMoon/sns_prj/wiki/SignUpPage)
- 1.2 [Login](https://github.com/YongPilMoon/sns_prj/wiki/Login)
- 1.3 [Logout](https://github.com/YongPilMoon/sns_prj/wiki/LogOutPage)
- 1.4 [UserUpdate](https://github.com/YongPilMoon/sns_prj/wiki/UserUpdate)
- 1.5 [UserProfile](https://github.com/YongPilMoon/sns_prj/wiki/UserProfile)
- 1.6 [PasswordSendByEmail](###1.6 PasswordFind)
- 1.7 [PasswordChange](https://github.com/YongPilMoon/sns_prj/wiki/Password_Change)
- 1.8 [AlarmList](https://github.com/YongPilMoon/sns_prj/wiki/AlarmList)
 - 1.8.1 [AlarmDelete](https://github.com/YongPilMoon/sns_prj/wiki/AlarmDelete)
 - 1.8.2 [PostAlarmDelete](https://github.com/YongPilMoon/sns_prj/wiki/AlarmPostDelete)

##2.0 Post
- 2.1.0 [PostListBasic](https://github.com/YongPilMoon/sns_prj/wiki/PostListPage)
 - 2.1.1 [PostlistAroundme](https://github.com/YongPilMoon/sns_prj/wiki/Postlist_aroundme)
 - 2.1.2 [PostListMylist](https://github.com/YongPilMoon/sns_prj/wiki/MyPostsPage)
 - 2.1.3 [PostListHashtag](https://github.com/YongPilMoon/sns_prj/wiki/HashTagSearch)
 - 2.1.4 [PostListBookmarks](https://github.com/YongPilMoon/sns_prj/wiki/Postlist_bookmark)
- 2.2 [PostDetail](https://github.com/YongPilMoon/sns_prj/wiki/PostDetailPage)
- 2.3 [PostAdd](https://github.com/YongPilMoon/sns_prj/wiki/PostAddPage)
- 2.4 [PostDelete](https://github.com/YongPilMoon/sns_prj/wiki/PostDeletePage)
- 2.5 [PostLike](https://github.com/YongPilMoon/sns_prj/wiki/PostLike)
 - 2.5.1 [PostLikeDelete](https://github.com/YongPilMoon/sns_prj/wiki/PostLike_delete)
- 2.6 [PostBookMark](https://github.com/YongPilMoon/sns_prj/wiki/PostBookMark)
 - 2.6.1 [PostBookMarkDelete](https://github.com/YongPilMoon/sns_prj/wiki/PostBookMark_delete)


##3.0 Comment
- 3.1 [CommentAdd](https://github.com/YongPilMoon/sns_prj/wiki/CommentAdd)
- 3.2 [CommentList](https://github.com/YongPilMoon/sns_prj/wiki/CommentList)
- 3.3 [CommentDelete](https://github.com/YongPilMoon/sns_prj/wiki/CommentDelete)

##4.0 HashTag
- 4.1 [HashTagList](https://github.com/YongPilMoon/sns_prj/wiki/HashTagsList)

## API ERROR CODE 처리
에러코드는 header에 담겨 반환 됩니다.  
- 200 성공
- 201 CREATE 성공(ex: post add, sign up)
- 204 DELEDE 성공
- 400 Bad Request - field validation 실패시
- 401 Unauthorized - API 인증,인가 실패
- 404 Not found ? 해당 리소스가 없음
- 500 Internal Server Error - 그외 에러(중복)
