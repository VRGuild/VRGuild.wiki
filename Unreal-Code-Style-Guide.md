# Unreal 스타일 가이드 
> [!IMPORTANT]
> 하위 상세 설명이 없을경우 아래 링크를 찾아 스타일 가이드에 맞게 적용한다.\
> Link: https://github.com/Allar/ue5-style-guide?tab=readme-ov-file#terms-level-map \
> Link: https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine?application_version=5.4

## CPP

### 클래스 생성

1. public/private 폴더를 만든다.
2. 앞에 C prefix 를 붙인다.
3. 하위 약자를 붙인다.

| 클래스 타입 | 클레스 약어 | 
| --- | --- |
| GamemodeBase | GM |
| GameInstance | GI |
| GameMode | GM |
| GameSession | GSS |
| GameState | GS |
| PlayerState | PS |
| PlayerController | PC |
| Pawn | P |
| Character | C |
| Actor | A |
| Object | O |
| Widget | W |
| Enum | E |
| Struct | S |
| Interface | I |
<img width="712" alt="image" src="https://github.com/user-attachments/assets/c3a75afd-bc42-4c42-b679-99bdbbd4087c">

> [!CAUTION]
> CPP 폴더 가이드

![cppGuide](https://github.com/user-attachments/assets/205045d0-dc48-45dc-a871-3928a9e2bfed)

상위와 같이 폴더를 지정하여 연관된 작업을 폴더로 정리한다.\
또한 파일이름은 CPP약어 가이드를 참조하여 작성한다.

### 코드

다음 코드 스타일 가이드를 준수한다.

- 맴버 변수: 파스칼 케이스 

- 매게 변수: 카멜 케이스

- Local 변수: 카멜 케이스

- ```bool``` 변수 관한 코드 스타일 가이드\
Link: [Boolean Code Style Guide](https://github.com/Allar/ue5-style-guide?tab=readme-ov-file#3213-boolean-b-prefix)

- ```RPC``` 관한 코드 스타일 가이드는 다음링크를 참조한다\
링크 : [RPC Code Style Guide](https://github.com/Allar/ue5-style-guide?tab=readme-ov-file#3315-remote-procedure-calls-should-be-prefixed-with-target)

## Blueprint

BP_ 약자 대신 상위 약자를 쓴다.

<img width="507" alt="image" src="https://github.com/user-attachments/assets/c8dccb3a-ea03-4d0e-b60e-1ba9799464b5">

## Content 폴더

Test 폴더는 .gitignore로 무시로 설정\
언재든지 편하게 태스트하자.

```Bash
Contents
├──Server
│   ├─Blueprints
│   └─UI
├──Hall
│   ├─Blueprints
│   └─UI
├──Lobby
│   ├─Blueprints
│   └─UI
├──Global
│   ├─Blueprints
│   └─UI
├──Test
│   ├─JK
│   ├─<Initials>
│   └─<Initials>
└─
```
