### 목차

- [Task](#Task)
  - [Task 목록 조회](#Task-목록-조회)
  - [Task 생성](#Task-생성)
  - [Task 수정](#Task-수정)
  - [Task 삭제](#Task-삭제)

# Task

## Task 목록 조회

### Request Path

```
/tasks
```

### Request Field

```swift
GET /tasks HTTP/1.1
Host: camp-project-manager-4.herokuapp.com
```

### Response Field

> 조회 성공

```swift
HTTP/1.1 200 OK
Content-Type: application/json
```

**task**

| field              | type   | description             |
| ------------------ | ------ | ----------------------- |
| id                 | Number |                         |
| title              | String | 50자 제한               |
| deadline           | Number | UNIX Timestamp          |
| contents           | String | 1000자 제한             |
| state              | String | "todo", "doing", "done" |
| last_modified_date | Number | UNIX Timestamp          |

**mock JSON data**

```json
[
  {
    "id": 1,
    "title": "바비 괴롭히기",
    "deadline": 1624926038,
    "contents": "오늘은 또 바비를 어떻게 괴롭힐까... 생각만 해도 너무 좋다.",
    "state": "DONE",
    "last_modified_date": 1624925038
  },
  {
    "id": 2,
    "title": "치즈버거 먹기",
    "deadline": 1626346800,
    "contents": "치즈버거 중에 어떤 치즈버거가 맜있나? 맥도날드? 롯데리아? 버거컹?",
    "state": "DOING",
    "last_modified_date": 1626345800
  },
  {
    "id": 3,
    "title": "탈주하기",
    "deadline": 1626426000,
    "contents": "어디로 탈주 할 까 나는 매일매일 다른 부트캠프를 알아보지.... - kio",
    "state": "TODO",
    "last_modified_date": 1626345800
  },
  {
    "id": 4,
    "title": "수킴이랑 밤에 통화하기",
    "deadline": 1626516000,
    "contents": "역시 오늘도 수킴이랑 영상 통화는 즐거움 기대된다. - 바비",
    "state": "TODO",
    "last_modified_date": 1626345800
  },
  {
    "id": 5,
    "title": "TIL 작성하기",
    "deadline": 1625043600,
    "contents": "오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을 공부했지?? 오늘은 대체 무엇을",
    "state": "TODO",
    "last_modified_date": 1626345800
  },
  {
    "id": 6,
    "title": "프로젝트 회고 작성",
    "deadline": 1626426010,
    "contents": "지옥의 트리플 회고..",
    "state": "TODO",
    "last_modified_date": 1626345800
  }
]
```

## Task 생성

### Request Path

```
/tasks
```

### Request Field

```swift
POST /tasks HTTP/1.1
Host: camp-project-manager-4.herokuapp.com
Content-Type: application/json
```

**task**

| field    | type   | description    |
| -------- | ------ | -------------- |
| title    | String | 50자 제한      |
| deadline | Number | UNIX Timestamp |
| contents | String | 1000자 제한    |

### Response Field

> 생성 성공

```swift
HTTP/1.1 201 CREATED
Content-Type: application/json
```

**task**

| field              | type   | description             |
| ------------------ | ------ | ----------------------- |
| id                 | Number |                         |
| title              | String | 50자 제한               |
| deadline           | Number | UNIX Timestamp          |
| contents           | String | 1000자 제한             |
| state              | String | "todo", "doing", "done" |
| last_modified_date | Number | UNIX Timestamp          |

**mock JSON data**

```json
{
  "id": 6,
  "title": "프로젝트 회고 작성",
  "deadline": 1626426010,
  "contents": "지옥의 트리플 회고..",
  "state": "TODO",
  "last_modified_date": 1626345800
}
```

> 생성 실패

```swift
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

**error**

| field     | type   | description |
| --------- | ------ | ----------- |
| errorCode | Number |             |
| message   | String |             |

**mock JSON data**

- Header에 Content-Type을 잘못 지정했을 때

  ```json
  {
    "errorCode": 1,
    "message": "Content-Type of request header must be application/json"
  }
  ```

- json 디코딩을 실패 했을 때

  ```json
  {
    "errorCode": 2,
    "message": "Body of request must be json format."
  }
  ```

- `title` 글자 수 제한(50자) 초과

  ```json
  {
    "errorCode": 3,
    "message": "Task title must be under 50 character"
  }
  ```

- `deadline` UNIX Timestamp 형식이 아닐 때

  ```json
  {
    "errorCode": 4,
    "message": "Task deadline must be UNIX-Timestamp type"
  }
  ```

- `contents` 글자 수 제한(1000자) 초과

  ```json
  {
    "errorCode": 5,
    "message": "Task contents must be under 1000 character"
  }
  ```

## Task 수정

### Request Path

```
/tasks/:id
```

### Request Field

```swift
PATCH /tasks/:id HTTP/1.1
Host: camp-project-manager-4.herokuapp.com
Content-Type: application/json
```

**task**

| field    | type              | description             |
| -------- | ----------------- | ----------------------- |
| title    | String (optional) | 50자 제한               |
| deadline | Number (optional) | UNIX Timestamp          |
| contents | String (optional) | 1000자 제한             |
| state    | String (optional) | "todo", "doing", "done" |

### Response Field

> 수정(이동) 성공

```swift
HTTP/1.1 200 OK
Content-Type: application/json
```

**task**

| field              | type   | description             |
| ------------------ | ------ | ----------------------- |
| id                 | Number |                         |
| title              | String | 50자 제한               |
| deadline           | Number | UNIX Timestamp          |
| contents           | String | 1000자 제한             |
| state              | String | "todo", "doing", "done" |
| last_modified_date | Number | UNIX Timestamp          |

**mock JSON data**

```json
{
  "id": 6,
  "title": "프로젝트 회고 작성",
  "deadline": 1626426010,
  "contents": "지옥의 트리플 회고..",
  "state": "TODO",
  "last_modified_date": 1626345800
}
```

> 수정(이동) 실패

```swift
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

**error**

| field     | type   | description |
| --------- | ------ | ----------- |
| errorCode | Number |             |
| message   | String |             |

**mock JSON data**

- Header에 Content-Type을 잘못 지정했을 때

  ```json
  {
    "errorCode": 1,
    "message": "Content-Type of request header must be application/json"
  }
  ```

- json 디코딩을 실패 했을 때

  ```json
  {
    "errorCode": 2,
    "message": "Body of request must be json format."
  }
  ```

- `title` 글자 수 제한(50자) 초과

  ```json
  {
    "errorCode": 3,
    "message": "Task title must be under 50 character"
  }
  ```

- `deadline` UNIX Timestamp 형식이 아닐 때

  ```json
  {
    "errorCode": 4,
    "message": "Task deadline must be UNIX-Timestamp type"
  }
  ```

- `contents` 글자 수 제한(1000자) 초과

  ```json
  {
    "errorCode": 5,
    "message": "Task contents must be under 1000 character"
  }
  ```

- 정의된 `state` 가 아닐 때

  ```json
  {
    "errorCode": 6,
    "message": "Task state must be todo, doing, or done"
  }
  ```

> 존재하지 않는 id 요청

```swift
HTTP/1.1 404 Not Found
Content-Type: application/json
```

**error**

| field     | type   | description |
| --------- | ------ | ----------- |
| errorCode | Number |             |
| message   | String |             |

**mock JSON data**

```json
{
  "errorCode": 7,
  "message": "ID does not exist"
}
```

## Task 삭제

### Request Path

```
/task/{id}
```

### Request Field

```swift
DELETE /task/{id} HTTP/1.1
Host: camp-project-manager-4.herokuapp.com
Content-Type: application/json
```

### Response Field

> 삭제 성공

- *클라 요청에 따라 200번으로 변경 가능*

```swift
HTTP/1.1 204 No Content
```

> 존재하지 않는 id 요청

```swift
HTTP/1.1 404 Not Found
Content-Type: application/json
```

**error**

| field     | type   | description |
| --------- | ------ | ----------- |
| errorCode | Number |             |
| message   | String |             |

**mock JSON data**

```json
{
  "errorCode": 7,
  "message": "ID does not exist"
}
```