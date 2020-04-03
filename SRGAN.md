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
