


# Neuron model : logistic unit
- 다음은 하나의 뉴런이 동작하는 방식을 단순하게 표현한 모델이다.

<img src="https://user-images.githubusercontent.com/36468143/109458132-90a42f80-7a9f-11eb-8c63-d3cc3dc70b28.png" width="700px">

- 뉴런은 x1,x2,x3를 입력받아 어떤 계산을 하고 output wire에 출력한다.
- x0는 bias unit or bias 뉴런이라고 부름. 가독성을 위해 생략하기도 함. (x0=1)
- 인공신경망에서는 이것을 뉴런 또는 sigmoid 인공뉴런 (artificial neuron with a sigmoid) 또는 logistic activation 함수 이라고 부른다.
- theta(=파라미터)는 모델의 가중치(weights)라고 표현하기도 한다.