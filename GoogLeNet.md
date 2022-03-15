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
1x1 convolution layer는 "bottle neck" layer로써 일반적으로 channel을 늘리는 방향으로 작용하는 Conv와 달리 channel의 수를 줄이는 역할을 한다.<br>
앞선 1x1 conv layer는 이를 통해 dimension 연산을 줄여 memory size를 개선하는 효과를 얻을 수 있으며<br>
max pooling 뒤의 1x1 conv layer는 output의 channel 크기를 맞추기 위해 사용한다.<br>


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

> #### 참고<br>
> [\[CNN 알고리즘들\] GoogLeNet(inception v1)의 구조](https://bskyvision.com/539)<br>
> [Google Inception Model.](https://norman3.github.io/papers/docs/google_inception.html)<br>
> [Going Deeper with Convolutions](https://arxiv.org/abs/1409.4842)<br>