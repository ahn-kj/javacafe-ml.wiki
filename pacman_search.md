# Project 1: Search in Pacman

> 출처: [http://ai.berkeley.edu/search.html](http://ai.berkeley.edu/search.html)

<img src="https://s3-us-west-2.amazonaws.com/cs188websitecontent/projects/release/search/v1/001/maze.png" />

## 소개

이번 주제에서 다룰 내용은 팩맨 에이전트가 미로에서 어떻게 먹이를 효율적으로 찾아 먹을수 있는지에 대한 것입니다.

결국 일반적으로 알려진 탐색 알고리즘을 팩맨 시나리오에 적용해 보자는 것입니다.

프로젝트를 진행하기 위하여 다음 파이썬 프로젝트를 다운로드해주세요.

[프로젝트압축파일](https://s3-us-west-2.amazonaws.com/cs188websitecontent/projects/release/search/v1/001/search.zip)

이 프로젝트(사이트)가 훌륭한 이유중 하나가 실습문제를 제공하는것과 또 정답을 스스로 체크할수 있는 부분입니다.

실습문제는 특정 파이썬 파일 함수 부분을 코드로 채우는 방식이며 정답체크는 다음과 같은 방법으로 할 수 있습니다. 

```bash
python autograder.py
```

압축파일 해제후 실행하면 다음과 같이 결과 확인이 가능합니다.

```bash
akjhhui-MacBook-Pro:search akjhh$ python autograder.py
Starting on 1-9 at 14:16:10

Question q1
===========

*** Method not implemented: depthFirstSearch at line 90 of search.py
*** FAIL: Terminated with a string exception.

### Question q1: 0/3 ###

... 생략 

Finished at 14:16:10

Provisional grades
==================
Question q1: 0/3
Question q2: 0/3
Question q3: 0/3
Question q4: 0/3
Question q5: 0/3
Question q6: 0/3
Question q7: 0/4
Question q8: 0/3
------------------
Total: 0/25

Your grades are NOT yet registered.  To register your grades, make sure
to follow your instructor's guidelines to receive credit on your project.

```

아직 아무 문제도 풀지 않았기 때문에 모든 문제에서 실패가 나오고 Total 이 0 으로 나옵니다.

프로젝트 파일 구성은 다음과 같습니다.

#### 직접 구현해야 하는 부분

|파일이름|설명|
|:---|:---|
|Search.py|검색 알고리즘을 구현하는 파일입니다.|
|SearchAgents.py|검색 알고리즘 기반으로 실행되는 agent 파일입니다.|

#### 직접 구현하지는 않지만 참조해볼만한 파일 

|파일이름|설명|
|:---|:---|
|pacman.py|팩맨 게임의 메인 파일입니다. 이 파일에는 팩맨의 GameState 타입 설명이 있으니 참조해 보는것이 좋습니다.|
|game.py|팩맨 세계가 어떻게 동작하는 숨겨진 로직들이 있습니다. 이 파일에서는 AgentState, Agent, Direction, Grid 타입을 설명합니다.|
|util.py|검색에서 사용해야 하는 자료구조들이 구현되어 있습니다.|

그외 다른 파일들은 무시해도 좋다고 사이트에 나와 있습니다. 원본 사이트에서는 간략하게 소개가 나와있지만 여기서는 생략하도록 하겠습니다.


## 프로젝트 실행방법

Search.zip 파일의 압축을 해제 후 게임을 실행하는 방법에 대한 설명입니다.

팩맨 게임을 플레이하려면 다음과 같이 입력합니다.

```bash
python pacman.py
```

위 커맨드를 입력하면 실제 게임이 가능합니다. 몬스터도 나오고 먹을것도 나오죠.

<img src="http://postfiles4.naver.net/MjAxNzAxMDlfMzkg/MDAxNDgzOTQyNjQxNDc5.HeMjINI3gnqKhReo7CAb6mBovRovpF537scd58X2XwUg.Vv0SL7nL78DaPXLBZ8dOQHTKjI0HtRFkGbd8_V00poUg.PNG.akj61300/pacman.png?type=w2" />

팩맨 프로젝트는 실행 옵션에 따라 다양한 방법으로 실행 할 수 있습니다.

--layout 옵션으로 미로를 선택하고 --pacman 옵션으로 팩맨 실행 Agent 를 선택합니다.

다음은 테스트 미로 옵션과 단순하게 팩맨이 왼쪽으로만 이동하도록 옵션을 준 커맨드입니다.

```bash
python pacman.py --layout testMaze --pacman GoWestAgent
```

실행하면 다음과 같이 나오게 됩니다.

<img src="http://postfiles5.naver.net/MjAxNzAxMDlfMjM4/MDAxNDgzOTQ0MjIzMzI5.j_RA7wTP86504IzcHOzd_-N5Ss45ybnOFj02O8of9MIg.h8v5qjE2lWkXJ_6uLs_AiDuLwvrG6ANMdQxOnJlrhPEg.GIF.akj61300/pacman_simple_west.gif?type=w2" />

위의 상황에서는 미로가 한줄로 되어있기 때문에 단순히 왼쪽으로만 움직이는 GoWestAgent 로도 해결이 됩니다.

그러나 미로를 바꾸면 해결이 되지 않습니다. 

```bash
python pacman.py --layout tinyMaze --pacman GoWestAgent
```

<img src="http://postfiles7.naver.net/MjAxNzAxMDlfNzcg/MDAxNDgzOTQ1OTYxMjcx.26QF-3HmP3OlV9k1HbfDpIRq6CwVl8Zf2KofIw9YXOkg.ZIjBMnsX1waLUvkzprKonObqcG5H5HB1lp5DcpUp60og.GIF.akj61300/pacman_tiny_west.gif?type=w2" />

위와 같이 팩맨은 멈추게 되는게 문제입니다. 이제 탐색 알고리즘들을 사용해 위와 같은 문제들을 해결해야 합니다.

commands.txt 파일에는 모든 명령 코드들이 들어있으니 참조하면 좋을것 같습니다.

## Question1: DFS알고리즘으로 정해진 위치에 Food 를 찾아라!

첫번째 퀘스트는 DFS(깊이 우선 탐색) 알고리즘을 사용하여 정해진 위치에 있는 Food 를 찾는 것입니다.

문제를 해결하기 위해서는 먼저 DFS  알고리즘을 이해해야합니다.

DFS 알고리즘은 그래프 탐색 알고리즘 중 하나로 그래프에서 최대한 갈수 있는 데까지 가보는 알고리즘입니다.





