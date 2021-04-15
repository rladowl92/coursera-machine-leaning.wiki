목차
- [Deciding What to Try Next](#Deciding-What-to-Try-Next)



### Deciding What to Try Next
- 피쳐를 선택할때 대부분 감으로 하게되는데 많은 시간을 들여 데이터를 수집하더라도 실제로 돌려보면 잘못된 피쳐인 경우가 많다.
- 머신러닝 진단(machine learning diagnostics)을 수행하여 머신러닝 알고리즘이 작동할지 미리 확인할 수 있고 알고리즘의 성능을 향상시키는 법을 알 수 있다.
- 진단을 구현하고 수행하는데 많은 시간이 소요될 수 있지만 잘못된 데이터를 수집하는데 더 많은 시간을 들이는걸 방지할 수 있다.


### Evaluating a Hypothesis
- 가설이 교육 세트에 overfit 되는것을 알기 위한 방법으로 학습 데이터와 테스트 데이터를 7:3 비율로 나눌 수 있다.
- 데이터에 순서가 있다면 학습 데이터와 테스트 데이터를 나눌때 순서를 랜덤하게 섞어야한다.
- 그리고 만들어진 가설에 테스트 세트를 넣어 오차를 계산한다.

- linear regression에서의 오차계산

<img src="https://user-images.githubusercontent.com/36468143/114576432-1974d480-9cb6-11eb-8e42-af984c4e2122.png" width="400px">

- classification의 오차계산 (0/1 misclassification error 라고도 함) : 결과가 0.5를 기준으로 0 또는 1이되기 때문에 그 평균값을 구한다.
 
<img src="https://user-images.githubusercontent.com/36468143/114577613-1af2cc80-9cb7-11eb-9cdd-8d0d53d06b23.png" width="400px">


### Model Selection and Train/Validation/Test Sets
