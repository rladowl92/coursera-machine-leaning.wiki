목차
- [Cost fucntion](#Cost-function)
- [Simplified Cost Function](#Simplified-Cost-Function)
- [Gradient Descent](#Gradient-Descent)
- [Advanced Optimization](#Advanced-Optimization)


<img src="https://user-images.githubusercontent.com/36468143/108783976-b5853800-75b1-11eb-9a0a-6fa775f6da71.png" width="700px">

- 기존의 선형회귀(linear regression)에서 사용했던 cost function은 h(x)가 볼록함수(convex function)가 되었는데
- logistic regression에서는 h(x)가 비볼록함수(non-convex function)가 되므로 최솟값을 찾지 못한다.


# Cost function
- logistic regression의 cost function

<img src="https://user-images.githubusercontent.com/36468143/108784673-427cc100-75b3-11eb-9e1c-3e48f8ff837f.png" width="400px">


- -log z 를 만들기 위해 log z 를 뒤집고 y의 범위를 0~1로 짜르면 다음과 같은 그래프가 나온다.

<img src="https://user-images.githubusercontent.com/36468143/108784761-6b9d5180-75b3-11eb-89e8-e6d3b3a8afdd.png" width="650px">
<img src="https://user-images.githubusercontent.com/36468143/108785619-211cd480-75b5-11eb-8345-52673c834264.png" width="250px">

- y=1인 경우 가설을 정확하게 예측한다면 h(x)=1이고 cost=0이 된다.
- 반대의 경우 비용은 무한대가 된다.
<img src="https://user-images.githubusercontent.com/36468143/108785007-ecf4e400-75b3-11eb-82ea-5bfd1fc90544.png" width="400px">


# Simplified Cost Function

- y=0,1 일때의 두 식을 다음과 같이 합칠 수 있다.
<img src="https://user-images.githubusercontent.com/36468143/108787051-4a8b2f80-75b8-11eb-8b55-a7d993fbbadf.png" width="500px">

- 이 식을 logistic regression의 cost function에 대입하면 다음과 같다.
- 이 cost function은 볼록함수의 특성을 갖기때문에 logistic regression을 적용할때 필수적인 방법이다.
<img src="https://user-images.githubusercontent.com/36468143/108787345-e5840980-75b8-11eb-9d73-0e796ff596ab.png" width="600px">

- 벡터화된 식은 다음과 같다.
<img src="https://user-images.githubusercontent.com/36468143/108787773-c5087f00-75b9-11eb-8789-2d57c6d72b07.png" width="400px">

# Gradient Descent
- 선형회귀(linear regression)와 업데이트 규칙은 동일하지만 hypothesis의 정의가 다르다.
<img src="https://user-images.githubusercontent.com/36468143/108788767-1d408080-75bc-11eb-8422-14d76cd26f33.png" width="300px">

- linear regression과 logistic regression의 h(x) 비교
<img src="https://user-images.githubusercontent.com/36468143/108789101-e159eb00-75bc-11eb-9624-e434641647bf.png" width="300px">


- 벡터화 식은 다음과 같다.
<img src="https://user-images.githubusercontent.com/36468143/108788967-87592580-75bc-11eb-888f-c6fcd96abf63.png" width="300px">


# Advanced Optimization
