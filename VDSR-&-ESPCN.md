# VDSR vs ESPCN vs SRCNN
VDSR : Accurate Image Super-Resolution Using Very Deep Convolutional Network  
ESPCN : Real-Time Single Image and Video Super-Resolution Using an Efficient Sub-Pixel Convolution Neural Network  
VDSR 과 ESPCN 을 위주로 SRCNN포함 세가지 모델 비교  
- VDSR Keyword : Deep Network, Fast Convergence, Residual Learning(output=f(x)+x), Gradient Clipping, Multi-scale SR  
- ESPCN Keyword : SR operation at the end(input size != output size), Low Computational Cost, Efficient Sub-pixel Convolution, Periodic Shuffling(H x W x C*r^2 -> rH x rW x C), Similar Architecture with SRCNN

## 1. Introduction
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
- 기존 SRCNN 등 : 처음 layer에서 interpolation 등으로 크기를 HR 만큼 키우고 시작 -> computational complexity; interpolation 자체도 ill-posed reconstruction 문제를 풀기위한 additional information 을 주지 않음.  
- SR operation을 CNN 에 포함, 해상도 증가는 네트워크의 맨 마지막 layer에 추가; super-resolve HR data from LR feature maps.
- input resolution이 작기 때문에 작은 필터 사이즈로도 contextual information 충분히 얻을 수 있음.
- Efficient sup-pixel convolution layer 적용  

## 2. Method & Implementation
### SRCNN
깊지 않은 네트워크 : 3 layer with filter size 9 - 1 - 5  
training 에 있어 네트워크는 input도 그대로 가져가면서 high frequency 부분도 reconstruct 해야함.  
한 모델은 하나의 scale factor 에만 적용 가능.  
모든 layer에서 learning rate 일정하지 않음.  
Input은 interpolate 해서 SR 처리 후 적용

### VDSR
20개의 layer 사용.(SRCNN(3 layer)에 비하면 매우 Deep)   
Residual Image만 reconstruct 하는 것이 목표이므로 convergence 빠름.  
Single machine 이 여러가지 scale factor에 대해 적용 가능.  
모든 레이어에서 동일한 learning rate 사용.  
![image](https://user-images.githubusercontent.com/55138488/77768557-f913b100-7085-11ea-9155-e18d5cbf282b.png)  
모든 layer(first, end 제외)에서 64 filter 사용  
Input은 interpolated-LR image 사용  
Convolution 전에 zero padding 사용하여 모든 feature map 사이즈 동일하게 유지.
- Training  
MSE loss 사용  
**Residual Learning.** y는 GT, x는 input, r=y-x, 일때 r-f(x)의 loss 구함.  
**High Learning Rates for Very Deep Networks.** 네트워크가 깊기 때문에 수렴이 잘 되도록 좀 더 큰 learning rate 사용  
**Adjustable Gradient Clipping.** learning rate가 높을 때 gradient exploding 방지 -> 각 gradient를 미리 정의된 range 안쪽으로 clipping (maximal speed : [-theta/lr, theta/lr] 범위로 clipping)  
**Multi-Scale.** 여러가지 특정 scale들 dataset으로 하나의 큰 데이터셋 이룸.
64 batch size로 80 epoch 넘게 실험 했으며, learning rate는 0.1 에서 20 epoch 마다 1/10배.  
291 개 image 로 학습하며 data augmentation 적용.

### ESPCN
SRCNN 처럼 layer 3개, filter size 는 5, 3, 3 (SRCNN보다 input size가 작으므로)  
scale factor r 에 대해 input size H x W x C, output size rH x rW x C  
![image](https://user-images.githubusercontent.com/55138488/77778156-f28c3600-7093-11ea-9a56-94b6292e7f58.png)  
SR operation 을 CNN 과정에 포함시키며 마지막 layer에서 수행하게 함.  
**Efficient sub-pixel convolution layer.** upscaling에는 deconvolution(transpose convolution) 도 있지만 이 보다 해당 아이디어가 log_2(r^2) 배 빠르다.     
![image](https://user-images.githubusercontent.com/55138488/77778314-2b2c0f80-7094-11ea-8b0e-7c735645c64b.png)  
Periodic shuffling operator : ![image](https://user-images.githubusercontent.com/55138488/77778376-3ed77600-7094-11ea-9dfb-6d9df5769576.png)<-앞의 구체적인 식을 통해 PS전과 PS 후의 pixel 위치를 매칭하여 H x W x C*r^2 을 rH x rW x C 로 재배치 시켜준다.( mod(a,b)는 a를 b로 나눈 나머지, L기호는 몫)  
- Training  
MSE loss 사용.  
relu 대신 tanh 사용 실험도 함.  
100 epoch 넘어도 변화 없으면 학습 중지. initial learning rate 는 0.01 에서 final 0.0001까지  
single image 와 비디오 데이터에서도 실험. SRCNN과 같은 91개 image 학습 또는 ImageNet에서 무작위로 5만개 image 학습. YCbCr.

## Result & Conclusion
### VDSR
대체로 네트워크가 깊을수록 성능이 좋다.  
filter size 가 3x3 면 depth D 일때 receptive field 는 2D+1 x 2D+1 이므로 작은 필터로도 큰 conceptual information 을 얻을 수 있고, 이는 high frequency 정보 추론에 이용된다.  
Residual Learning은 학습 시 수렴이 빠를 뿐아니라 뛰어난 성능을 보인다.  
![image](https://user-images.githubusercontent.com/55138488/77784070-3df71200-709d-11ea-83bd-3eb2c9b188d9.png)

하나의 모델에서 Multi-Scale 적용을 위해 학습동안 scale augmentation을 했으며, 여러 스케일을 학습시키는 것이 큰 스케일들에 대한 성능을 학습시키는 것을 확인했다.  
![image](https://user-images.githubusercontent.com/55138488/77784783-70553f00-709e-11ea-8458-6167dbbdc100.png) SRCNN보다 성능이 우수한것을 확인 가능.
### ESPCN
![image](https://user-images.githubusercontent.com/55138488/77785831-18b7d300-70a0-11ea-8c3e-ef506d92a4d6.png)  
> despite each filter is independent in LR space, our independent filters is actually smooth in the HR space after PS. 잘 이해가 되지 않는다... 왜 이걸로 인해 마지막 필터가 복잡한 패턴을 갖게 되는건지...


SRCNN에 비해 paper의 마지막 필터가 다양한 피쳐맵에 대한 복잡한 패턴을 가지므로 더욱 meaningful representation을 갖는다고 할 수 있다.  
relu 보다는 tanh 를 사용했을 때 결과가 더 좋으며, 데이터가 많을 수록 좋은 결과를 보임.  
TNRD, SRCNN 모두 보다 좋은 결과를 얻었으며, TNRD 의 trainable nonlinearity function은 앞으로 탐구해볼 예정.  
비디오에서도 충분히 빠르기 때문에 frame by frame 으로 SR 가능.  
![image](https://user-images.githubusercontent.com/55138488/77787702-579b5800-70a3-11ea-89c3-bdc7df37f4bf.png)

SRCNN에 비해 이미지가 rxr만큼 작고, 전체 파라미터 개수가 2.5배 적으므로 전체 complexity 는 2.5 x r x r 배 낮아졌다. 

