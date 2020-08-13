# PAN SHARPENING WITH COLOR AWARE PERCEPTUAL LOSS AND GUIDED RE COLORIZATION
**Keyword** : 
- **color-aware perceptual (CAP) loss** -> focus on deep features of pre-trained VGG; sensitive to spatial details  
- **guided re-colorization** -> picking the closest MS pixel color for pan-sharpened pixel.  

## 1. Introduction  
- pseudo-ground truth MS image와 output으로 학습을 하는 것은 PAN과 MS의 image distribution이 다르다는 사실을 무시한다.  
MS를 single band로 gray화시킨 것은 PAN 과 luminance 등에서 많은 차이가 있다.  

- 이를 해결하기 위해 high-frequency detail에 더욱 sensitive 하고, color 에는 덜 sensitive한 CAP loss를 사용한다. -> edge 부근 detail 이 좋아지고 artifact 가 적어질 것이다.    

- 또, guided re-colorization은 input MS와 비슷한 color를 갖게하는데, input MS 이미지에서 주위에서 가장 가까운 MS pixel 색을 가져온다. -> 이 recolorized image는 맨 처음 output인 HF content와 결합되어 최종적으로 다시 칠해진 output 생성. -> guided re-colorization은 testing time 에서는 post-processing step으로 사용되고, 학습중에는 self-supervision signal로 사용된다.

## 2. Related Works  
1. Deep learning-based pan-sharpening method : PNN(SRCNN), PanNet(Resnet), DSen2(EDSR), S3 loss
2. Perceptual loss : VGG를 사용한 perceptual loss 와 human visual system 은 correlation이 있다. CAP는 VGG채널이 structural information에 sensitive 함을 이용한다.  

## 3. Method
**1. Color-aware perceptual loss  **
perceptual loss : penealize the relationship between target pixel & neighboring pixels by receptive field  
 ![image](https://user-images.githubusercontent.com/55138488/90101058-ecfc6780-dd78-11ea-8956-f273515f5e61.png)  

상응하는 color MS image와 grayscaled-inverted MS image의 특징 차이를 측정하기위한 weight를 얻고자 함. 차이가 클 수록 특징은 color 와 brightness에 sensible  
![image](https://user-images.githubusercontent.com/55138488/90098988-752c3e00-dd74-11ea-8738-0a0da9f4f6b6.png)  
![image](https://user-images.githubusercontent.com/55138488/90099030-8aa16800-dd74-11ea-94fb-f21d679ea2e2.png)   

![image](https://user-images.githubusercontent.com/55138488/90100483-c0941b80-dd77-11ea-9628-f1890b075bb1.png)   

CAP가 HF detail on I_ps를 만들고, 다른 loss term 들이 color fidelity를 enforce한다.
![image](https://user-images.githubusercontent.com/55138488/90099154-c4726e80-dd74-11ea-8f20-c3d45d4fc333.png)  

**2. Guided re-colorization**  
guided re-colorization(RC)가 CNN으로 만들어진 spectral fidelity를 closest MS clolor 를 이용해 향상시킬 것이라 생각.  
아래 그림 1 처럼 p1에 대한 진짜 색을 upscaled MS image의 local window에서 찾는다.
 ![image](https://user-images.githubusercontent.com/55138488/90097669-73ad4680-dd71-11ea-8db9-7288fe42885c.png)  

![image](https://user-images.githubusercontent.com/55138488/90103578-b412c180-dd7d-11ea-8dd9-eff5e715584d.png)  
![image](https://user-images.githubusercontent.com/55138488/90103598-bd9c2980-dd7d-11ea-8b9f-8354e92dd9bf.png)  




![image](https://user-images.githubusercontent.com/55138488/90098647-a9ebc580-dd73-11ea-9147-fbe09ddaaf10.png) 