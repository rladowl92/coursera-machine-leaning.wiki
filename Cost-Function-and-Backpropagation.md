목차
- [Neural Network(Classification)](#Neural-NetworkClassification)
- [Cost function for regularized logistic regression](#Cost-function-for-regularized-logistic-regression)
- [Cost function for neural networks](#Cost-function-for-neural-networks)
- [Gradient computation](#Gradient-computation)
- [Backpropagation Algorithm](#Backpropagation-Algorithm)

# Neural Network(Classification)
L = 레이어의 수
sl = 레이어l에 있는 유닛 수(bias 유닛 제외)
K = 아웃풋 유닛/클래스 수

1. Binary classification
- y = 0, 1
- 1개의 output unit
- sl = 1 (l은 마지막 레이어의 인덱스 값), K = 1

2. Multi-class classification
- y = h(x) = K차원의 벡터
- K개의 output unit
- sl = K, K>=3 (K가 2라면 one vs all 메소드를 사용할 필요가 없기 때문에)

# Cost function for regularized logistic regression
- logistic regression의 cost function을 최소화 하기위해 cost function에서 1/m을 빼고 정규화항을 더한다.
- 이 정규화 항에서 J는 1 부터 n까지의 합이다. (bias unit인 theta0 값은 제외하기 때문에)
<img src="https://user-images.githubusercontent.com/36468143/110340142-4527ed80-806c-11eb-8ea5-c1d28dbfea8a.png" width="700px">

# Cost function for neural networks
- h(x)는 K차원의 벡터이고, h(x)i는 벡터의 i번째 요소를 뜻한다.
- logistic regression과 같은 cost function 식에서 k=1부터 K까지의 합계가 추가된다. (K개의 output에 대한 합계)
- 정규화 항도 logistic regression과 비슷한 형태를 갖는다. 복잡해보이지만 theta i,j와 l에 대한 합계를 추가하는것 뿐이다. (정규화에서는 bias unit인 theta0 값을 합산하지 않는다)
<img src="https://user-images.githubusercontent.com/36468143/110342118-6689d900-806e-11eb-84b8-b0e429b94850.png" width="700px">

# Gradient computation
- J(Θ)를 최소화하기 위해 Θ를 찾아야한다. Gradient decent나 다른 최적화 알고리즘을 사용해야한다.
- 입력 매개변수 Θ를 이용해서 J(Θ)를 계산하고 편미분하는 코드를 쓴다. (신경망의 Θ는 실수이다.)
<img src="https://user-images.githubusercontent.com/36468143/110943496-9bec3a80-837e-11eb-8637-016ab561e593.png" width="100px">

- 미분을 계산하기 위해 Backpropagation Algorithm 알고리즘을 사용한다.

### 순방향 전파(propagation)

<img src="https://user-images.githubusercontent.com/36468143/110942737-93dfcb00-837d-11eb-886b-b116429396ba.png" width="700px">

- 입력 x에 대한 가설을 계산하기 위해 앞으로 전파시켜야한다.
- Θ(1)과 a(1)을 곱해 z를 계산하고 sigmoid 함수를 적용시키면 a(2)가 된다. 여기에 bias unit을 추가해야함.
- 이런 순방향 전파를 반복하여 h(x)를 얻을 수 있다.

# Backpropagation Algorithm
- cost function으로부터 gradient를 계산해내는 과정
- 각 노드에 대해 delta를 계산하는 것 (delta = l 레이어에 있는 j 노드에 에러가 있는지를 나타냄)
- 델타는 출력항 중 하나인 a(j)와 훈련세트 y(j)의 차이이다. 
- 이전 레이어의 델타를 계산하는 공식은 다음과 같다. g'(z)를 미분한 결과도 아래에 있음.

<img src="https://user-images.githubusercontent.com/36468143/110949108-8e867e80-8385-11eb-900a-be961f4bffed.png" width="700px">

- 델타1은 없다(첫번째 레이어는 입력항이고 트레이닝 셋이기 때문에 오류가 있을수없음)
- 델타의 계산을 출력단에서부터 시작해 히든레이어까지 거꾸로 계산하기 때문에 역전파 알고리즘이라고 불린다.

<img src="https://user-images.githubusercontent.com/36468143/110951725-ba573380-8388-11eb-970a-f1e6bb6db07b.png" width="700px">

- 삼각형은 대문자 델타이다.
- 델타를 0과 같게 할건데 델타는 j(Θ)를 편미분하는데 사용한다.
- 훈련세트 1~m까지 루프 { 순방향 전파 수행 후 역전파 수행 }
- j=0 이면 bias 항이기 때문에 정규화를 하지 않는다.
- D 항을 계산해보면 각 매개 변수에 대한 cost function의 편미분이므로 이것들을 경사도하강법이나 다른 고급 알고리즘에서 사용할 수 있다.

### Backpropagation을 사용하는 이유
- cost function은 가설함수의 출력이 실제 학습예제와 얼마나 잘 맞는지를 보여준다.
- 델타는 z에 대한 편미분이다. 따라서 z를 변경하면 h(x)의 결과가 바뀌게 되고 결국 비용함수에 영향을 미치게 된다.

<img src="https://user-images.githubusercontent.com/36468143/110960627-4a4dab00-8392-11eb-8494-83c38665bb76.png" width="700px">


