목차
- [Advanced optimization](#Advanced-optimization)
- [Unrolling Parameters](#Unrolling-Parameters)
- [Gradient Checking](#Gradient-Checking)
- [Random Initialization](#Random-Initialization)
- [Putting it Together](#Putting-it-Together)


# Advanced optimization
<img src="https://user-images.githubusercontent.com/36468143/111016954-025f7000-83f4-11eb-88af-e2fcabfb2a61.png" width="700px">

- cost function과 initial theta를 fminunc의 입력으로 넘겨줄때 theta 값은 벡터여야한다.
- 하지만 신경망에서 매개변수는 벡터가 아니고 행렬이다.
- 행렬을 벡터로 풀어내는 방법에 대해 설명한다.

# Unrolling Parameters
<img src="https://user-images.githubusercontent.com/36468143/111021126-912cb680-840d-11eb-883c-8b9d42cbf647.png" width="700px">

- reshape 명령어를 사용해 theta1로 모양을 변경할 수 있다. (n개의 요소를 가져와서 행렬로 변환)
- theta1에는 10*11 행렬이므로 110개의 요소가 있다.
- theta3은 마지막 11개의 요소를 꺼내서 reshape 한다.

<img src="https://user-images.githubusercontent.com/36468143/111021376-1a90b880-840f-11eb-80ad-4ae64be258d2.png" width="700px">

# Gradient Checking
- 미분을 계산하기 위해 순전파와 역전파를 했다.
- 그러나 여기에 버그가 생길수 있어서 Gradient Checking을 한다.

<img src="https://user-images.githubusercontent.com/36468143/111021969-3b5b0d00-8413-11eb-8c21-8d43ac95911a.png" width="700px">

- 쎄타를 기준으로 앱실론 만큼 떨어진 두 점의 기울기를 계산하여 얼마나 맞는지를 확인한다.
- 기울기 = 높이/너비
- 응교수는 엡실론을 10에서 -4까지 설정한다.

<img src="https://user-images.githubusercontent.com/36468143/111022409-ea98e380-8415-11eb-9b67-064a5f5c6c49.png" width="700px">

- 여러 쎄타 행렬을 사용해서 쎄타j에 대한 미분을 근사할 수 있다.
- 앱실론값이 너무 작으면 수치 문제가 발생할 수도있다.

- 앱실론을 더하거나 빼기위해 다음과 같이 옥타브 코드를 작성할 수 있다.
```
epsilon = 1e-4;
for i = 1:n,
  thetaPlus = theta;
  thetaPlus(i) += epsilon;
  thetaMinus = theta;
  thetaMinus(i) -= epsilon;
  gradApprox(i) = (J(thetaPlus) - J(thetaMinus))/(2*epsilon)
end;

```

- gradApprox ≈ deltaVector
- gradApprox를 계산하는 코드는 매우느리다.
- 역전파 알고리즘이 올바른지 확인했다면 gradApprox(numerical gradient checking)를 다시 계산할 필요가 없다. (끄고 돌려라) 


# Random Initialization
- 모든 theta의 가중치를 0으로 초기화한다면 역전파 시 모든 노드가 동일한 값으로 반복적으로 업데이트되기 때문에 작동하지 않는다.
- 대신 theta 행렬에 대한 가중치를 무작위로 초기화 할 수 있다.
```
If the dimensions of Theta1 is 10x11, Theta2 is 10x11 and Theta3 is 1x11.

Theta1 = rand(10,11) * (2 * INIT_EPSILON) - INIT_EPSILON;
Theta2 = rand(10,11) * (2 * INIT_EPSILON) - INIT_EPSILON;
Theta3 = rand(1,11) * (2 * INIT_EPSILON) - INIT_EPSILON;
```
- 0에서 1사이의 랜던값을 생성하고 -앱실론과 +앱실론 사이의 값이 되도록 세팅한다.
- 여기서 사용한 앱실론은 numerical gradient checking 할때 사용하는 앱실론과는 무관하다.

# Putting it Together

1. input unit의 수 : feature x의 크기
2. output unit의 수 : 클래스 수
3. 레이어 당 hidden unit의 수 : 많을 수록 좋음
4. Defaults : hidden unit 1개. 1개 이상인 경우 유닛의 수를 동일하게하는 것이 좋음.

- Training a Neural Network
1. Random Initialization
2. h를 얻기 위해 순방향 전파를 구현
3. cost function 구현
4. 역전파를 구현하여 편미분 계산
5. Gradient Checking을 사용하여 역 전파가 작동하는지 확인한 후 Gradient Checking을 비활성화
6. 세타의 가중치로 비용 함수를 최소화하려면 Gradient decent 또는 내장 최적화 함수를 사용

- forward and back propagation 을 수행할때 모든 훈련 예제를 반복한다.
```
for i = 1:m,
   Perform forward propagation and backpropagation using example (x(i),y(i))
   (Get activations a(l) and delta terms d(l) for l = 2,...,L
```

- gradient decent는 임의의 초기 지점에서 반복적으로 내리막길을 가는것.
- backpropagation이 하는 일은 기울기의 방향을 계산하는 것.
- 따라서 backpropagation을 구현하고 gradient decent 또는 고급 최적화 알고리즘을 적용하여 신경망의 출력 값이 훈련값 y(i)와 거의 일치하는 매개 변수 값을 찾도록 한다.