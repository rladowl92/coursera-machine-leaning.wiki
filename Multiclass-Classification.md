목차
- [Multiclass Classification](#Multiclass-Classification)



# Multiclass Classification
결과값이 여러개 인 경우
- 이메일 분류 : work, friends, family, hobby (y=1,2,3,4)
- 병원 진단 : 이상없음, 감기, 독감 (y=1,2,3)
- 날씨 : 맑음, 눈, 비, 구름 (y=1,2,3,4)

# One-vs-all(One-vs-rest)
- 하나의 결과값을 양의 클래스로 배정하고 나머지를 음의 클래스로 구분한다.
- 이런식으로 각 결과값마다 h(x)를 만든다.
<img src="https://user-images.githubusercontent.com/36468143/108925518-1e3ae600-7680-11eb-9acf-0f832382974c.png" width="600px">

- logistic regression를 사용하여 Multiclass Classification을 하는 방법
- 세 개의 h를 만들고 새로운 x에 대해 전부 돌려 보고 최대값이 나온 클래스 i를 고르면 된다.
