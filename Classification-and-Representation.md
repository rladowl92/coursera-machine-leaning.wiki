목차
- [이진 분류 문제(Binary Classification)](#이진-분류-문제Binary-Classification)
- [Hypothesis](#Hypothesis)
- [Decision Boundary](#Decision Boundary)


# 이진 분류 문제(Binary Classification)
```
0 : negative class
1 : positive class
```
- 악성 종양이 발견된 경우를 1이라고 할수있음. (하지만 반대로 사용해도 상관은 없다)

```
- 회귀 문제(regression)
'연속'적인 결과값을 예측함

- 분류 문제(classification)
'이산'적인 결과값을 예측함
```
- 분류 문제(classification)는 우리가 예측하려는 값이 적은 수의 이산 값만 취한다는 점을 제외하면 회귀 문제(regression)와 같다.
- 이진 분류 문제(Binary Classification): y가 0과 1의 두 값만 가질 수 있음. -> logistic regression 사용가능.

### logistic regression
- y가 0과 1의 이산적인 값을 가지는 분류 문제(classification)이다. (이름때문에 회귀 문제(regression)로 헷갈리지 말것!)
<img src="https://user-images.githubusercontent.com/36468143/108642667-05003100-74ea-11eb-80b5-c181c2ad2d1b.png" width="200px">



# Hypothesis

### Sigmoid Function == Logistic Function

- sigmoid function은 0과 1로 수렴하는 그래프를 가지며 g로 표현한다.
![image](https://user-images.githubusercontent.com/36468143/108643230-fc5d2a00-74ec-11eb-8c85-314f0c0c47bf.png)

- h(x)를 P(y=1|x;Θ)로 표현할 수 있다. x의 특성을 가질때 파라미터 Θ에 대해 y가 1일 확률을 나타낸다.
- y가 0일 확률과 1일 확률들은 합이 반드시 1이 된다.

<img src="https://user-images.githubusercontent.com/36468143/108643256-26aee780-74ed-11eb-8eaa-131428a11c0a.png" width="400px">


# Decision Boundary 
- y가 1일 확률을 계산하려면 h의 값이 0.5보다 크거나 같도록 방정식을 만들면된다.
```
hθ(x)≥0.5 → y=1
hθ(x)<0.5 → y=0
```

- Logistic Function은 입력이 0보다 크거나 같을때 출력이 0.5보다 크거나 같다.
```
g(z)≥0.5 when z≥0

hθ(x)=g(θTx)≥0.5 when θTx≥0

θTx≥0 ⇒ y=1
θTx<0 ⇒ y=0
```




