## Beyond ResNets _ DenseNet

> Resdual 블록: skip connection을 통해서 전달된 x(identity) mapping을 더함 & 직전 블록의 정보 받음    
Dense 블록: channel 축 기준으로 concatenation & 직전 블록/훨씬 이전 블록의 정보도 넘겨받음    
> 
`resdual 블록에서의 **+** vs. Dense 블록에서의 **concatenation**`          
- summation(+) 연산: 두 신호를 합침     
- concatenation 연산: (channel은 늘어나지만) 신호가 보존되어있음. 따라서 하위 정보 이용시 용이    
  
`장점`   
- Alleviate vanishing gradient problem  
- Strengthen feature propagation  
- Encourage the reuse of features   

`단점`  
 - channel 이 늘어나서 메모리와 computational complexity 가 증가  