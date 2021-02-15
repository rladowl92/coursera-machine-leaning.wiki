### 목차
- [Linear Regression with Multiple Variables](#Linear-Regression-with-Multiple-Variables)
- [비용함수](#비용함수Cost-function)
- [기울기 하강](#기울기-하강Gradient-Descent-for-Multiple-Variables)
- [Feature scaling](#Feature-scaling)
- [Mean normalization](#Mean-normalization)
- [Quiz](#Quiz)
- [Gradient Descent Tips](#Gradient-Descent-Tips)
- [Features and Polynomial Regression](#Features-and-Polynomial-Regression)
- [Normal Equation](#Normal-Equation)
- [역행렬이 없는 경우(Normal Equation Noninvertibility)](#역행렬이-없는-경우Normal-Equation-Noninvertibility)


# Linear Regression with Multiple Variables

m = 학습 예제의 개수

n = Features의 개수

<img src="https://user-images.githubusercontent.com/36468143/107387424-25b6a700-6b38-11eb-9601-cce7dc02c7fa.png" width="30px">
 = 모든 feature의 벡터값, 트레이팅 셋의 인덱스
<p>
<img src="https://user-images.githubusercontent.com/36468143/107387365-16cff480-6b38-11eb-9b9b-51ae1b88e5a0.png" width="30px">
 = j번째 feature의 i번째 트레이닝 값
<p><br><p>

- feature가 n개이면 다음과 같이 가설함수를 만들수 있다. (x0=1 이므로 쎄타0에는 x를 생략할수있다.)

<img src="https://user-images.githubusercontent.com/36468143/107388792-88f50900-6b39-11eb-82a9-3dfd292a6ae1.png" width="400px">

- 벡터로 나타내면 다음과 같이 표현할 수 있다.

<img src="https://user-images.githubusercontent.com/36468143/107389218-f43edb00-6b39-11eb-864c-9e54cb254fa0.png" width="400px">


# 비용함수(Cost function)

θ를 n+1차원의 벡터로 표기하면 비용함수는 다음과 같다.

<img src="https://user-images.githubusercontent.com/36468143/107392259-d58e1380-6b3c-11eb-8a8f-ded8e9d9ac5c.png" width="300px">


# 기울기 하강(Gradient Descent for Multiple Variables)

n>=1 일때 

<img src="https://user-images.githubusercontent.com/36468143/107392561-2a318e80-6b3d-11eb-8a58-6d2730a35b42.png" width="400px">

축약하면 다음과 같이 표현할수있다.

<img src="https://user-images.githubusercontent.com/36468143/107392964-901e1600-6b3d-11eb-8cae-367d100cb297.png" width="500px">


# Feature scaling

**idea : feature의 크기를 같게 만들어라.**

- 서로 다른 feature의 범위가 같다면 gradient descent는 더 빠르게 수렴할 수 있다.
- 각 feature의 범위 차이가 크다면 cost function의 모양은 길쭉한 타원모양이 된다.
- 이 cost function에 gradient descent를 적용한다면, gradient는 오랜 시간 동안 앞 뒤로 진동하며 엄청난 시간이 지나고 나서야 마침내 최소값에 도달할 것이다.

<img src="https://user-images.githubusercontent.com/36468143/107524054-b5238f00-6bf8-11eb-9e0b-7f963a6c034f.png" width="700px">

- feature를 0에서 1 사이값이 되도록 나눠주면 cost function이 원에 가까운 모양이되고 올바른 방향으로 최솟값을 찾아갈수있다.

# Mean normalization

**모든 feature가 대략 -1에서 +1사이의 범위가 되도록 한다.** (대충 -1과 +1의 근사값이면 어느 값이던 상관없다. 100이나 0.0001같이 너무 크거나 작으면 안됌)

<img src="https://user-images.githubusercontent.com/36468143/107647747-d6e74980-6cbe-11eb-9290-159d604805a1.png" width="200px">

- x - 평균값 / (최댓값 - 최솟값)

# Quiz
<img src="https://user-images.githubusercontent.com/36468143/107647567-a6071480-6cbe-11eb-8319-5106ca1ec5df.png" width="700px">


# Gradient Descent Tips
- Debugging gradient descent
  - J(θ)의 값은 매 반복마다 감소해야 한다.
  - 그래프를 그려서 적절한 속도로 감소하는 그래프가 나오는지 확인해보면 Gradient Descent가 잘 동작하는지 알수있다.

- learning rate 알파를 정하는 방법
  - learning rate 알파가 적절하게 작을 때 J(θ)는 매 반복마다 감소한다. 따라서 감소하지 않는다면 알파가 너무 크다는 것이고 알파를 줄이면 된다.
  - 알파가 너무 작으면 Gradient Descent가 천천히 수렴한다.
  - 응교수의 추천 알파값 : 0.001, 0.003, 0.01, 0.03, 0.1, 0.3 1 등 3배씩 늘려가며 테스트, 각 알파마다 매 반복 횟수에 따른 J(θ) 그래프를 그리고 빠르게 감소하는 알파값을 선택한다. (+ 가장 작은 알파, 가장 큰 알파를 찾은 뒤 가장 큰 알파에서 하나 작은 알파를 선택한다.)

알파가 너무 큰경우 cost function

<img src="https://user-images.githubusercontent.com/36468143/107657919-f84d3300-6cc8-11eb-9aa7-206cfea36cba.png" width="700px">


# Features and Polynomial Regression

### Feature를 간단하게 선택하는 방법
- 여러개의 feature를 하나로 합칠 수 있다. (ex: 집의 길이와 폭을 곱해 하나의 피쳐로 만든다.)

### 다항회귀(Polynomial Regression)
- 집의 크기를 예측할때 2차함수를 사용하면 증가했다가 다시 감소하는 그래프가 되므로 적합하지 않다.
- 3차식으로 만들면 집값이 상승하는 결과를 만들수있다.
- 3차식을 만들기 위해 x를 집의 크기로 잡고 제곱, 3제곱을 해서 3개의 feature를 만들수있다.
- 이때 3 feature의 차이가 매우 커지므로 feature scaling이 중요하다. (x의 범위가 1 - 1000라면, x제곱은 1 - 1000000, x3제곱은 1 - 1000000000이 된다)

<img src="https://user-images.githubusercontent.com/36468143/107661604-c5a53980-6ccc-11eb-983f-ee00abd33d7d.png" width="700px">

- 제곱근 모델을 만들면 집값이 떨어지지는 않지만 평평해지는 더 나은 모델을 만들 수 있다.

<img src="https://user-images.githubusercontent.com/36468143/107662178-5a0f9c00-6ccd-11eb-9064-b352e0456d21.png" width="300px">



# Normal Equation
- J(θ)를 여러번 반복하여 최솟값을 찾는 Gradient Descent와는 달리 
- Normal Equation을 사용하면 θ의 최적값을 한번에 계산할수있다.

<img src="https://user-images.githubusercontent.com/36468143/107665267-a14b5c00-6cd0-11eb-95c0-fabc1db9181f.png" width="700px">

# Gradient Descent vs Normal Equation
- Normal Equation을 사용하면 Feature scaling과 알파가 필요없고 반복이 없다.
- 전치행렬 계산을 위해 n^3의 시간이 필요하기 때문에 시간이 오래걸린다.
- 응교수의 추천 feature 개수 n : 1000 까지는 Normal Equation이 빠르다. 10000까지는 계산할수 있지만 느리다.

# 역행렬이 없는 경우(Normal Equation Noninvertibility)
- 역행렬이 존재하지 않는 경우가 존재할수있는데 octave에서는 pinv 함수에서 역행렬이 없는경우도 알아서 계산해줘서 문제없다.
- 역행렬이 없는 경우 : 불필요한 feature가 잘못 설정된 경우, feature가 학습수보다 클때.
