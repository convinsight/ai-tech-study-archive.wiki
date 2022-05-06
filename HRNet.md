2019년에 등장한 모델로 기존에 존재하던 대부분의 CNN 구조 모델과 달리 해상도를 유지한 채로 병렬적으로 저해상도 이미지를 활용



## Model Keypoint

- Architecture
- Solution

## Architecture

![structure](https://user-images.githubusercontent.com/82349452/167133044-feb97067-7ca7-468a-9c55-d2c5992fc36e.png)

고해상도의 이미지와 함께 병렬적으로 저해상도 이미지의 특성을 받아 활용하는 구조

## Solution

![process](https://user-images.githubusercontent.com/82349452/167133169-a4101447-0373-42dd-91e6-8ff669de72b2.png)



*4가지 대표적 Pose Estimation Network 구조*

- **High-to-low and low-to-high**
  - High to low는 특성을 반영하기 위함
  - Low-to-high 프로세스는 고해상도의 결과물을 출력
  - 성능을 위해 반복될 수 있는 구조
  - HRNet에서는 연산량을 줄이고 이미지 해상도 변화로 인한 손실을 줄이기 위해 ResNet이나 VGGNet의 마지막 두 단계에서 low-high process를 사용한 구조
- **Multi-scale fusion**
  - (a)모래시계 구조의 skip connection를 통해 low level feature와 high level feature를 결합
  - (b)cascaded pyramid network는 feature를 level에 따른 점진적인 결합 및 low high 간에 결합
- **Intermediate supervision[^1]**
  - 초기 이미지 분류모델에서 개발된 supervision
  - heat map 품질 향상을 위해 사용
- **approach**
  - High to low와 low to high 프로세스의 반복적인 융합
  - 기존 CNN이나 U-Net에서 High에서 Low 또는 Low에서 High로만 전송되는 한계 극복



> Reference
>
> - [Deep High-Resolution Representation Learning for Human Pose Estimation](https://arxiv.org/pdf/1902.09212)
>
> [^1]: https://arxiv.org/pdf/1902.09212.pdf


