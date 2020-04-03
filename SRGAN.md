# Photo-Realistic Single Image Super-Resolution Using a Generative Adversarial Network
SRGAN
- Keyword : SR에 Generative Adversarial Network(GAN) 구조 적용; perceptual loss function = adversarial + content loss; content loss = perceptual similarity, VGG에서 feature map 에서의 MSE; Mean-opinion-score : 사람이 직접 perceptual quality 평가한 점수  

## 1. Introduction
 기존의 MSE loss 는 높은 scaling factor 에서 texture detail 이 없는 문제 발생  
-> VGG network의 high-level feature map을 이용하는 perceptual loss 정의  
### 1.1. Related Work
- Image super-resolution  
 edge-directed SR algorithm, multi-scale dictionary, neighborhood embedding ...   
 CNN -> LISTA, DRCN ... 
- Design of convolutional neural networks  
 batch normalization, recursive CNN(DRCN), residual block, skip-connection
- Loss functions  
 pixel-wise loss such as MSE -> texture같은 high-frequency detail lost b/c average하는 것이 overly-smooth
 discriminator loss (GAN; minimize squared error in the feature spaces of VGG19)
 비슷하게 pretrained VGG network에서 추출된 feature들로 error measure -> SR과 artistic style-transfer에서 인식적으로도 신빙성있는 결과  
### 1.2. Contribution
1. 16 blocks deep ResNet(SRResNet) optimized for MSE  
2. GAN based Network(SRGAN) optimized for new perceptual loss(MSE-based content loss -> feature maps of the VGG network)  
3. confirm with an extensive mean opinion score(MOS) test  

## 2. Method  

- **Adversarial network architecture**
![image](https://user-images.githubusercontent.com/55138488/78382980-99cc1880-7612-11ea-97a6-88cdca465cdd.png)  
![image](https://user-images.githubusercontent.com/55138488/78387810-e4519300-761a-11ea-8eb4-aaab0a004ac8.png)  
학습의 기본적 원리는 generator G가 SR인지 실제 HR 인지 구별하도록 학습된 discriminator D 를 속이도록 학습하는 것이다. 따라서 generator가 real image 같은 solution을 만들어 내게 된다.

- **Perceptual Loss function**
![image](https://user-images.githubusercontent.com/55138488/78389239-60e57100-761d-11ea-8ba3-bf99def74693.png)<- content loss는 mse or VGG Loss  
![image](https://user-images.githubusercontent.com/55138488/78389263-6ba00600-761d-11ea-93c4-b6d1a3f33457.png)<- phi_i,j 는 VGG19에서 i번째 max pooling layer 전 j번째 convolution에서 얻어진 feature map   
![image](https://user-images.githubusercontent.com/55138488/78389595-ec5f0200-761d-11ea-986a-692db6b3f4fb.png)

