목차
- [Neuron model : Logistic unit](#Neuron-model--Logistic-unit)
- [Neural Network](#Neural-Network)
- [표기방법(notation)](#표기방법notation)
- [vectorized implementation](#vectorized-implementation)

# Neuron model : Logistic unit
- 다음은 하나의 뉴런이 동작하는 방식을 단순하게 표현한 모델이다.

<img src="https://user-images.githubusercontent.com/36468143/109458132-90a42f80-7a9f-11eb-8c63-d3cc3dc70b28.png" width="700px">

- 뉴런은 x1,x2,x3를 입력받아 어떤 계산을 하고 output wire에 출력한다.
- x0는 bias unit or bias 뉴런이라고 부름. 가독성을 위해 생략하기도 함. (x0=1)
- 인공신경망에서는 이것을 뉴런 또는 sigmoid 인공뉴런 (artificial neuron with a sigmoid) 또는 logistic activation 함수 이라고 부른다.
- theta(=파라미터)는 모델의 가중치(weights)라고 표현하기도 한다.

# Neural Network
- 인공신경망은 여러개의 뉴런들이 연결된 것이다.

<img src="https://user-images.githubusercontent.com/36468143/109459994-3dcc7700-7aa3-11eb-819e-4a268704e3c2.png" width="700px">

- x0을 추가할수 있고 bias unit의 출력값은 항상 1이다.
- 마지막 노드는 가설 h(x)를 계산한 값을 출력한다.
- input layer : 피쳐를 입력받음
- output layer : 아웃풋레이어는 하나의 뉴런을 가지고있고 이 뉴런이 가설을 계산한 값을 최종 출력한다.
- hidden layer : 인풋/아웃풋을 제외한 레이어.

# 표기방법(notation)

- activation : 유닛에서 계산된 아웃풋 값을 의미함.
- 아랫첨자 : 유닛, 윗첨자 : 레이어
- 쎄타j : 한 레이어를 다른 레이어로 맵핑하는 함수를 조절하는 가중치의 행렬

<img src="https://user-images.githubusercontent.com/36468143/109461157-18406d00-7aa5-11eb-8c08-dac9ca5e01ee.png" width="700px">

- a(2)1은 sigmoid 함수/sigmoid activation 함수/logistics activation 함수 라고 한다. (sigmoid 함수로 계산함)
- theta 차원 계산 예제) layer1은 2개의 인풋노드, layer2는 4개의 activation 노드가 있을때 theta는 4x3행렬이 된다. (sj=2, sj+1=4) 

# vectorized implementation

<img src="https://user-images.githubusercontent.com/36468143/109734328-2ce74700-7c04-11eb-9f01-8c2c36a0f76e.png" width="700px">

- bias unit을 추가하면 a(2)의 차원은 1 증가한다.
- 이전 레이어의 아웃풋이 다음 레이어의 인풋으로 들어간다.

- x=a(1)일때 z를 벡터식으로 나타낼수있다.
<img src="https://user-images.githubusercontent.com/36468143/109734866-18577e80-7c05-11eb-9cbc-889503cf262c.png" width="200px">

- h(x)에 대해 한줄로 정리하면 다음과 같다.
<img src="https://user-images.githubusercontent.com/36468143/109736669-0e834a80-7c08-11eb-9a8a-508faa632dff.png" width="300px">
