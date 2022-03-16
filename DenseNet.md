## Beyond ResNets _ DenseNet

> Resdual 블록: skip connection을 통해서 전달된 x(identity) mapping을 더함 & 직전 블록의 정보 받음    
Dense 블록: channel 축 기준으로 concatenation & 직전 블록/훨씬 이전 블록의 정보도 넘겨받음    
> 
`resdual 블록에서의 + vs. Dense 블록에서의 concatenation`          
- summation(+) 연산: 두 신호를 합침     
- concatenation 연산: (channel은 늘어나지만) 신호가 보존되어있음. 따라서 하위 정보 이용시 용이    
  
`장점`   
- Alleviate vanishing gradient problem  
- Strengthen feature propagation  
- Encourage the reuse of features   

`단점`  
 - channel 이 늘어나서 메모리와 computational complexity 가 증가  

<details>
<summary>📎 Experiments </summary>
<div markdown="1">       

# Experiments

### Datasets

- ***CIFAR***
    - 32 x 32 pixels
    - CIFAR-10 : 10 classes / CIFAR-100 : 100 classes
    - training set : 50,000 images / test set : 10,000 images / validations set : 5,000 training images
    - data augmentation : mirroring / shifting
    - preprocessing : normalize the data using channel means + standard deviations
- ***SVHN***
    - 32 x 32 digit images
    - training set : 73,257 images / test set : 26,032 images / validation set : 6,000 images
    - additional training set : 531,131 images
- ***ImageNet***
    - training set : 1,2 million images / validation set : 50,000 images
    - 1000 classes
    - data augmentation + 10-crop/single-crop
    - 224 x 224 images

### Training

- stochastic gradient descent (SGD)로 train
- weight decay : 10^{-4}
- Nesterov momentum : 0.9 without dampening

- ***CIFAR, SVHN***
    - batch size : 64
    - 300 or 40 epochs
    - learning rate : 0.1 → training epoch가 50%, 75%일 때 0.1배

- ***ImageNet***
    - batch size : 256
    - 90 epochs
    - learning rate : 0.1 → 30 epochs, 60 epochs마다 0.1배
    
<details>
<summary>📎momentum  </summary>
<div markdown="1">       

- parameter를 update할 떄, 현재 gradient에 과거에 누적했던 gradient를 어느정도 보정해서 과거의 방향을 반영하는 것

</div>
</details>


### Classification Results on CIFAR and SVHN

<img width="70%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/640bf9ee-c543-4552-82e3-065de386c555/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T234529Z&X-Amz-Expires=86400&X-Amz-Signature=1d61055841b1fc4750048dc0826fceef686084350ca18848473e724d29bdb54f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject">

> ***Accuracy***
> 
- **DenseNet-BC with {L=190, k=40}** → C10+, C100+에 대해 성능 좋음
- C10/C100에 대해, FractalNet with drop path-regularization 과 비교해서 error가 30% 적음
- **DenseNet-BC with {L=100, k=24}** → C10, C100, SVHN에 대해 성능 좋음
- SVHN이 비교적 쉬운 task이기 때문에, 깊은 모델은 overfitting할 수 있어서, DenseNet-BC with {L=250, k=24} 는 더 이상 성능이 개선되지 않음

> ***Capacity***
> 
- compression과 bottleneck layer가 없을 때, L과 k가 커질수록 → DenseNet의 성능이 좋아짐
    - 모델이 **더 크고(k) 더 깊어질수록(L)** 더 많고 풍부한 representation을 학습 가능
- paramter 개수가 늘어날수록 → error 줄어듦
    - Error : 5.24% → 4.10% → 3.74%
    - Number of parameters : 1.0M → 7.0M → 27.2M
    - Overfitting이나 optimization(= parameter update) difficulty가 나타나지 않음

> ***Parameter Efficiency***
> 
- DenseNet-BC with bottleneck structure + transition layer에서의 차원 축소(dimension reduction)는 parameter의 효율성을 높임
- FractalNet과 Wide ResNets는 30M parameter이고, 250-layer DenseNet은 15.3M parameter 인데, DenseNet의 성능이 더 좋음

> ***Overfitting***
> 
<img width="70%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/0d676db5-f6a0-4c08-9164-e213c33d8069/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T234546Z&X-Amz-Expires=86400&X-Amz-Signature=dfddf33b5d765212096c072f31dae25ef39a1124a19ad650671a31710b5ecd50&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject">

- DenseNet은 overfitting 될 가능성이 적음
- DenseNet-BC with bottleneck structure와 compression layer가 overfitting을 방지하는데 도움
- **ResNet-1001과 DenseNet-BC(L=100,k=12)의 error**를 비교 (맨 오른쪽 그래프)
    - ResNet-1001은 DenseNet-BC에 비해 **training loss는 더 낮지만**, **test error는 비슷**한 것을 알 수 있는데, 이는 **DenseNet이 ResNet보다 overfitting이 일어나는 경향이 더 적다**는 것을 보여줌
    

### Classification Results on ImageNet

<img width="70%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4937b36e-ed7d-4a25-8b31-e772ae221600/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220315%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220315T234617Z&X-Amz-Expires=86400&X-Amz-Signature=ec4d71dd849c1e10623e1b7ca0369036340be7531e635d8081fd00725f55bd17&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject">

- Table 3(왼쪽 표)은 DenseNet의 ImageNet에서의 single crop, 10-crop validation error
- Figure 3(오른쪽 그림)는 DenseNet과 ResNet의 single crop top-1 validation error를 parameter 개수와 flops를 기준으로 나타냄
    - DenseNet-201 with **20M parameters**와 101-layer ResNet with more than **40 parameter**가 비슷한 성능   

</div>
</details>