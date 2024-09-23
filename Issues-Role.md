# Issue Workflow

## 이슈 단계

| Issue Short Name | Issue Full Name | 설명 |
| --- | --- | --- |
| 0.0.0 version | version issue | 버전에 대한 설명이 적혀있습니다. 이것은 ```Dev``` 브렌치로 설정 한다. (추후 버전이 업될경우 브렌치 이름을 버전으로 변경한다) |
| BR-000-A | Base Resquest | 큰틀의 기본을 하는 베이스 리퀘스트입니다. </br> 이는 큰 틀의 작업목록을 가지고 있습니다. |
| PL-000-A | Plane | 계획에 대한 이슈입니다. 이는 BP의 작업 목록을 계획하기 위한 이슈를 뜻합니다. |
| DS-000-A | Design | 계획의 한 부분을 디자인하는 단계입니다. |
| DV-000-A | Development | 디자인된 일부 기능을 구현하는 단계입니다. 되도록이면 컴포넌트같은 부분으로 최대한 나눈다. |
| TS-000-A | Testing | 테스트를 하기위한 단계입니다. |

상위의 규칙단계가 있으며 이로 만들어진 이슈의 경우 겹치는 이름이 없도록 하고 \
상위 ```Issue Short Name```으로 만들어진 브렌치로 해당 이슈를 관리한다.\
또한 하위 이슈의 경우 상위 이슈에 pr을 올려 작업을 완성해 가도록 한다.

## 브랜치 생성

> [!Warning]
> 브랜치 생성할 때 상위 이슈의 이름을 참조하여 만들어 주는것을 주의한다
![image](https://github.com/user-attachments/assets/9c7cdecf-4187-4b02-bd10-08deecba5d4c)

| 수정전 | 수정후 |
| --- | --- |
| ![image](https://github.com/user-attachments/assets/8f246e21-6fc4-49f6-a92a-196cc030029a) | ![image](https://github.com/user-attachments/assets/62b7aa16-0c68-409b-832b-9730eff2bc3e) |

