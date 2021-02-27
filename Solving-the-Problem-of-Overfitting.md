목차
- [과적합(overfitting)](#과적합overfitting)
- [Addressing overfitting](#Addressing-overfitting)
- [정규화(regularization)](#정규화regularization)
- [Cost Function](#Cost-Function)
- [Regularized Linear Regression](#Regularized-Linear-Regression)
- [Normal Equation](#Normal-Equation)

# 과적합(overfitting)
- 많은 특성들이 존재할 때 가설이 학습용 데이터에서만 잘 맞고 새로운 데이터에 대한 일반화된 예측은 잘 못하는 경우.
- 일반화(generalized) : 가설이 새로운 데이터에도 얼마나 잘 맞는가?

<img src="https://user-images.githubusercontent.com/36468143/109310906-780dfc80-7888-11eb-8ed2-2457e1d36864.png" width="500px">

1차함수
- 과소적합(underfitting) = 알고리즘이 높은 편향(high bias), 강한 선입견(preconception)을 가지고 있다

2차함수
- 잘 맞는다.

4차함수
- 과적합(overfitting) = 알고리즘이 높은 분산(high variance)을 가지고 있다.


# Addressing overfitting
특성이 많은데 데이터가 충분하지 않은 경우 과적합 문제가 발생할 수 있다.
해결방안
1. 특성의 개수를 줄인다.
- 직접 남기거나 버릴 특성을 선택한다.
- 모델선택 알고리즘을 사용하여 자동으로 특성을 선택한다.
- 단점: 필요한 정보를 버리게 될수있다.

2. 정규화(regularization)
- 모든 특성들을 남기되 각각의 특성(쎄타값)들이 갖는 영향도를 줄인다.
(각 특성들이 예측에 작은 영향을 주는 경우 특성을 버리지 않아도 된다.)



# 정규화(regularization)

<img src="https://user-images.githubusercontent.com/36468143/109315972-75aea100-788e-11eb-8f58-2be7c1d373f3.png" width="700px">

- 쎄타3과 쎄타4의 영향도를 작게 만들기 위해 1000쎄타3과 1000쎄타3를 더한다.
- 쎄타3과 쎄타4가 거의 0에 가까워지면 2차함수가 된다.

파라미터가 작은 값을 가지고 있다면
- 단순한 가설을 갖는다.
- 과적합 가능성이 적다.


# Cost Function

<img src="https://user-images.githubusercontent.com/36468143/109317926-95df5f80-7890-11eb-9cd2-e5b226c599b6.png" width="400px">

람다 : 정규화 파라미터

람다를 쓰는 목표
1. 학습 데이터에 잘 맞는 가설을 만든다.
2. 파라미터를 작은 값으로 유지한다.

- 정규화를 사용하면 2차함수가 아닌 곡선을 얻게된다.
- 람다를 너무 크게 설정하면 직선이 되버려서 과소적합이 될수있다. 람다의 크기를 줄여서 해결 할 수있다.
- 정규화가 잘 잘동하려면 람다도 잘 선택해야한다.


# Regularized Linear Regression
<img src="https://user-images.githubusercontent.com/36468143/109375373-9d8a1d00-78ff-11eb-9066-dfe3432f0653.png" width="700px">

- theta0은 정규화에서 제외한다.
- thetaj에 1보다 약간 작은 값을 곱한다. -> thetaj를 축소시키는 효과를 얻을 수 있다.


# Normal Equation

<img src="https://user-images.githubusercontent.com/36468143/109390151-30a07280-7953-11eb-8e7e-377d0c0907fe.png" width="300px">

- L은 (n+1)×(n+1)차원의 단위행렬(identity matrix)이다.
- m < n이면 X'*X는 비가역적이지만 λ*L을 더하면 역행렬을 만들수있게된다.

<img src="https://user-images.githubusercontent.com/36468143/109390079-db646100-7952-11eb-97db-871570477c72.png" width="600px">

- 비가역성(non-invertibility) 또는 단수(singular) : 특성보다 예제가 더 적은 경우.  (정규화를 하면 해결됌)


# Regularized Logistic Regression

<img src="https://user-images.githubusercontent.com/36468143/109390807-06e94a80-7957-11eb-9402-37525f1402dc.png" width="700px">

- theta0은 그대로, theta1 부터 정규화식을 추가한다.