목차
- [Advanced optimization](#Advanced-optimization)
- [Unrolling Parameters](#Unrolling-Parameters)


# Advanced optimization
<img src="https://user-images.githubusercontent.com/36468143/111016954-025f7000-83f4-11eb-88af-e2fcabfb2a61.png" width="700px">

- cost function과 initial theta를 fminunc의 입력으로 넘겨줄때 theta 값은 벡터여야한다.
- 하지만 신경망에서 매개변수는 벡터가 아니고 행렬이다.
- 행렬을 벡터로 풀어내는 방법에 대해 설명한다.

# Unrolling Parameters
<img src="https://user-images.githubusercontent.com/36468143/111021126-912cb680-840d-11eb-883c-8b9d42cbf647.png" width="700px">

- reshape 명령어를 사용해 theta1로 모양을 변경할 수 있다. (n개의 요소를 가져와서 행렬로 변환)
- theta1에는 10*11 행렬이므로 110개의 요소가 있다.
- theta3은 마지막 11개의 요소를 꺼내서 reshape 한다.

<img src="https://user-images.githubusercontent.com/36468143/111021376-1a90b880-840f-11eb-80ad-4ae64be258d2.png" width="700px">

# Gradient Checking
- 미분을 계산하기 위해 순전파와 역전파를 했다.
- 그러나 여기에 버그가 생길수 있어서 Gradient Checking을 한다.
