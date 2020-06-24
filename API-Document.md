## Base URL : http://3.34.77.7

#

<summary>

## Local SignUp API

</summary>

<details markdown="1">

### POST `http://3.34.77.7/api/signup`

### Request
- id, password body에 담아서 요청
```
{
    "id": "mocha",
    "password": "mochapassword"
}
```
    
### Response
- 정상 응답 
   - 상태 코드 : 201 (Created)
   - 회원가입 성공!
```
{
    "status": true
}
```
- 에러 응답
  - 상태 코드 : 409 (Conflict))
  - ID가 중복 될 때
```
{
    "status": false
}
```
</details>

#

<summary>

## Local Login API

</summary>

<details markdown="1">

### POST `http://3.34.77.7/api/login`

### Request
- id, password body에 담아서 요청
```
{
    "id": "mocha",
    "password": "mochapassword"
}
```
    
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
   - 로그인 성공!
```
{
    "status": true,
    "jwtToken": "eyJIUzI1NiI6IkhTMjU2IiwidHlwIjoiSldUIiwiYWxnIjoiSFMyNTYifQ.eyJVU0VSX05BTUUiOiJtb2NoYSJ9.6HdTmbkZnVtMn8UcehXXqgooKnJ19ZYh8DWnvkAwB44"
}
```
- 에러 응답
  - 상태 코드 : 401 (Unauthorized)
  - 없는 ID 이거나, PASSWORD가 틀렸을 때
```
{
    "status": false,
    "jwtToken": ""
}
```
</details>

#

<summary>

## Github OAuth Login

</summary>

<details markdown="1">

### GET `http://3.34.77.7/api/login/github`
### App Scheme : io.issuetracker.app://auth?token={Jwt Token}

</details>

#

<summary>

## Apple OAuth Login

</summary>

<details markdown="1">

### GET `http://3.34.77.7/api/login/apple`
### Apple에 로그인 해서 얻어온 email이나 id값을 바디에 담아 요청

### Request
- id body에 담아서 요청
```
{
    "id": "sedin@naver.com",
    "name": "mocha",
    "token": "blahblah"
}
```

### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
   - 로그인 성공!
```
{
    "status": true,
    "jwtToken": "eyJIUzI1NiI6IkhTMjU2IiwidHlwIjoiSldUIiwiYWxnIjoiSFMyNTYifQ.eyJVU0VSX05BTUUiOiJtb2NoYSJ9.6HdTmbkZnVtMn8UcehXXqgooKnJ19ZYh8DWnvkAwB44"
}
```
</details>

#

<summary>

## 전체 Issue 조회(Login 이후 첫 화면)

</summary>

<details markdown="1">

### GET `http://3.34.77.7/api/issues`

### Request
- None
    
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
  "status": true,
  "issue": [
    {
      "id": 1,
      "title": "Github OAuth2",
      "description": "Github OAuth2 구현 하기",
      "isOpen": true,
      "createdAt": "2020-06-22 18:28:34",
      "milestone": [
        {
          "id": 2,
          "title": "스프린트1"
        }
      ],
      "label": [
        {
          "id": 3,
          "title": "bug",
          "backgroundColor": "#231341"
        },
        {
          "id": 4,
          "title": "feat",
          "backgroundColor": "#212341"
        }
      ]
    },
    {
      "id": 5,
      "title": "Apple OAuth2",
      "description": "Apple OAuth2 구현 하기",
      "isOpen": true,
      "createdAt": "2020-06-22 18:28:34",
      "milestone": [
        {
          "id": 6,
          "title": "스프린트2"
        }
      ],
      "label": [
        {
          "id": 3,
          "title": "bug",
          "backgroundColor": "#231341"
        },
        {
          "id": 4,
          "title": "feat",
          "backgroundColor": "#212341"
        }
      ]
    }
  ]
}
```
- 에러 응답
  - 상태 코드 : 500 (Internal Server Error)
  - 서버가 꺼져있을 때

</details>

#

<summary>

## Issue 생성 요청

</summary>

<details markdown="1">

### POST `http://3.34.77.7/api/issues`

### Request
- Body에 title, description 담아서 요청
> 예시
- POST `http://3.34.77.7/api/issues`
```
{
    "title": "이슈01",
    "description": "이슈내용01"
}
```
    
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
  "status": true
}
```
</details>

#

<summary>

## 특정 Issue 삭제 요청

</summary>

<details markdown="1">

### DELETE `http://3.34.77.7/api/issues/{issueId}`

### Request
- URL에 issueId 담아서 요청
> 예시
- DELETE `http://3.34.77.7/api/issues/2`
    
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
  "status": true
}
```
</details>

#

<summary>

## 특정 Issue OR 선택된 Issue들 Close 요청

</summary>

<details markdown="1">

### PATCH `http://3.34.77.7/api/issues`

### Request
- Body에 issueIdList 배열과 state를 담아서 요청
- issueIdList : 선택한 이슈 ID들을 담는 배열
- state : "open" OR "close" 둘 중 하나 담아서 요청 
> 예시
- PATCH `http://3.34.77.7/api/issues`
```
{
    "issueIdList": [1,2,3],
    "state": "close"
}
```
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
  "status": true
}
```
</details>

#

<summary>

## 특정 Issue 수정 요청

</summary>

<details markdown="1">

### PUT `http://3.34.77.7/api/issues/{issueId}`

### Request
- URL에 issueId 담아서 요청
- 수정 할 데이터 body에 담아 요청
> 예시
- PATCH `http://3.34.77.7/api/issues/2`

```
{
    "title": "이슈제목 바꾼다",
    "description": "이슈 내용 바꾼다"
}
```    
### Response
- 정상 응답 
   - 상태 코드 : 200 (OK)

</details>

#

<summary>

## Issue 상세 보기

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/issues/{issueId}`

### Request
- URL에 issueId 담아서 요청
> 예시
- GET `http://3.34.77.7/api/issues/1`
 
### Response
```
{
    "status": true,
    "id": 1,
    "title": "이슈01",
    "isOpen": true,
    "comment": [
        {
            "id": 1,
            "name": "sejin",
            "imageUrl": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/github.png",
            "content": "이슈내용01",
            "createdAt": "2020-06-24 17:48:01",
            "modifiedAt": "2020-06-24 17:48:01"
        }
    ],
    "milestone": [
        {
            "id": 1,
            "title": "마일스톤 제목"
        }
    ],
    "label": [
        {
            "id": 1,
            "title": "scrum",
            "backgroundColor": "#d4c5f9"
        }
    ],
    "assignee": [
        {
            "id": 1,
            "name": "sejin",
            "imageUrl": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/github.png"
        }
    ]
}

```

- 정상 응답 
   - 상태 코드 : 200 (OK)

</details>

#

<summary>

## Label 생성 요청

</summary>

<details markdown="1"> 

### POST `http://3.34.77.7/api/labels`

### Request
> 예시
- URL에 issueId 담아서 요청
- Body에 title, description, backgroundColor 담아서 요청
- POST `http://3.34.77.7/api/labels`
```
{
    "title": "feature",
    "description": "feature",
    "backgroundColor": "#FF5D5D"
}
```
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Label 전체 목록 요청

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/labels`

### Request
> 예시
- URL에 issueId 담아서 요청
- GET `http://3.34.77.7/api/labels`
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true,
    "label": [
        {
            "id": 1,
            "title": "레이블 수정2",
            "description": "레이블 수정2",
            "backgroundColor": "#FF5D5D"
        },
        {
            "id": 2,
            "title": "feature",
            "description": "feature",
            "backgroundColor": "#FF5D5D"
        }
    ]
}
```

</details>

#

<summary>

## Label 상세 보기 요청

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/labels/{labelId}`

### Request
> 예시
- URL에 issueId, labelId 담아서 요청
- GET `http://3.34.77.7/api/labels/1`
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true,
    "label": {
        "id": 1,
        "title": "레이블 수정2",
        "description": "레이블 수정2",
        "backgroundColor": "#FF5D5D"
    }
}
```

</details>

#

<summary>

## Label 수정 요청

</summary>

<details markdown="1"> 

### PUT `http://3.34.77.7/api/labels/{labelId}`

### Request
> 예시
- URL에 issueId, labelId 담아서 요청
- Body에 title, description, backgroundColor 담아서 요청
- PUT `http://3.34.77.7/api/issues/1/labels/1`
```
{
    "title": "레이블 수정2",
    "description": "레이블 수정2",
    "backgroundColor": "#FF5D5D"
}
``` 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Label 삭제 요청

</summary>

<details markdown="1"> 

### DELETE `http://3.34.77.7/api/labels/{labelId}`

### Request
> 예시
- URL에 issueId, labelId 담아서 요청
- DELETE `http://3.34.77.7/api/issues/1/labels/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Label 부착 요청

</summary>

<details markdown="1"> 

### PATCH `http://3.34.77.7/api/issues/{issueId}/labels/{labelId}`

### Request
> 예시
- URL에 issueId, labelId 담아서 요청
- PATCH `http://3.34.77.7/api/issues/1/labels/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Milestone 생성 요청

</summary>

<details markdown="1"> 

### POST `http://3.34.77.7/api/milestones`

### Request
> 예시
- URL에 issueId 담아서 요청
- Body에 title, dueDate, description 담아서 요청
- POST `http://3.34.77.7/api/milestones`
```
{
    "title": "1번 이슈에 마일스톤 제목2",
    "dueDate": "2020-06-25",
    "description": "1번 이슈에 마일스톤 내용2"
}
```
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Milestone 전체 목록 요청

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/milestones`

### Request
> 예시
- URL에 issueId 담아서 요청
- GET `http://3.34.77.7/api/milestones`
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true,
    "milestone": [
        {
            "id": 1,
            "title": "1번 이슈에 마일스톤 제목1",
            "description": "1번 이슈에 마일스톤 내용1",
            "dueDate": "2020-06-25",
            "progress": 0,
            "openedIssueCount": 0,
            "closedIssueCount": 0
        },
        {
            "id": 2,
            "title": "1번 이슈에 마일스톤 제목2",
            "description": "1번 이슈에 마일스톤 내용2",
            "dueDate": "2020-06-25",
            "progress": 0,
            "openedIssueCount": 0,
            "closedIssueCount": 0
        }
    ]
}
```

</details>

#

<summary>

## Milestone 상세 보기 요청

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/milestones/{milestoneId}`

### Request
> 예시
- URL에 issueId, milestoneId 담아서 요청
- GET `http://3.34.77.7/api/milestones/1`
 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true,
    "milestone": {
        "id": 1,
        "title": "1번 이슈에 마일스톤 제목1",
        "dueDate": "2020-06-25",
        "description": "1번 이슈에 마일스톤 내용1"
    }
}
```

</details>

#

<summary>

## Milestone 수정 요청

</summary>

<details markdown="1"> 

### PUT `http://3.34.77.7/api/milestones/{milestoneId}`

### Request
> 예시
- URL에 issueId, milestoneId 담아서 요청
- Body에 title, dueDate, description 담아서 요청
- PUT `http://3.34.77.7/api/milestones/1`
```
{
    "title": "1번 이슈에 마일스톤 제목2",
    "dueDate": "2020-06-25",
    "description": "1번 이슈에 마일스톤 내용2"
}
``` 
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Milestone 삭제 요청

</summary>

<details markdown="1"> 

### DELETE `http://3.34.77.7/api/milestones/{milestoneId}`

### Request
> 예시
- URL에 issueId, milestoneId 담아서 요청
- DELETE `http://3.34.77.7/api/issues/1/milestones/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Milestone 부착 요청

</summary>

<details markdown="1"> 

### PATCH `http://3.34.77.7/api/issues/{issueId}/milestones/{milestoneId}`

### Request
> 예시
- URL에 issueId, milestoneId 담아서 요청
- PATCH `http://3.34.77.7/api/issues/1/milestones/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Assignee 전체 목록 요청

</summary>

<details markdown="1"> 

### GET `http://3.34.77.7/api/assignees`

### Request
> 예시
- GET `http://3.34.77.7/api/assignees`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true,
    "assignee": [
        {
            "id": 1,
            "name": "sedin",
            "imageUrl": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/github.png"
        },
        {
            "id": 2,
            "name": "mocha",
            "imageUrl": "https://codesquad-mocha.s3.ap-northeast-2.amazonaws.com/apple.png"
        }
    ]
}
```

</details>

#

<summary>

## Assignee 부착 요청

</summary>

<details markdown="1"> 

### PATCH `http://3.34.77.7/api/issues/{issueId}/assignees/{assigneeId}`

### Request
> 예시
- URL에 issueId, assigneeId 담아서 요청
- PATCH `http://3.34.77.7/api/issues/1/assignees/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Comment 생성 요청

</summary>

<details markdown="1"> 

### POST `http://3.34.77.7/api/issues/{issueId}/comments`

### Request
> 예시
- URL에 issueId 담아서 요청
- Body에 content 담아서 요청
- POST `http://3.34.77.7/api/issues/1/comments`
```
{
    "content": "댓글 달기 요청"
}
```
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Commnet 수정 요청

</summary>

<details markdown="1"> 

### PUT `http://3.34.77.7/api/comments/{commentId}`

### Request
> 예시
- URL에 commentId 담아서 요청
- Body에 content 담아서 요청
- PUT `http://3.34.77.7/api/comments/1`
```
{
    "content": "댓글 수정 요청"
}
```
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>

#

<summary>

## Comment 삭제 요청

</summary>

<details markdown="1"> 

### DELETE `http://3.34.77.7/api/comments/{commentId}`

### Request
> 예시
- URL에 commentId 담아서 요청
- DELETE `http://3.34.77.7/api/comments/1`
### Response
> 예시
- 정상 응답 
   - 상태 코드 : 200 (OK)
```
{
    "status": true
}
```

</details>