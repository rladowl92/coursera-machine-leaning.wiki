### 목차
- [기울기하강](#기울기하강Gradient-Descent-Algorithm)
- [선형회귀의 기울기하강](#선형회귀의-기울기하강Gradient-Descent-for-Linear-Regression)
- [Quiz](#Quiz)
- [알파값](#알파값)
- [볼록함수](#볼록함수Convex-Function)
- [집단기울기하강](#집단-기울기-하강Batch-Gradient-Descent)

# 기울기하강(Gradient Descent Algorithm)
다음은 J(θ0,θ1)의 등고선그래프이다.

cost가 가장 낮은 지역을 찾기위해 임의의 지점에서 출발하여 가장 짧은 경로를 탐색하는 과정이다.

시작지점에 따라 다른 지역 최솟값에 도달할 수 있다.
 
![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/bn9SyaDIEeav5QpTGIv-Pg_0d06dca3d225f3de8b5a4a7e92254153_Screenshot-2016-11-01-23.48.26.png?expiry=1612396800000&hmac=BrJQ0jOJarBHO4DKsVMpkJC43CdC86JpYIRneJ5CEcE)

기울기 하강 알고리즘은 다음과 같이 표현한다. (알파는 훈련비율, 그 옆은 미분계수)

![image](https://user-images.githubusercontent.com/36468143/106574757-a72d9880-657e-11eb-8db7-827b49ef2246.png)

여기서 := 는 대입 연산자이다. (= 는 비교연산자)


# 선형회귀의 기울기하강(Gradient Descent for Linear Regression)

![image](https://user-images.githubusercontent.com/36468143/106574837-c0cee000-657e-11eb-9d8a-5025bbb5ed10.png)

θ0과 θ1은 동시에 업데이트 되어야한다.

업데이트 된 θ0을 θ1에 적용해서 계산할 경우 완전히 다른 결과가 나온다.

# Quiz
![image](https://user-images.githubusercontent.com/36468143/106576568-a5fd6b00-6580-11eb-9328-a7ea28defc59.png)

θ0=1, θ1=2

θ0 = θ0 + √θ0θ1 = 1+√2

θ1 = θ1 + √θ0θ1 = 2+√2



J(θ1)의 그래프를 보자.

![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/SMSIxKGUEeav5QpTGIv-Pg_ad3404010579ac16068105cfdc8e950a_Screenshot-2016-11-03-00.05.06.png?expiry=1612396800000&hmac=EU4lmW_qQT7_8uYUTKTp-NwW_SOoj-mw6UL09y9R25U)

기울기(탄젠트 값)를 구해주는게 미분계수이다.

미분 계수가 양수이면 θ1는 감소하고 미분계수가 음수이면 θ1는 증가하여 결국 가장 낮은 지점으로 가게된다.

# 알파값

![image](https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/UJpiD6GWEeai9RKvXdDYag_3c3ad6625a2a4ec8456f421a2f4daf2e_Screenshot-2016-11-03-00.05.27.png?expiry=1612396800000&hmac=HUYvXmtlCpWl3f8rzLcJ5e7PHredmUJNveg8F5sL0EE)

알파값이 너무 작으면 기울기 하강이 너무 느려지고 알파값이 너무 커지면 최솟값으로부터 오히려 멀어지게 된다.

<img src=https://user-images.githubusercontent.com/36468143/106603021-203de780-65a1-11eb-8379-b47d3aa2b6d7.png width=50%>

미분계수가 기울기를 의미하므로 최솟값에 가까워 질수록 기울기가 줄어들고, 기울기가 줄어들면 미분계수가 0에 가까워지므로 다음 스텝이 점점 짧아진다.

따라서 알파값을 줄일 필요가 없다.

지역최적값에 도달했다면 기울기는 0이 되고 미분계수가 0이므로 알파값은 0이 곱해져서 파라미터에 아무 영향을 끼칠수없다.

# 볼록함수(Convex Function)
선형회귀에서는 항상 이런 볼록함수만 나온다.

![image](https://user-images.githubusercontent.com/36468143/106605905-c63f2100-65a4-11eb-9248-4b3ba6511bdd.png)

따라서 기울기 하강은 항상 전역 최적값을 향하게 된다. (지역 최솟값x)


# 집단 기울기 하강(Batch Gradient Descent)
모든 기울기 하강의 단계를 포함한것


