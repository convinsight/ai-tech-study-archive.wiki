## Yolo
SOTA detection model보다 속도가 빠르다는 장점이 있다.

## Model Keypoint
* Architecture
    * pretrained network 
    * detection network 

## Architecture
<img width="792" alt="화면 캡처 2022-04-24 223006" src="https://user-images.githubusercontent.com/90603530/164978905-ea497b8e-f8ff-4c92-91c3-87f7bb2d1c96.png">

* convolutional layer에서 이미지의 feature를 추출한다.
* fully connected layer에서 bounding box의 좌표, confidence, class의 확률을 예측한다.
* Yolo architecture = 24 convolutional layers + 2 fully connected layers
* (GoogLeNet의 inception module에서 착안하여) 1x1 reduction layer 뒤에 3x3 convolutional layer를 사용한다. 

## pretrained network 
* pre-trained GoogLeNet을 Fine-Tuning하여 사용한다. 
    * 단, inception module 대신, 1x1 reduction layer 뒤에 3x3 convolutional layer를 사용하는 구조를 취한다. 
    * pre-trained GoogLeNet은 이미지 분류에 사용했던 네트워크이므로, input image에 대한 공간정보(Spatial Information)를 추출할 수 있다. 
    * 위와 같은 특성 덕분에 Object detection을 하는데 사용될 수 있다.
    * input으로 들어온 이미지의 해상도 448x448를 224x224로 낮춘다. 
* first 20 convolutional layer
* 1 average-pooling layer 
* 1 fully connected layer 

## detection network 
* pretrained GoogLeNet은 이미지 분류에 사용되었던 모델이므로 Object detection을 하기 위해서 아래의 layer를 추가한다. 
    * 이때, detection 과정에서 fine-grained visual information이 필요하므로, 해상도를 224x224에서 448x448로 증가시킨다. 
* 4 convolutional layer 
* 2 fully connected layer 

> Reference
- https://arxiv.org/pdf/1506.02640.pdf
- https://wikidocs.net/147360