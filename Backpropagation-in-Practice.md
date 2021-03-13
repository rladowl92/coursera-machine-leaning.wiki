목차
- [Advanced optimization](#Advanced-optimization)
- [Unrolling Parameters](#Unrolling-Parameters)


# Advanced optimization
<img src="https://user-images.githubusercontent.com/36468143/111016954-025f7000-83f4-11eb-88af-e2fcabfb2a61.png" width="700px">

- cost function과 initial theta를 fminunc의 입력으로 넘겨줄때 theta 값은 벡터여야한다.
- 하지만 신경망에서 매개변수는 벡터가 아니고 행렬이다.
- 행렬을 벡터로 풀어내는 방법에 대해 설명한다.

# Unrolling Parameters