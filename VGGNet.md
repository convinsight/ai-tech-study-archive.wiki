## VGGNet

> Deeper architecture
- 16, 19 layers

> Simpler architecture  
- LRN X
- 3x3 Convolution + 2x2 max pooling (11x11 Convolution X)

> Better performance
- AlexNet 보다 성능이 좋음 (2nd in ILSVRC14)

> Better generalization
- fc layer를 떼어내고, feature extraction만 사용할 수 있음 → backbone network로 사용하기에 적합 

### Overall Architecture

<p align="center">
  <img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b15c81c5-486f-4d19-af87-6d2aa6abd4d8/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T035753Z&X-Amz-Expires=86400&X-Amz-Signature=ecf5b78e287225c83d445dbf39ee1bb19877c99847014bb18160895cde662895&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="20%"/>
</p>

`output`

- 3 fully-connected (FC) layers

`Key design choices`

- 3x3 convolution filters with stride 1
- 2x2 max pooling operations

⇒ Using **many** **3x3 conv layers** instead of a
**small** number of **larger conv filters**

- Keeping receptive field sizes large enough (∵ 작은 kernel size의 conv layer도 많이 쌓으면, receptive field 크기 大)
- Deeper with more non-linearities
- Fewer parameters

`Input`

- 224x224 RGB images (same with AlexNet)
- Subtracting mean RGB values of training images ⇒ normalize

<details>
<summary>📎 subtracting RGB mean 하는 이유</summary>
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