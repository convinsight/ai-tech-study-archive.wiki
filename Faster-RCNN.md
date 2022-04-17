### 🔎 **Faster R-CNN**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4d1b9039-6391-43c1-978f-2b7fd628f157/Untitled.png)

*출처: [https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf](https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf)*

- 이전의 R-CNN 과 Fast R-CNN 은 모두 CPU 에서 Region Proposal 을 진행
    - 속도가 느리다는 한계가 존재
    
- Faster R-CNN 은 Region Proposal 에 대한 모든 연산을 **GPU** 에서 수행할 수 있도록하는,
**Region Proposal Network (RPN)** 를 제안
    - **Region Proposal Network (RPN)** 도 딥러닝 모델이기에 GPU 에 올려서 모델을 동작시킬 수 있다

- 기존의 Fast R-CNN 에서 Region Proposal 를 진행하던 Selective Search 를,
RPN Network 로 변경하여 모든 과정 자체를 End-to-End 방식으로 학습될 수 있도록 아키텍쳐를 바꾼 구조
    - **Fast R-CNN + Region Proposal Network**
    - 🤝 **Region Proposal 를 Network 안에서 같이 수행해보자 !** 🤝
    - End-to-End 방식의 학습
        - 출력부터 입력까지 Backpropagation 을 통해 Gradient 를 계산할 수 있다는 장점으로 성능 개선
        
- RPN, Detector Network (classifier) 모두 이미지에대해 처리를 수행하기에
구조적으로 앞쪽에서 Feature Map 을 추출하는 Feature Extractor 를 공유할 수 있다는 장점 존재
    - CNN 을 통해 추출한 Feature Map 을 이용하여 RPN 은 물체가 있을법한 위치를 찾고,
    기존의 Fast-RCNN 의 구조를 갖고있는 Detector Network (classifier) 는
    RPN 이 알려준 위치를 중심으로 classification 과 regression 을 진행
    
- * 논문에서 실제 학습을 진행할 때에는,  
RPN 과 Classifier 을 번갈아가며 alternative 하게 학습을 진행

### **동작 방식**

- 1) CNN Network 를 통해 Feature Map 을 생성
- 2) RPN Network 를 통해 Feature Map 을 보고 어디에 물체가 있을지 예측
- 3) 이후는 Fast R-CNN 에서 사용하는 Detector Network 의 아키텍쳐를 사용해서
물체가 존재할 법한 위치에 대해서 Classification 과 Regression 을 진행

### **Region Proposal Network (RPN)**

- **Region Proposal**
    
    ---
    
    ## **Region Proposal**
    
    - Region Proposal 은 물체가 있을 법한 위치를 찾는 과정
    - 대표적으로 Selective Search 방식과 Sliding Window 방식이 존재한다
    
    ### **Selective Search**
    
    ![https://s2.loli.net/2022/02/16/9DyAp74gFieCr5E.png](https://s2.loli.net/2022/02/16/9DyAp74gFieCr5E.png)
    
    *출처 : [https://www.slideshare.net/JinwonLee9/pr12-faster-rcnn170528](https://www.slideshare.net/JinwonLee9/pr12-faster-rcnn170528)*
    
    - 인접한 영역(region)끼리 유사성을 측정해 큰 영역으로 차례대로 통합해 나가는 과정
        - Bottom-up segmentation, merging regions at multiple scales
    - R-CNN 과 Fast R-CNN 에서 사용하는 Region Proposal 방법으로,
    Selective Search 를 통해 initial Bounding box 를 생성한다
    - 기본적으로 CPU 에서 수행되도록 Library 가 작성되어있다
        - CPU 기반에서 한 장의 이미지에 대해 약 2초 가량의 시간이 소요
    
    ### **Sliding Window**
    
    ![https://s2.loli.net/2022/02/16/o5JjAMsqzhptGVD.png](https://s2.loli.net/2022/02/16/o5JjAMsqzhptGVD.png)
    
    *출처: [https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf](https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf)*
    
    - 이미지에서 다양한 형태의 윈도우(window) 를 슬라이딩(sliding)하며 물체가 존재하는지를 확인
    - 대표적인 Region Proposal 방법 중 하나
    - 너무 많은 영역에 대하여 확인해야하기에 속도가 느릴 수 있다는 단점 존재
    - Feature Map 이 아닌 입력 이미지에 대해서 CPU 장치를 이용해 Sliding window 를 진행한다는 것은,
    넓은 input space 상에서 많은 영역을 확인하는 것이기에 속도가 느리다
    - Faster R-CNN 은 GPU 에서 (Selective Search 가 아닌) Sliding Window 방식을 사용하여 속도를 개선
    
    ---
    

![https://s2.loli.net/2022/02/16/FjPBpgo81yiUzDX.png](https://s2.loli.net/2022/02/16/FjPBpgo81yiUzDX.png)

*출처: [https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf](https://github.com/ndb796/Deep-Learning-Paper-Review-and-Practice/blob/master/lecture_notes/Faster_R-CNN.pdf)*

- **Input → Region Proposal Network (RPN) → Output**
    
    ---
    
    <aside>
    📪 📥  Input : Feature Map
                 🔻
    Region Proposal Network
                 🔻
    📤 Output : Classification 결과 (물체가 존재하는지 여부) 
                        & Regression 결과 (Bounding box 값)
    
    </aside>
    
    ---
    

- Feature Map 을 입력으로 받아, 어디에 물체가 있을법한지 예측하는 역할
- Selective Search 의 속도가 느린 단점을 해결하는 대안
- 학습이 이루어지고 난 이후에는, 
GPU 상에서 한 번의 Forwarding 만 수행하면 어느 곳에 물체가 있을지를 예측 가능

- 다양한 형태와 크기를 갖는 사물을 잘 예측하기 위해 k 개의 앵커 박스 (anchor box) 를 이용
- Feature Map 상에서 왼쪽 위부터 오른쪽 아래까지 슬라이딩 윈도우 (sliding window) 를 이용해
각 위치에 대한 intermediate layer 를 뽑고, 이를 통해 regression 과 classification 을 진행
    - 이 때, RPN 은 단순히 물체가 있을법한 위치를 proposal 하기위한 목적으로 사용되므로,
    전체 class 분류가 아닌, 물체가 있는지 없는지에 대한 여부만 2개의 output 으로 알려준다
    - regression 결과로는 물체가 존재하는 위치인 bouding box 값을 반환
        - bouding box 값 : bounding box 의 중간 점 (x, y 좌표)과 Bounding box 의 너비, 높이 값