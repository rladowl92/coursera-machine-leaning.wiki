### 목차
- [행렬과 벡터](#행렬과-벡터Matrices-and-Vectors)
- [행렬의 덧셈과 곱셈](#행렬의-덧셈과-곱셈Addition-and-Scalar-Multiplication)
- [행렬과 벡터의 곱셈](#행렬과-벡터의-곱셈-Matrix-Vector-Multiplication)
- [행렬간의 곱셈](#행렬간의-곱셈Matrix-Matrix-Multiplication)
- [행렬곱의 속성](#행렬곱의-속성Matrix-Multiplication-Properties)
  - [항등 행렬](#항등-행렬identity-matrix)
- [역행렬과 전치행렬](#역행렬과-전치행렬Inverse-and-Transpose)
  - [역행렬](#역행렬Inverse)
  - [전치행렬](#전치행렬Transpose)

# 행렬과 벡터(Matrices and Vectors)
<img src="https://user-images.githubusercontent.com/36468143/106710982-2cc24e80-663a-11eb-8e86-c6348166ff4c.png" width="500px">

- 행렬(Matrice)의 크기는 "세로 x 가로" 로 나타낸다.

<img src="https://user-images.githubusercontent.com/36468143/107149860-62e73180-699e-11eb-8229-6e70fcb4a5e1.png" width="500px">

- 행렬의 원소는 A(ij) i행, j열로 나타낸다.

<img src="https://user-images.githubusercontent.com/36468143/107149931-ae014480-699e-11eb-9ecf-95c9d88ed8ef.png" width="200px">

- 하나의 열 만을 가진 행렬을 벡터(Vector)라고 한다.

# 행렬의 덧셈과 곱셈(Addition and Scalar Multiplication)
<img src="https://user-images.githubusercontent.com/36468143/107150080-6333fc80-699f-11eb-819f-7cb5bceaed67.png" width="500px">

- 행렬의 덧셈은 같은 크기의 행렬에서만 가능하며, 각 행열에 해당하는 원소끼리 더한다.

<img src="https://user-images.githubusercontent.com/36468143/107150177-ddfd1780-699f-11eb-8a8d-92848729f42f.png" width="500px">

- 스칼라(Scalar)는 실수를 의미한다.
- 행렬과 스칼라의 곱셈은 교환법칙이 성립하며, 행렬의 모든 원소에 해당 실수를 곱하거나 나누면된다.

# 행렬과 벡터의 곱셈 (Matrix-Vector Multiplication)

<img src="https://user-images.githubusercontent.com/36468143/107150449-2b2db900-69a1-11eb-9aa1-620da4945fa5.png" width="500px">

- 행렬의 행과 백터의 열에 대응하는 숫자를 각각 곱해서 더한다.
- 3x2 행렬 곱하기 2x1 벡터는 3x1 벡터가 된다.
- mxn 행렬 곱하기 nx1 벡터는 mx1 벡터가 된다.

<img src="https://user-images.githubusercontent.com/36468143/107150808-0cc8bd00-69a3-11eb-98ef-ba41f18412a4.png" width="500px">

- 행렬과 벡터의 곱셈을 집 가격을 예측하는 가설함수에도 사용할 수 있다.
- 결과로는 4차원 벡터가 나오며, 집들의 예측 가격을 나타내는 행렬 Y로 사용할 수 있다.


# 행렬간의 곱셈(Matrix-Matrix Multiplication)
<img src="https://user-images.githubusercontent.com/36468143/107151101-33d3be80-69a4-11eb-8a2a-c1a035ecde9c.png" width="500px">

- 2x3 행렬 곱하기 3x2 행렬의 결과는 2x2 행렬이 된다.
- mxn 행렬 곱하기 nxo 행렬의 결과는 mxo 행렬이 된다.
- 행렬간의 곱셈은 앞행열의 열(n)과 뒤행렬의 행(n)의 크기가 반듯이 일치해야한다.

<img src="https://user-images.githubusercontent.com/36468143/107151422-dd677f80-69a5-11eb-8e20-cb47ab0b3071.png" width="500px">

- 4개의 집 값을 4개의 가설함수에 모두 적용할 수 있다.

# 행렬곱의 속성(Matrix Multiplication Properties)

- 행렬과 스칼라의 곱셈은 교환법칙이 성립한다.
- 행렬간의 곱셈은 교환법칙이 성립하지 않는다.
- 행렬간의 결합벅칙은 성립한다. (곱하는 순서 상관x)

### 항등 행렬(identity matrix)

<img src="https://user-images.githubusercontent.com/36468143/107151870-52d44f80-69a8-11eb-846e-6fa291b16fe8.png" width="500px">

- 항등값 : 어떠한 수 z에 대해서 다음수식을 만족한다. 1xz = zx1 
- 항등행렬 : IxA = AxI. I로 표시함. 대각선이 1이고 나머지는 0으로 채워져있다.
- 항등행렬과의 곱셈에서는 교환법칙이 성립한다.

# 역행렬과 전치행렬(Inverse and Transpose)
### 역행렬(Inverse)
<img src="https://user-images.githubusercontent.com/36468143/107152328-aba4e780-69aa-11eb-8f8d-8d62e8a98678.png" width="500px">

- 실수의 역수 : 3(-1) 은 1/3, 실수를 역수와 곱하면 항등원(1)이 된다. (단, 0은 역수를 가지지 않는다)
- 행렬과 역행렬을 곱하면 항등행렬이 된다.
- mxm 행렬만 역행렬을 가질 수 있다. (행과 열의 수가 같은 행렬을 정방행렬이라고 부른다)
- 모든 원소가 0으로 이루어진 행렬은 역행렬을 가지지 않는다.

### 전치행렬(Transpose)
<img src="https://user-images.githubusercontent.com/36468143/107152516-ba3fce80-69ab-11eb-877f-d9c02437033a.png" width="500px">

- 행과 열이 바뀐것
