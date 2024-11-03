> [!NOTE]
> api 템플릿은 다음과 같은 형식을 사용한다

## 하위 이슈

- [ ] DV-api-protocol-project-info

## 공통 해더 정의

| Category | Key | Value | Description |
| :----: | :-- | :-- | :-- |
| Head | Content-Type | application/json | JSON 타입의 데이터 전송 |
| | Authorization | Epic-Token | 사용자 정보 인증을 위한  EpicToken |

---

## Api List

| Method | URL | Descrition |
| :----: | :-- | :--------- |
| POST | /api/project/ | 프로젝트 생성 |
| GET | /api/project/{projectId} | 특정 프로젝트 정보 조회 |
| PATCH | /api/project/{projectId} | 프로젝트 정보 업데이트 |
| GET | /api/project/detail/{projectId} | 특정 프로젝트 정보 조회 |
| GET | /api/project/list/{number} | 프로젝트 리스트 10개씩 등록번호순 |
| GET | /api/project/team/{projectId} | 프로젝트에 지원팀 정보 |
| GET | /api/project/comment/{projectId} | 프로젝트에 뎃글 정보 |
| GET | /api/project/apply/{projectId} | 프로젝트에 새로운 팀으로 지원 |

---

### 구조도

```mermaid
---
config:
  theme: dark
---
sequenceDiagram
  participant UnrealClient as Players
  participant UnrealServer as UnrealServer
  participant BackServer as BackServer
  BackServer->> UnrealServer: project List Call
  UnrealClient ->> UnrealServer: project List Call
  UnrealServer ->> UnrealClient: project List Call Back
  BackServer ->> BackServer: Project Updated
  BackServer ->> UnrealServer: Project Updated
  UnrealServer ->> UnrealClient: Send All Clients Board Notice
  UnrealClient ->> BackServer: project Info Detail Call
  BackServer ->> UnrealClient: project Info Detail CallBack
```

---

## DV-api-protocol-project-info

---

### POST /api/project/

> [!NOTE]
> project에 대한 정보를 가져온다.

```mermaid
---
config:
  theme: dark
---
sequenceDiagram
  participant UnrealClient as Players
  participant BackServer as BackServer
  UnrealClient ->> BackServer: project create call
  BackServer ->> UnrealClient: project create callback
```

#### response

🔖 Example
```json
{
  "status": "unreal",
  "message": "Project created Call",
  "data": {
    "projectId": 0,
    "userId": 1001,
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 50000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 1
      }
    ],
    "teamIdlist": []
    "commentList": []
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
  }
}
```

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "userId": 1001,
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 500000000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 1
      }
    ],
    "teamIdlist": []
    "commentList": []
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
    "createAt": "2024-11-03T12:00:00Z",
    "modifiedAt": "2024-11-03T12:00:00Z"
  }
}
```

---

### GET /api/project/{projectId}

> [!NOTE]
> project에 대한 정보를 가져온다.

```mermaid
---
config:
  theme: dark
---
sequenceDiagram
  participant UnrealClient as Players
  participant BackServer as BackServer
  UnrealClient ->> BackServer: project get call
  BackServer ->> UnrealClient: project get callback
```

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "userId": 1001,
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 500000000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 1
      }
    ],
    "teamIdlist": [2001, 2005]
    "commentList": [1001]
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
    "createAt": "2024-11-03T12:00:00Z",
    "modifiedAt": "2024-11-03T12:00:00Z"
  }
}
```

---

### PATCH /api/project/{projectId}

> [!NOTE]
> project에 대한 정보를 수정한다.

```mermaid
---
config:
  theme: dark
---
sequenceDiagram
  participant UnrealClient as Players
  participant BackServer as BackServer
  UnrealClient ->> BackServer: project update call
  BackServer ->> UnrealClient: project update callback
```

#### response

🔖 Example
```json
{
  "status": "unreal",
  "message": "Project created Call",
  "data": {
    "projectId": 3001,
    "userId": 1001,
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 500000000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 2
      }
    ],
    "teamIdlist": [2001, 2005]
    "commentList": [1001]
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
  }
}
```

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "userId": 1001,
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 500000000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 2
      }
    ],
    "teamIdlist": [2001, 2005]
    "commentList": [1001]
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
    "createAt": "2024-11-03T12:00:00Z",
    "modifiedAt": "2024-11-04T12:00:00Z"
  }
}
```

---

### GET /api/project/detail/{projectId}

> [!NOTE]
> project에 대한 자세한 정보를 가져온다.

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "userInfo": {
      "businessInfo": {
        "businessName": "Tech Tree",
        "businessLogoURL": "https://example.com/logo.png",
        "ManagerName": "Alice Smith",
        "ManagerPhone": "+82-10-1234-4567",
      },
      "nickName": "Devlink",
    },
    "title": "New Game Project",
    "content": "Project for developing a new game.",
    "estimatedCost": 500000000,
    "ProgressClassification": "Initial Planning",
    "workType": "Remote",
    "requiredOccupationList": [
      {
        "occupationName": "Backend Developer",
        "occupationCount": 2
      },
      {
        "occupationName": "Frontend Developer",
        "occupationCount": 1
      }
    ],
    "teamIdlist": [2001, 2005]
    "commentList": [1001]
    "startDate": "2024-11-10T09:00:00Z",
    "endDate": "2025-05-10T18:00:00Z",
    "createAt": "2024-11-03T12:00:00Z",
    "modifiedAt": "2024-11-03T12:00:00Z"
  }
}
```

---

### GET /api/project/list/{number}

> [!NOTE]
> project에 대한 자세한 정보를 리스트로 가져온다.

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": [
    {
      "projectId": 3001,
      "userInfo": {
        "businessInfo": {
          "businessName": "Tech Tree",
          "businessLogoURL": "https://example.com/logo.png",
          "ManagerName": "Alice Smith",
          "ManagerPhone": "+82-10-1234-4567",
        },
        "nickName": "Devlink",
      },
      "title": "New Game Project",
      "content": "Project for developing a new game.",
      "estimatedCost": 500000000,
      "ProgressClassification": "Initial Planning",
      "workType": "Remote",
      "requiredOccupationList": [
        {
          "occupationName": "Backend Developer",
          "occupationCount": 2
        },
        {
          "occupationName": "Frontend Developer",
          "occupationCount": 1
        }
      ],
      "teamIdlist": [2001, 2005]
      "commentList": [1001]
      "startDate": "2024-11-10T09:00:00Z",
      "endDate": "2025-05-10T18:00:00Z",
      "createAt": "2024-11-03T12:00:00Z",
      "modifiedAt": "2024-11-03T12:00:00Z"
    },
    {
      "projectId": 3002,
      "userInfo": {
        "businessInfo": {
          "businessName": "Zorg Tree",
          "businessLogoURL": "https://example.com/logo2.png",
          "ManagerName": "Adea Simple",
          "ManagerPhone": "+82-10-1234-4567",
        },
        "nickName": "Realish",
      },
      "title": "New Game Project",
      "content": "Project for developing a new game.",
      "estimatedCost": 500000000,
      "ProgressClassification": "Initial Planning",
      "workType": "Remote",
      "requiredOccupationList": [
        {
          "occupationName": "Backend Developer",
          "occupationCount": 2
        },
        {
          "occupationName": "Frontend Developer",
          "occupationCount": 1
        }
      ],
      "teamIdlist": [2001, 2005]
      "commentList": [1001]
      "startDate": "2024-11-10T09:00:00Z",
      "endDate": "2025-05-10T18:00:00Z"
    },
    {...},
    {...}
  ]
}
```

---

### GET /api/project/team/{projectId}

> [!NOTE]
> project 팀 리스트에 대한 현재 정보를 가져온다.

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "teamIdlist": [2001, 2005]
  }
}
```

### GET /api/project/comment/{projectId}

> [!NOTE]
> project에 뎃글에 대한 현재 정보를 가져온다.

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "commentList": [1001]
  }
}
```

---

### GET /api/project/apply/{projectId}

> [!NOTE]
> project에 새로운 팀을 생성하여 본인이 지원합니다.

#### request

🔖 Example
```json
{
  "status": "success",
  "message": "Project retrieved successfully",
  "data": {
    "projectId": 3001,
    "teamIdlist": [2001, 2005, 2006]
  }
}
```

---

#### Error request 

> [!CAUTION]
> 프로젝트 한개당 하나의 파티만 유지할 수 있다

| Code | reason | message |
| :----: | :-- | :--------- | :--- |
| 400 | 중복 지원 | 이미 이프로젝트에 팀이 있는 유저입니다. |
