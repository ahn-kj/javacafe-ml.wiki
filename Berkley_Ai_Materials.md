머신러닝에서 강화 학습을 공부하던중 AI 관련하여 도움이 될만한 사이트를 찾게되어 정리하게 되었습니다.

정리하려는 내용은 버클리 AI Material 입니다.

다음은 출처 링크입니다.

[http://ai.berkeley.edu/](http://ai.berkeley.edu/)

위 사이트가 마음데 들어온것은 학습 과정이 팩맨 게임을 사용하기 때문입니다.

<img src="http://ai.berkeley.edu/images/pacman_game.gif" />

정리 할 내용은 해당 사이트에서 Pacman 프로젝트이며 다루는 내용은 다음과 같습니다.

#### UNIX/Python Tutorial
유닉스 환경과 파이썬에 기초를 익힙니다.

#### [Search](./pacman_search)
깊이우선탐색, 넓이우선탐색, uniform cost 탐색, A* 탐색 등 알고리즘을 익힙니다.

#### Multi-Agent Search
예전 팩맨은 적개심과 확률 론적 검색 문제로 모델링되었습니다. 학생들은 멀티 에이전트 미니 맥스 (leastagent minimax) 알고리즘과 expectimax 알고리즘을 구현하고 평가 기능을 설계합니다.

#### Reinforcement Learning
학생들은 모델 기반 및 모델없는 강화 학습 알고리즘을 구현하여 AIMA 교과서의 Gridworld, Pacman 및 시뮬레이션 된 크롤링 로봇에 적용합니다. 

#### Ghostbusters
숨겨진 마코프 모델의 확률 론적 추론은 Pacman 세계에서 숨겨진 귀신의 움직임을 추적합니다. 학생들은 전달 알고리즘과 입자 필터를 통한 근사 추론을 사용하여 정확한 추론을 구현합니다.

#### Classification: 
학생들은 Naive Bayes, Perceptron 및 MIRA 모델을 사용하여 숫자를 분류하는 표준 기계 학습 분류 알고리즘을 구현합니다. 학생들은 행동 복제 Pacman 에이전트를 구현하여이를 확장합니다.

#### Contest: Pacman Capture the Flag  

학생들은 두 명의 에이전트 팀이 Pacman의 멀티 플레이어 캡쳐 플래그 변형 게임을위한 전략을 수립합니다.