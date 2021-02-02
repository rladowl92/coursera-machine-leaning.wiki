### 목차
- [표기법](#표기법)
- [가설함수](#가설함수Hypothesis-Function)
- [비용함수](#비용함수Cost-Function)
- [Quiz](#Quiz)
- [등고선 그래프](#j%CE%B80%CE%B81%EC%9D%98-%EB%93%B1%EA%B3%A0%EC%84%A0-%EA%B7%B8%EB%9E%98%ED%94%84contour-plot)

# 표기법
- m : 학습 예제의 수
- x : 입력값 (feature)
- y : 출력값/목표값
- x(i), y(i) : i번째 학습 예제 (위첨자로 표시)
- h : 가설(Hypothesis), x에서 y까지의 지도

# 가설함수(Hypothesis Function)
다음은 가장 기본적인 선형함수이다.

![image](https://user-images.githubusercontent.com/36468143/106346816-26ac3500-62fd-11eb-89c0-07294c3fe775.png)

- 단일변량 선형회귀(Linear Regression with One Variable) : 하나의 값 x로 모든 가격을 예측함. 

h(θ) function: θ0=2, θ1=2 이면 hθ(x)=2+2x 이다.

# 비용함수(Cost Function)
비용함수를 사용하면 주어진 데이터에 가장 가까운 일차함수 그래프를 알아낼 수 있다.​

![image](https://user-images.githubusercontent.com/36468143/106372782-8c102c80-63b6-11eb-8bb3-515903ca4c59.png)

예측된 값과 실제 값의 차의 제곱의 합, 계산을 쉽게하기위해 1/2m을 곱함(어떤 값의 반을 최소화하는 것은 θ0,θ1값을 최소화 하는것과 같다)

비용함수는 오차함수의 제곱이라고도 불린다.

목표 : 비용함수의 값을 최소화 



***

# Quiz)
![image](https://user-images.githubusercontent.com/36468143/106426525-1c2e9e80-64a9-11eb-80bd-34688ac14793.png)
![image](https://user-images.githubusercontent.com/36468143/106426562-2e104180-64a9-11eb-879a-7dbbfe65c5d1.png)

J(0)= (1-0)^2 + (2-0)^2 + (3-0)^2 = 1+4+9 = 14/2*3 = **14/6**


***
### J(θ)의 그래프

![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/fph0S5tTEeajtg5TyD0vYA_9b28bdfeb34b2d4914d0b64903735cf1_Screenshot-2016-10-26-01.09.05.png?expiry=1612310400000&hmac=rzDhLUDkK4JwFIxQCqlZ5Tq0BJq-BNP_mZQL77lRdL4)
* cost function 의 최소값이 1이므로  θ=1

# 등고선 그래프(Contour Plot)
가설함수의 파라미터가 2개가 되면 (2차함수) 비용함수의 그래프는 등고선그래프로 표현할수있다.

J(θ0,θ1)의 등고선 그래프

![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/26RZhJ34EeaiZBL80Yza_A_0f38a99c8ceb8aa5b90a5f12136fdf43_Screenshot-2016-10-29-01.14.57.png?expiry=1612310400000&hmac=7JYEGDZ5cCebKrY-rKZ9tmNMmMUayoRPhnm7xy3TEWc)

J함수의 높이는 cost를 나타내며, 같은 라인이면 같은 cost를 갖는다.

![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/hsGgT536Eeai9RKvXdDYag_2a61803b5f4f86d4290b6e878befc44f_Screenshot-2016-10-29-09.59.41.png?expiry=1612310400000&hmac=eP7tL2i5G_uaupL-ok4V9CLXjaQpyIHlDSsNEgU1HZk)

θ0=250과 θ1=0.12은 cost function 그래프에서 원의 가장 안쪽에 있어서 최솟값과 가까워졌다.

이 파라미터를 적용한 h(x)에서 각 점들과 가설함수의 차이의 제곱의 합이 가장 최솟값이 되는 것을 알수있다.