### 목차
- [다변량 선형회귀](#다변량-선형회귀Linear-Regression-with-Multiple-Variables)


# 다변량 선형회귀(Linear Regression with Multiple Variables)

m = 학습 예제의 개수

n = Features의 개수

![image](https://user-images.githubusercontent.com/36468143/107387424-25b6a700-6b38-11eb-9601-cce7dc02c7fa.png)
 = 모든 feature의 벡터값, 트레이팅 셋의 인덱스

![image](https://user-images.githubusercontent.com/36468143/107387365-16cff480-6b38-11eb-9b9b-51ae1b88e5a0.png)
 = j번째 feature의 i번째 트레이닝 값


feature가 n개이면 다음과 같이 가설함수를 만들수 있다. (x0=1 이므로 쎄타0에는 x를 생략할수있다.)

![image](https://user-images.githubusercontent.com/36468143/107388792-88f50900-6b39-11eb-82a9-3dfd292a6ae1.png)

벡터로 나타내면 다음과 같이 표현할 수 있다.

![image](https://user-images.githubusercontent.com/36468143/107389218-f43edb00-6b39-11eb-864c-9e54cb254fa0.png)


# 비용함수(Cost function)

θ = n+1차원의 벡터
