목차
- [Cost fucntion](#Cost-function)
- [Simplified Cost Function](#Simplified-Cost-Function)
- [Gradient Descent](#Gradient-Descent)
- [편미분](#편미분)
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

# 편미분
Partial derivative of J(θ)

<img src="https://user-images.githubusercontent.com/36468143/108958260-14cc7080-76b6-11eb-8bc3-a69a5cab5360.png" width="500px">
<img src="https://user-images.githubusercontent.com/36468143/108958316-26ae1380-76b6-11eb-98fd-a01cd6300044.png" width="200px">


- 벡터화
<img src="https://user-images.githubusercontent.com/36468143/108957887-9243b100-76b5-11eb-9b49-51b998b77aad.png" width="300px">


# Advanced Optimization
최적화 알고리즘의 종류는 다음과 같다.
- Gradient Descent
- Conjugate gradient
- BFGS
- L-BFGS

Advanced Optimization의 장점
- 알파를 설정하지 않아도 된다.
- 최적의 알파를 자동으로 선택하므로 Gradient Descent보다 빠르게 수렴한다.

단점
- Gradient Descent보다 훨씬 복잡하다.

이런 알고리즘은 직접 개발하지말고 라이브러리를 사용하세요!

- cost function 함수는 j와 gradient 벡터를 반환한다.
```
function [jVal, gradient] = costFunction(theta)
  jVal = [...code to compute J(theta)...];
  gradient = [...code to compute derivative of J(theta)...];
end
```

<img src="https://user-images.githubusercontent.com/36468143/108924547-2db92f80-767e-11eb-8d22-3748e500eccf.png" width="400px">

<img src="https://user-images.githubusercontent.com/36468143/108924622-4e818500-767e-11eb-8555-c6119361e49f.png" width="600px">


- octave에서는 fminunc라는 Optimization 알고리즘을 제공한다.
- optimiset에서 Gradient Descent를 선택하고 파라미터를 받을것이며(on) 최대 반복횟수를 100으로 설정한다.
- fminunc의 매개변수로 @는 위에서 정의한 cost function의 포인터를 제공한다.
```
options = optimset('GradObj', 'on', 'MaxIter', 100);
initialTheta = zeros(2,1);
   [optTheta, functionVal, exitFlag] = fminunc(@costFunction, initialTheta, options);
```

