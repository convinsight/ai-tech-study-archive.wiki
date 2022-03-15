# GoogLeNet
### 1. Architecture
![GoogLeNet Architecture](https://github.com/convinsight/ai-tech-study-archive/blob/main/hyunhong/CV_03_Image_Classification_2/README.assets/architecture.png)<br>
GoogLeNet은 inception module이 적층된 구조를 가지고 있다.<br>
<br>
<br>
- **Inception module**<br>
Inception module은 아래 그림과 같은 구조를 가진 모듈이다.<br>
![Naive version](https://user-images.githubusercontent.com/82349452/158406687-a7006bde-44e9-4b9e-963d-34a7b016fc9e.png)<br>
보통 다른 모델에서는 하나의 Convolution 필터를 사용해 진행하는데<br>
Inception module에서는 하나의 layer에 이처럼 filter를 여러 개 사용해 하나로 concatenation한다.<br>
이는 Network의 깊이(depth)가 깊을수록, 너비(width)가 넓을수록 성능이 좋다는 점에서, 너비를 확장시킨 구조이다.<br>
　<br>
![Dimension reduced version](https://user-images.githubusercontent.com/82349452/158406206-b3097e8b-b411-4dc3-8491-acc09f180fa1.png)<br>
GoogLeNet에서 사용된 inception module은 그림과 같이 1x1 Conv layer가 추가된다.<br>
1x1 convolution layer는 "bottle neck" layer로써<br>
일반적으로 channel을 늘리는 방향으로 작용하는 Conv와 달리 여기선 channel의 수를 줄이는 역할을 한다.<br>
1x1 conv layer를 통해 dimension을 줄여 연산을 줄이고, memory size를 개선하는 효과를 얻을 수 있다.<br>
이는 memory size 개선을 통해 더 깊은 network를 구성할 수 있다는 말과 같다.<br>
max pooling 뒤의 1x1 conv layer는 output의 channel 크기를 맞추기 위해 사용한다.<br>
<br>
  
- **Auxiliary classifier**<br>
![Auxiliary classifier](https://user-images.githubusercontent.com/82349452/158413895-23301900-6dee-494b-9248-51946996dd5d.png)<br>
기울기 소실(Vanishing gradient) 문제를 해소하기 위해 GoogLeNet에서 처음으로 도입된 개념으로,<br>
gradient가 잘 전달되지 않는 하위 layer의 training을 돕기 위해 사용하는 장치이다.<br>
classification 문제를 해결하는 neural network에서 원래는 마지막 하나만 놓이는 softmax output을<br>
일정 stack마다 output으로 두어 gradient를 주입시킴으로써 backpropagation할 수 있도록 만든 것이다.<br>
test 단계에서는 이를 제거하여 가장 마지막 softmax만 output으로 받는다.<br>
<br>
<br>


#### Overall
- Stem network 
  - Vanishing gradient problem
    - Auxiliary Classifiers
- Stacked inception module<br>
- Classifier output = a single Softmax score


<br>
<br>
<br>

> #### 참고<br>
> [\[CNN 알고리즘들\] GoogLeNet(inception v1)의 구조](https://bskyvision.com/539)<br>
> [Google Inception Model.](https://norman3.github.io/papers/docs/google_inception.html)<br>
> [Going Deeper with Convolutions](https://arxiv.org/abs/1409.4842)<br>
> [Auxiliary classifier란? / GoogLeNet에서 Auxiliary classifier를 사용한 이유?](https://technical-support.tistory.com/87)<br>