목차
- [Neural Network(Classification)](#Neural-NetworkClassification)
- [Cost function for regularized logistic regression](#Cost-function-for-regularized-logistic-regression)
- [Cost function for neural networks](#Cost-function-for-neural-networks)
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
- 입력 매개변수 Θ를 이용해서 J(Θ)를 계산하고 편미분하는 코드를 쓴다.
- 신경망의 Θ는 실수이다.


# Backpropagation Algorithm