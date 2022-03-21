'Regions with Convolutional Neuron Networks features'의 약자로<br>
Region을 CNN의 feature로 활용하여 Object Detection을 수행하는 신경망이라는 의미를 담고 있다.<br>
<br>
<br>
#### KeyPoints
- Region Proposal<br>
- (pre-trained)CNN<br>
- SVM<br>
<br>

![R-CNN](https://user-images.githubusercontent.com/82349452/159202950-5f13d246-6134-48f7-ab95-4e4bd9f4556b.png)

#### Process
- 영상에서 Selective search 등을 통해 region proposal을 추출<br>
- 각 region proposal을 image classification network input에 적합한 사이즈로 warping<br>
- pre-trained된 CNN에 입력하여 category classification에 사용<br>
- CNN은 마지막 fc layer에서 추출된 feature를 기반으로 SVM(Soft Vector Machine)만을 학습해서 사용<br>
<br>
단점: 각 region proposal마다 model에 넣어 processing하므로 속도가 굉장히 느림<br>
　　　selective search 등 region proposal 추출에 hand designed algorithm 사용으로 학습에서의 성능 향상에 제한

#### Reion Proposal

<br>

#### CNN

<br>

#### SVM



<br>

> #### Reference
>

