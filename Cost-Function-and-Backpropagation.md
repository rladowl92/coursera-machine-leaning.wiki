목차
- [Neural Network(Classification)](#Neural-NetworkClassification)
- [Cost Function](#Cost-Function)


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

# Cost Function
