목차
- [Non-linear classification example: XOR/XNOR](#non-linear-classification-example-xorxnor)
- [AND](#AND)
- [OR](#OR)

# Non-linear classification example: XOR/XNOR
- 0 또는 1의 값만 갖는 x1과 x2가 있다.
- x1 XNOR x2는 x1이나 x2가 아니라는 것을 의미한다.

<img src="https://user-images.githubusercontent.com/36468143/109919291-c6ddeb00-7cfb-11eb-9b0f-f127f63daa3d.png" width="600px">


# AND
- 좀더 간단한 예제부터 보자. 다음은 AND 연산이다. y = x1 AND x2

<img src="https://user-images.githubusercontent.com/36468143/109920846-41a80580-7cfe-11eb-87ca-862543c1f5b9.png" width="600px">

- bias unit을 추가하고 각 파라미터에 가중치를 추가했다.
- sigmoid 함수를 그려서 x1 과 x2에 0과 1을 대입한다.
- 진리표를 작성하여 신경망이 계산하는 논리 함수가 무엇인지 파악할 수 있다.

# OR
- 다음은 OR 함수를 계산하는 네트워크이다.
<img src="https://user-images.githubusercontent.com/36468143/109922455-b54b1200-7d00-11eb-8f94-ced99bef1b94.png" width="600px">

