# VGGNet

<p align="center">
  <img src="https://github.com/convinsight/ai-tech-study-archive/raw/main/hyunhong/CV_01_Image_Classification_1/README.assets/vgg16-1-e1542731207177.png" width="60%" >
</p>



## Deeper architecture
- 16, 19 layers
<details>
<summary>📎deeper architecture </summary>
<div markdown="1">       

- 모든 필터 커널의 사이즈를 **3 x 3**으로 설정했기 때문에 네트워크의 깊이를 깊게 만들 수 있었다. 
    - ∵ 필터커널의 사이즈가 크면 그만큼 **이미지의 사이즈가 금방 축소**되기 때문에 네트워크의 깊이를 충분히 깊게 만들기 불가능하기 때문이다.
- 참고 : [[CNN 알고리즘들] VGGNet의 구조 (VGG16) by bskyvision](https://bskyvision.com/504)

</div>
</details>

## Simpler architecture  
- LRN X
- 3x3 Convolution + 2x2 max pooling (11x11 Convolution X)


<details>
<summary>📎 LRN (Local Response Normalization)</summary>
<div markdown="1">       

- `ReLU`는 양수의 방향으로는 입력의 값을 그대로 사용합니다. 그렇게 되면, Conv나 Pooling 시 매우 높은 하나의 픽셀값이 주변의 픽셀에 영향을 미치게 됩니다.    
→ overfitting 우려 (∵ training data에만 feature가 크게 반응했으므로)
- 이런 부분을 방지(= 한 filter에서만 과도하게 activate 되는 것을 방지)하기 위해서 다른 activation map의 같은 위치에 있는 픽셀끼리 `normalization`을 진행합니다.
- 참고 : [LRN(Local Response Normalization) 이란 무엇인가?](https://taeguu.tistory.com/29)

</div>
</details>



<details>
<summary>📎 3x3 convolution </summary>
<div markdown="1">   

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d55e1998-e0c0-4bab-b8c9-6daa43a65e07/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T145746Z&X-Amz-Expires=86400&X-Amz-Signature=cd7a6455f8d8c78abd2592c1172c1727922969ff4c9ebc2e8e9a1cac851c1440&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width ="70%">   


📌 Receptive field의 parameter 개수　　　　　　　　　　　　　　　📌 Receptive field의 parameter 개수    
→ 3x3x128x128+3x3x128x128 = 294,912　　　　　　　　　　　　　→ 5x5x128x128 = 409,600     

⇒ **receptive field의 차원**은 같은데, **parameter 개수**는 3x3 convolution을 적용할 때가(왼쪽 그림) 더 적음 

→ receptive field의 차원에서 **3x3을 여러 번 쓰는 것**이 효율적      

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/813b3b57-d343-43f0-b0fa-fd0d7c0f6c61/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T130137Z&X-Amz-Expires=86400&X-Amz-Signature=6e31ea0fb8e287d4c48be35fd969694ed48f18a1233bed48695bc421ee6ea79f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="40%">

- 3 x 3 필터로 두 차례 컨볼루션을 하는 것과 5 x 5 필터로 한 번 컨볼루션을 하는 것이 결과적으로 동일한 사이즈의 특성맵을 산출한다(위 그림 참고). 3 x 3 필터로 세 차례 컨볼루션 하는 것은 7 x 7 필터로 한 번 컨볼루션 하는 것과 대응된다.
    - (I-7+1)X(I-7+1) = (((I-3+1)-3+1)-3+1)X(((I-3+1)-3+1)-3+1) (단, I는 input size)
- 그러면 3 x 3 필터로 세 차례 컨볼루션을 하는 것이 7 x 7 필터로 한 번 컨볼루션하는 것보다 나은 점은 무엇일까? 일단 가중치 또는 **파라미터의 갯수의 차이**다.
- 3 x 3 필터가 3개면 총 27개의 가중치를 갖는다. 반면 7 x 7 필터는 49개의 가중치를 갖는다. CNN에서 가중치는 모두 훈련이 필요한 것들이므로, **가중치가 적다는 것은 그만큼 훈련시켜야할 것의 갯수가 작아진다는 의미이다. 따라서 학습의 속도가 빨라진다. 동시에 층의 갯수가 늘어나면서 feature에 비선형성을 더 증가시키기 때문에 특성이 점점 더 유용해진다.**
- 참고 : [[CNN 알고리즘들] VGGNet의 구조 (VGG16) by bskyvision](https://bskyvision.com/504)

</div>
</details>

## Better performance
- AlexNet 보다 성능이 좋음 (2nd in ILSVRC14)

## Better generalization
- fc layer를 떼어내고, feature extraction만 사용할 수 있음 → backbone network로 사용하기에 적합 

## Overall Architecture

<img align="left" width="18%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b15c81c5-486f-4d19-af87-6d2aa6abd4d8/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T035753Z&X-Amz-Expires=86400&X-Amz-Signature=ecf5b78e287225c83d445dbf39ee1bb19877c99847014bb18160895cde662895&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject">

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