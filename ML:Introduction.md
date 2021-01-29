### 목차
- [머신러닝이란?](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#머신러닝이란?)
- [지도학습](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#지도학습(Supervised-Learning))
  - [회귀문제](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#회귀-문제(regression))
  - [분류문제](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#분류-문제(classification))
- [비지도학습](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#비지도학습(Unsupervised-Learning))
  - [클러스터링 알고리즘](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#클러스터링-알고리즘(Clustering))
  - [칵테일파티 알고리즘](https://github.com/rladowl92/coursera-machine-leaning/wiki/ML:Introduction#칵테일-파티-알고리즘(non-clustering))

# 머신러닝이란?

**Tom Mitchell의 정의**(Carnegie Mellon 대학교수)
```
프로그램이 일정 수준의 작업 성능(P)을 가지고 작업(T)을 수행한다고 할때, 경험(E)이 증가함에 따라 작업(T)을 수행하는 성능(P)이 향상될 수 있다. 
이때 프로그램이 경험(E)으로부터 학습(learn)을 했다고 표현한다.
```

> ex1) 체스 게임
- 경험(E) = 같은 게임을 수만번 반복하는 과정
- 작업(T) = 게임을 수행하는 행위
- 성능(P) = 프로그램이 다음판에 새로운 상대를 이길 확률


> ex2) 스팸 메일 분류 프로그램
- 경험(E) = 컴퓨터가 신고된 스팸메일을 관찰하는 행위
- 작업(T) = 스팸메일을 선별/신고하기
- 성능(P) = 정확하게 분류된 메일의 비율


# 지도학습(Supervised Learning)
```
알고리즘에 '정답'이 포함되어 있는 데이터를 제공함
```
지도 학습은 다음 두가지 문제로 나뉜다.

## 회귀 문제(regression)
```
'연속'적인 결과값을 예측함
```

> ex) 가격, 나이, 개수
- 주택의 크기에 따라 가격을 예측하는 문제
- 수천개의 물건을 3개월안에 몇개나 팔릴지 예측하는 문제
- 사진으로 나이를 예측하는 문제

## 분류 문제(classification)
```
'이산'적인 결과값을 예측함
```

> ex) 1 또는 0, yes 또는 no
- 종양의 크기에 따라 악성일 가능성을 예측하는 문제
- 계정의 해킹 여부를 예측하는 문제
- 신용에 따라 대출 승인/거절 여부를 예측하는 문제


# 비지도학습(Unsupervised Learning)
```
데이터 집합에 대한 정답이 없음
```
결과가 어떻게될지 모르는 상태에서 문제에 접근함

주어진 데이터 집합으로 무엇을 할지, 데이터가 무엇인지 알 수 없다.

## 클러스터링 알고리즘(Clustering)
```
비슷한 데이터끼리 분류 하는것
```
> ex) 구글 뉴스, 시장 세분화
- 연관성있는 기사들끼리 묶어서 보여줌
- 사람들을 유전자에 따라 서로 다른 타입으로 분류한다.
- 소셜 네트워크 분석(아는 사람들의 그룹을 찾아줌)

## 칵테일 파티 알고리즘(Non-clustering)
```
복잡한 데이터 구조를 찾아내는 것
```
> ex) 개별 음성, 음악 식별
- 서로 다른 거리에 있는 두 사람의 목소리를 분류
- 음악과 사람의 목소리를 분류

작성중... 