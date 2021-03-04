목차
- [Non-linear classification example: XOR/XNOR](#non-linear-classification-example-xorxnor)
- [AND](#AND)
- [OR](#OR)
- [XNOR](#XNOR)
- [Multiclass Classification](#Multiclass-Classification)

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

# NOT
- NOT 결과를 만들기 위해 부정하려는 변수 앞에 큰 - 가중치를 두면된다.
<img src="https://user-images.githubusercontent.com/36468143/109923891-cac13b80-7d02-11eb-80ea-55e3fb75ada9.png" width="600px">

# XNOR
- 다음과 같이 세가지 유닛을 합쳐서 XNOR를 만들수 있다.

<img src="https://user-images.githubusercontent.com/36468143/109951507-1c78be80-7d21-11eb-9723-2b10bc5ef5af.png" width="200px">

- hidden layer의 결과를 한번더 OR 하여 최종 h(x)를 구할수있다.

<img src="https://user-images.githubusercontent.com/36468143/109949130-5bf1db80-7d1e-11eb-8f4c-43ad29fd292b.png" width="600px">



# Multiclass Classification
- 자동차의 종류 분류 (자동차가 아닌것, 자동차, 오토바이, 트럭) : y= 4차원의 벡터가 됌.
<img src="https://user-images.githubusercontent.com/36468143/109953953-1506e480-7d24-11eb-8611-fe8b3abea825.png" width="700px">

- 결과는 다음과 같이 나타난다.
<img src="https://user-images.githubusercontent.com/36468143/109954233-70d16d80-7d24-11eb-8d83-7bf1655195c9.png" width="200px">
