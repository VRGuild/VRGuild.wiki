# yml workflow of github

워크 플로우 yaml파일 가이드 라인을 작성해 보겠습니다.

잠고 링크는 다음과 같습니다
링크 : [https://docs.github.com/ko/actions/writing-workflows/workflow-syntax-for-github-actions](https://docs.github.com/ko/actions/writing-workflows/workflow-syntax-for-github-actions)

## name 

```yml
name: 액션이름
```
으로 실행되는 액션의 이름을 정의 할 수 있습니다.


## run-name

run-name 은 아직 사용해 본적 없지만 실행시 처음 로그로 보여줄 이름을 표기하는 부분같다.
> [!NOTE]
> 틀릴경우 답변 주시면 감사하겠습니다.


## on

어떠한 실행을 감지할 것인지 정의하는 부분이다.

### push 를 감지하는 법

```yml
on: push
```

상위의 코드는 push가 감지되었을 경우에 작동하는 로직을 만들 수 있다.

또한 하위처럼 여러개의 감지를 할 수 도 있다.

```yml
on: [push, fork]
```

### 심화

```yml
on:
  label:
    types:
      - created
```

라벨이 생성된것을 감지하는 상위 로직을 볼 수 있다.

```yml
on:
  push:
    branches:
      - main
      - 'releases/**'
```
상위와 같이 특정한 브렌치에만 감지하는 방법도 할 수 있다.


### on.<event.name>.types

이벤트들의 타입에 대한 설명이다

간단히

| 타입 | 설명 |
| --- | --- |
| created | 생성됨 |
| edited | 수정됨 |
| deleted | 삭제됨 |

이러한 특성을 가진 이벤트가 있다고 한다면

특정 이벤트에 맞쳐 로직을 작성할 수 도 있다.

아래는 웹훅 이벤트에 대한 types들의 설명이 있다

그외에도 여러가지 가 있다 아래링크를 참고하기 바란다

링크 : (https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)


그럼 우리가 필요한 이슈가 할당됬을때 시작시간이 설정되도록 하나 만들어 보자
```yml
on:
  issues:
    types: [assigned]
```
또한 끝낫을때 시간을 기록하고 싶으니  끝났을때 동작도 따로 만들어 보자

```yml
on:
  issues:
    types: closed
```

상위처럼 2개의 반응으로 이슈의 시작과 끝을 알 수 있게 되었다.\
아직 로직은 없지만 추가로 작업한다면 원하는 바를 얻을 수 있게 될것이다.


## on.wrokflow_call.inputs

```wrokflow_call``` 은 workflow가 실행될때 정의하고 싶은것들을 정으할때 사용된다.\
이에 ```input``` 을 넣어주어 안에 변수처럼 사용을 할 수 있게 된다

```yml
on:
  workflow_call:
    inputs:
      username:
        description: 'A username passed from the caller workflow'
        default: 'john-doe'
        required: false
        type: string

jobs:
  print-username:
    runs-on: ubuntu-latest

    steps:
      - name: Print the input name to STDOUT
        run: echo The username is ${{ inputs.username }}
```

상위 예시를 보면\
```username```이라는 정의를 해주는 것으로 ```jobs```(작업)이 실행될때 변수처럼 사용하는 것을 볼 수 있다.

보다 자세한 내용은 아래 링크를 참고하기 바란다.\
링크 : (https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
 
## on.wrokflow_call.outputs

아웃풋은 ```job```이 여러개 있을경우 결과 값을 저장하여 다른 작업에 사용할 수 있다.

링크 : (https://docs.github.com/ko/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_idoutputs)


## jobs

> [!IMPORTANT]
> 모든 작업의 시작을 정의합니다.

하위예시처럼 여러개의 동작을 구현할 수 도 있다.

```yml
jobs:
  my_first_job:
    name: My first job
  my_second_job:
    name: My second job
```

### job.<job_id>.need

> [!NOTE]
> 다음은 docker에 yml 형식을 참고하여 보면 좋습니다.

어떠한 작업이 끝나고 다음 작업을 하도록 정의 할 수 있습니다.

```yml
jobs:
  job1:
  job2:
    needs: job1
  job3:
    if: ${{ always() }}
    needs: [job1, job2]
```

상위와 같은 방식으로 순차적 실행을 만들 수 있습니다.

## job.<job_id>.runs-on

어떠한 환경에서 실행할지 선택을 할 수 있다.\
참고로 깃허브에서는 리눅스, 윈도우, 맥을 지원해 주고 있다.\

자세한 컴퓨터 사양이다

링크 : (https://docs.github.com/ko/actions/writing-workflows/workflow-syntax-for-github-actions#standard-github-hosted-runners-for-public-repositories)


|Virtual Machine | Processor (CPU) | Memory (RAM) | Storage (SSD) | Workflow label |
| -- | -- | -- | -- | -- |
| Linux | 4 | 16 GB | 14 GB | ubuntu-latest, ubuntu-24.04, ubuntu-22.04, ubuntu-20.04 |
| Windows | 4 | 16 GB | 14 GB | windows-latest, windows-2022, windows-2019 |
| macOS | 3 | 14 GB | 14 GB | macos-12 |
| macOS | 4 | 14 GB | 14 GB | macos-13 |
| macOS | 3 (M1) | 7 GB | 14 GB | macos-latest, macos-14, macos-15 [Beta] |

사용법은 다음과 같다

```yml
name: learn-github-actions
on: [push]
jobs:
  some-job-is-comming:
    runs-on: ubuntu-latest
    steps:
        run: echo "some job is always run"
```

원하는 환경을 상위 표에서 선택하여 넣어주면 된다.

[webhook-event](https://docs.github.com/en/webhooks-and-events/webhooks/webhook-events-and-payloads)
