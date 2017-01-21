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

<img src="http://postfiles7.naver.net/MjAxNzAxMDlfNzcg/MDAxNDgzOTQ1OTYxMjcx.26QF-3HmP3OlV9k1HbfDpIRq6CwVl8Zf2KofIw9YXOkg.ZIjBMnsX1waLUvkzprKonObqcG5H5HB1lp5DcpUp60og.GIF.akj61300/pacman_tiny_west.gif?type=w2" width="400px"/>

위와 같이 팩맨은 멈추게 되는게 문제입니다. 이제 탐색 알고리즘들을 사용해 위와 같은 문제들을 해결해야 합니다.

commands.txt 파일에는 모든 명령 코드들이 들어있으니 참조하면 좋을것 같습니다.

## Question1: DFS알고리즘으로 정해진 위치에 Food 를 찾아라!

첫번째 퀘스트는 DFS(깊이 우선 탐색) 알고리즘을 사용하여 정해진 위치에 있는 Food 를 찾는 것입니다.

문제를 해결하기 위해서는 먼저 DFS  알고리즘을 이해해야합니다.

DFS 알고리즘은 그래프 탐색 알고리즘 중 하나로 그래프에서 최대한 갈수 있는 데까지 가보는 알고리즘입니다.


다음 링크에 상당히 자세하게 설명되어 있습니다.

[http://blog.eairship.kr/268](http://blog.eairship.kr/268)

DFS 알고리즘이 그래프에서 쓴다고 했으니 그래프라는게 어떤것인지도 이해할 필요가 있습니다.

### 그래프

그래프는 보통 다음 그림과 같은 형태를 가집니다.

<img src="http://postfiles6.naver.net/MjAxNzAxMTBfMTQ1/MDAxNDg0MDExMTE2OTA4.8MB66bf2nxon7s3hzyfziFNOcgGVyCBQIQDGKnKRkm0g.4Lz6iQD-iwfY-ItdhMyLAGl7S5GeOcsK--2gVG7EQoMg.PNG.akj61300/graph_undirection.png?type=w2" width="600px" />

그래프에 핵심 속성 두가지는 정점(Verticle, Node), 간선(Edge, line) 입니다. 여기서는 편하게 노드와 엣지로 구분 하겠습니다.

|구성요소|설명|
|:--|:--|
|Node|노드는 위치를 나타냅니다. 그림에서 현재위치는 0 에 있습니다|
|Edge|노드에서 다른 노드로 가기 위한 선입니다. 0번 노드는 1,4 번 노드로만 갈수 있습니다.|

위에 있는 그래프는 방향이 없는 그래프입니다.
방향이 있는 그래프는 엣지에 방향이 있으며 이런 경우에는 방향이 향하는 쪽으로만 움직일 수 있습니다.

그래프의 구성요소를 알았으니 다음은 DFS 알고리즘을 이해해볼 차례입니다. 

### DFS 알고리즘

DFS 알고리즘은 트리 또는 그래프 데이터 구조를 탐색하거나 검색하기 위한 알고리즘 입니다.

시작점으로 부터 방문 가능한 노드를 임의로 선택하고 더이상 갈곳이 없어 백트랙(기존 노드) 하기 전까지는 가능한 멀리까지 탐색하는 것이 특징입니다.

탐색 스텝을 그림으로 보면 다음과 같습니다.

<img src="http://postfiles4.naver.net/MjAxNzAxMTBfODIg/MDAxNDg0MDE0ODQ4OTc0.3i6lhy9jgYFiPl9USlvt3iBMMd30tFaVpo4M0YAUUI0g.7-WCtGny3-pZDiKQ9dDjMH2QAfJnslTNRJVCxRVFov0g.PNG.akj61300/graph_undirection_step.png?type=w2" width="600px" />

|위치|방문 가능 노드|방문한노드|설명|
|:--:|:--:|:--:|:--|
|0|4,1|0|최초 시작점은 0이고 방문 가능 노드는 4, 1 번 노드입니다. 방문 가능 노드 4, 1 노드중 무작위로 하나를 선택하여 방문 합니다. 그림에서는 4번 노드를 선택했습니다.|
|4|0,3|0,4|4번 노드에서는 0, 3 번 노드를 방문 가능합니다. 0번 노드는 이미 방문 했기 때문에 3번 노드를 방문합니다.|
|3|4,1|0,4,3|3번 노드에서는 4, 1 번 노드 방문 가능하지만 4번은 이미 방문했기때문에 1번 노드로 방문합니다.|
|1|0,6,2|0,4,3,1|1번 노드에서는 0, 6, 2 번 노드로 방문 가능합니다. 0번 노드는 방문했기 때문에 제외하고 6,2 번 노드중 무작위로 선택해 방문합니다. 그림에서는 6번을 선택했습니다.|
|6|1,5,7|0,4,3,1,6|6번 노드는 1, 5, 7 노드에 방문이 가능합니다. 방문한 1번 노드를 제외하고 5, 7 번 노드중 무작위로 선택해 방문합니다. 그림에서는 5번을 선택했습니다.|
|5|6|0,4,3,1,6,5|5번 노드에 방문 가능 노드는 6번 뿐입니다. 또 6번 노드는 이미 방문했기때문에 더이상 갈곳이 없는 셈이죠. 이런 경우 바로 전 노드인 5번으로 위치를 돌아가게 됩니다. 이것을 백트랙이라고 합니다.|
|6|1,5,7|0,4,3,1,6,5|6번 노드의 방문 가능 노드인 5, 7 번 노드중 5번은 방문했으므로 7번 노드를 방문합니다.|
|7|6|0,4,3,1,6,5,7|7번 노드에서도 갈곳이 없기 때문에 6번 노드로 백트랙하여 6번 노드로 갑니다.|
|6|1,5,7|0,4,3,1,6,5,7|6번 노드에서도 이제 모든 곳을 방문했기 때문에 백트랙하여 1번 노드로 갑니다.|
|1|0,6,2|0,4,3,1,6,5,7|방문 가능 노드 0, 6, 2 중 2번 노드만 방문하지 않았기 때문에 2번 노드를 방문합니다.|
|2|1|0,4,3,1,6,5,7,2|모든 노드를 방문하였습니다.|

그림을 보면 DFS 의 정체성인 최대한 멀리간다는 것을 느낄수  있습니다. 0번 노드에서 4번 방문후 1번을 방문해도 되는 것이니까요. 

이제 DFS 알고리즘을 이해했으니 해당 내용을 프로젝트에 적용하는 일이 남았습니다.

### DFS 알고리즘을 프로그래밍으로 구현

DFS 알고리즘을 프로그래밍 하기 위해서는 보통 재귀 함수로 구현하거나, 자료구조중 하나인 Stack 을 이용합니다. Stack 자료구조는 입력과 출력의 순서가 서로 반대인 자료구조 입니다. 

TODO: 스택에 대한 설명과 스택이 왜 적합한지 설명


### 팩맨 프로젝트에 DFS 알고리즘 적용

팩맨 프로젝트에서 DFS 알고리즘을 구현해야하는 파일은 search.py 입니다.

search.py 에 여러 함수중 

```python
def depthFirstSearch(problem):
```

부분을 찾아 구현하면 됩니다.

depthFirstSearch 함수는 problem 을 파라미터로 넘겨 받습니다. 

problem 에는 현재위치, 도착점 체크, 이동가능한 노드및 방향 등을 알수 있도록 되어있습니다. 해당 부분이 다음과 같이 주석으로 되어 있습니다.

```python
    Search the deepest nodes in the search tree first.

    Your search algorithm needs to return a list of actions that reaches the
    goal. Make sure to implement a graph search algorithm.

    To get started, you might want to try some of these simple commands to
    understand the search problem that is being passed in:

    print "Start:", problem.getStartState()
    print "Is the start a goal?", problem.isGoalState(problem.getStartState())
    print "Start's successors:", problem.getSuccessors(problem.getStartState())
    """
    "*** YOUR CODE HERE ***"
```

주석이 영어지만 핵심은 다음과 같습니다.

|코드|설명|
|:--|:--|
|problem.getStartState()|현재 위치정보를 가져온다|
|problem.isGoalState(problem.getStartState())|파라미터로 전달받은 위치가 목표위치(Goal) 인지 체크한다|
|problem.getSuccessors(problem.getStartState())|파라미터로 전달받은 위치에서 이동 가능한 위치정보를 가져온다|

search.py 파일 depthFirstSearch 함수를 테스트하기 위해서는 터미널에서 다음과 같이 입력합니다.

**작은맵에서 실행**

```bash
python pacman.py -l tinyMaze -p SearchAgent

``` 

**중간맵에서 실행**

```bash
python pacman.py -l mediumMaze -p SearchAgent

``` 

**큰맵에서 실행**

```bash
python pacman.py -l bigMaze -p SearchAgent

``` 

DFS 알고리즘을 이용한 의사코드는 다음과 같습니다.

```python
visited = []
stack = Stack()

visited.append(현재위치)

while(isGoal(현재위치) == False): 
	방문가능노드들 = 방문가능노드구하기(현재위치)
	for 방문가능노드 in 방문가능노드들:
		if(방문가능노드 not in visited):  
			stack.push(방문가능노드)
	현재위치 = stack.pop()
	visited.append(현재위치)

```

위와같이 코딩하는 경우 목적지까지 탐색하는데는 문제가 없다고 생각합니다.

하지만 팩맨 프로젝트는 단순히 골만 찾는것이 목적이 아니라 골찾는데 사용하는 액션(키보드 방향) 도 필요합니다. 때문에 구현해야할 함수에서는 액션의 집합을 리턴하도록 되어 있습니다. 

때문에 노드위치와 함께 방향도 같이 저장해야 합니다.

다시 의사코드를 구성해보면 다음과 같습니다.

```python


```
 
