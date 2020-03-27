# VDSR vs ESPCN vs SRCNN
VDSR : Accurate Image Super-Resolution Using Very Deep Convolutional Network  
ESPCN : Real-Time Single Image and Video Super-Resolution Using an Efficient Sub-Pixel Convolution Neural Network  
VDSR 과 ESPCN 을 위주로 SRCNN포함 세가지 모델 비교  

## Introduction
두 모델 모두 SRCNN 이후의 논문으로 SRCNN과는 비교하고 있으나 서로의 model 비교는 하지 않는다.
### VDSR
![image](https://user-images.githubusercontent.com/55138488/77755993-b7790b00-7071-11ea-8017-8a380c105847.png)  
- Context : 훨씬 deep 한 네트워크를 이용함으로써 큰 receptive field 로 더 큰 범위의 contextual information 획득 가능  
- Convergence : Residual-Learning 방식과 높은 learning rate 를 사용하여 빠른 속도(초반엔 무려 SRCNN의 10^4배)  
- Scale Factor : 단일 네트워크로 여러 scale factor SR 가능  
- Contribution : 수렴속도를 높이면 gradient가 explode 하는 문제를 Residual Learning 구조와 Gradient Clipping 으로 해결, multi-scale SR problem 해결  
### ESPCN
![image](https://user-images.githubusercontent.com/55138488/77756304-425a0580-7072-11ea-96fe-6ba927861fb1.png)  
> VDSR과는 다르게 x축이 커질수록 시간이 오래 걸림; 두 모델 모두 SRCNN보다 매우 빠른 속도 확인 가능  
- 기존 SRCNN 등 : 처음 layer에서 interpolation 등으로 크기를 HR 만큼 키우고 시작 -> computational complexity, interpolation 자체도 ill-posed reconstruction 문제를 풀기위한 additional information 을 주지 않음.  
- SR operation을 CNN 에 포함, 해상도 증가는 네트워크의 맨 마지막 layer에 추가; super-resolve HR data from LR feature maps.
- input resolution이 작기 때문에 작은 필터 사이즈로도 contextual information 충분히 얻을 수 있음.
- Efficient sup-pixel convolution layer 적용  