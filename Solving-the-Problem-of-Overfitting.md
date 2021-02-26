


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