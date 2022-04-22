# VGGNet

### Model Keypoint
- 16, 19 layers
- LRN X
- 3x3 Convolution 
- 2x2 max pooling (11x11 Convolution X)


### Model Architecture

<p align="center">
  <img src="https://github.com/convinsight/ai-tech-study-archive/raw/main/hyunhong/CV_01_Image_Classification_1/README.assets/vgg16-1-e1542731207177.png" width="60%" >
</p>

`output`

- 3 fully-connected (FC) layers

`Key design choices`

- 3x3 convolution filters with stride 1
- 2x2 max pooling operations      
📌 Using **many** **3x3 conv layers** instead of a **small** number of **larger conv filters**      
- Keeping receptive field sizes large enough (∵ 작은 kernel size의 conv layer도 많이 쌓으면, receptive field 크기 大)
- Deeper with more non-linearities
- Fewer parameters

`Input`

- 224x224 RGB images (same with AlexNet)
- Subtracting mean RGB values of training images ⇒ normalize

<details>
<summary>📎 subtracting RGB mean </summary>
<div markdown="1">       

- **Mean subtraction**은 가장 일반적인 전처리 형식이다. 이 방법은 데이터의 모든 개별*피쳐*에 **그 평균을 빼는 것**이다. 이에 대한 기하학적 해석은 데이터의 **모든 차원에 대한 분포의 중심을 원점으로 이동**하는 것이다.
- **Unnormalized**의 경우, 앞뒤로 왔다 갔다 하면서 수많은 단계를 거쳐 최적값에 도달하게 된다. 또한, 학습률(Learning Rate)를 작게 설정 해야 한다.
- 반면에, **Normalied**의 경우 어디서 시작하든 쉽게 최적값에 도달할 수 있으며, 학습률을 상대적으로 높여서 사용할 수 있게 때문에 **빠르게 훈련시킬 수 있다.**
- 참고 : [cs231n: Setting up the data and the model (tistory.com)](https://fabj.tistory.com/52)

</div>
</details>

   
`Other details`

- **ReLU** for non-linearity
- No local response normalization (LRN X)

    
### Deeper layers 
- 모든 필터 커널의 사이즈를 **3 x 3**으로 설정했기 때문에 네트워크의 깊이를 깊게 만들 수 있다. 
- ∵ 필터의 사이즈가 크면 그만큼 **이미지의 사이즈가 금방 축소**되기 때문에 네트워크의 깊이를 충분히 깊게 만들기 불가능하기 때문이다.
- 참고 : [[CNN 알고리즘들] VGGNet의 구조 (VGG16) by bskyvision](https://bskyvision.com/504)

### LRN (Local Response Normalization) 
- `ReLU`는 입력값이 양수일 경우 그 값을 그대로 사용한다. 
- 그렇게 되면, Convolution이나 Pooling 연산 시, 매우 높은 하나의 픽셀값이 주변의 픽셀에 영향을 미치게 된다. → overfitting이 발생할 수 있다. (∵ training data에만 feature가 크게 반응했으므로)
- 이런 부분을 방지(= 한 filter에서만 과도하게 activate 되는 것을 방지)하기 위해서 다른 activation map의 같은 위치에 있는 픽셀끼리 `normalization`을 진행한다.
- 참고 : [LRN(Local Response Normalization) 이란 무엇인가?](https://taeguu.tistory.com/29)

### 3x3 convolution 
<img src="https://user-images.githubusercontent.com/90603530/164627627-d95d84cb-d1d6-465e-ad12-d6739889cc67.png" width ="70%">       



📌 Receptive field의 parameter 개수　　　　　　　　　　　　　　　📌 Receptive field의 parameter 개수    
→ 3x3x128x128+3x3x128x128 = 294,912　　　　　　　　　　　　　→ 5x5x128x128 = 409,600     

⇒ **receptive field의 차원**은 같은데, **parameter 개수**는 3x3 convolution을 적용할 때가(왼쪽 그림) 더 적다.

→ receptive field의 차원에서 **3x3을 여러 번 쓰는 것**이 효율적이다.      

<img src="https://user-images.githubusercontent.com/90603530/164665380-f8d5b1b4-a8d3-49a9-99b5-6f8ce53f5454.png" width="40%">

- 3 x 3 필터로 두 차례 컨볼루션을 하는 것과 5 x 5 필터로 한 번 컨볼루션을 하는 것이 결과적으로 동일한 사이즈의 특성맵을 산출한다(위 그림 참고). 3 x 3 필터로 세 차례 컨볼루션 하는 것은 7 x 7 필터로 한 번 컨볼루션 하는 것과 같다.
    - (I-7+1)X(I-7+1) = (((I-3+1)-3+1)-3+1)X(((I-3+1)-3+1)-3+1) (단, I는 input size)
- 그러면 3 x 3 필터로 세 차례 컨볼루션을 하는 것이 7 x 7 필터로 한 번 컨볼루션하는 것보다 나은 점은 무엇일까? 
  - 일단 가중치 또는 **파라미터의 개수의 차이**다.
- 3 x 3 필터가 3개면 총 27(=3x3x3)개인 반면, 7 x 7 필터 1개는 49(=7x7x1)개의 parameter를 갖는다. CNN에서 parameter는 모두 학습이 필요한 것들이므로, **parameter 개수가 적다는 것은 그만큼 학습 연산량이 적아진다는 의미이다. 따라서 학습의 속도가 빨라진다. 동시에 layer의 개수가 늘어나면서(= deeper layer) feature에 비선형성을 더 증가시킨다.**
- 참고 : [[CNN 알고리즘들] VGGNet의 구조 (VGG16) by bskyvision](https://bskyvision.com/504)
