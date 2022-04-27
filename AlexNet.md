ILSVRC-2012에서 Top 5 error 15.4%로 1위를 차지한 모델

## Model Keypoint
* ReLU
* Dropout
* Multiple GPU
* Local Response Normalization
* Data Arguments (본 글에서는 생략)

## Model Architecture
2 way Parallel Model을 사용
* 5 CNN Layers (CNN with Max pooling & local response normalization)
* 2 Fully Connected Layers

<p align="center">
<img src="https://github.com/convinsight/ai-tech-study-archive/blob/main/kyubum/week4/img/Alexnet.png?raw=true" alt="" width="800px"/>
</p>


## ReLU
* 이전까지 모델에서 자주 사용되던 Tanh, Sigmoid 대신에 ReLU 함수를 사용  
* Gradient Descent에서 ReLU가 훨씬 더 빠른 수렴 속도를 보인다
  * ReLU(실선), Tanh(점선)

<p align="center">
<img src="https://media.vlpt.us/images/sasganamabeer/post/cf0dfa18-4cb0-4762-8a34-08e193d1e130/image.png" alt="" width="400px"/>
</p>

## Dropout
* 매 step마다 무작위 뉴런들을 비활성화 시켜서 학습 시키는 기법
* 비활성화 된 뉴런으로 인하여 step마다 다른 구조를 가지게 되면서 뉴런 간의 의존성이 감소하는 효과
* 뉴런간 의존성이 감소하면서 더 Robust한 모델 학습이 가능
* AlexNet에서는 마지막 FC Layer에서만 dropout을 적용

## Multiple GPU
* 2개의 GPU를 이용하여 병렬로 하나의 모델을 구성
* 96개의 Channel을 반으로 나누어서 학습
* 중간에 교차 지점을 만들어주어 GPU를 통합하여 완전 분리된 모델이 아닌 하나의 모델로 동작 할 수 있도록 설계
* 상하는 각각 GPU1과 GPU2에서 학습된 Kernel map

<p align="center">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FsN4du%2FbtqQUYKdeaw%2FfQkpcPRdkxWxpvmPq5uSj1%2Fimg.png" alt="" width="400px"/>
</p>

## Local Response Normalization ++
* ReLU에서 양수값을 받으면 그대로 넘겨주기 때문에 너무 큰 값이 전달되어 오히려 학습에 방해가 될 가능성이 존재하는데 이를 방지하기 위해 고안된 기법이다
* 현재는 더 발전된 형태인 Batch Normalization이 존재하기 때문에 사용되지 않는다

