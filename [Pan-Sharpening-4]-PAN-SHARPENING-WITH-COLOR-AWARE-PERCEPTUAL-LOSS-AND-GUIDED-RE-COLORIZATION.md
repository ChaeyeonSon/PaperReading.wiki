**Keyword** : **color-aware perceptual (CAP) loss** -> focus on deep features of pre-trained VGG; sensitive to spatial details  
**guided re-colorization** -> picking the closest MS pixel color for pan-sharpened pixel.  

## 1. Introduction  
pseudo-ground truth MS image와 output으로 학습을 하는 것은 PAN과 MS의 image distribution이 다르다는 사실을 무시한다.  
MS를 single band로 gray화시킨 것은 PAN 과 luminance 등에서 많은 차이가 있다.  

이를 해결하기 위해 high-frequency detail에 더욱 sensitive 하고, color 에는 덜 sensitive한 CAP loss를 사용한다. -> edge 부근 detail 이 좋아지고 artifact 가 적어질 것이다.    

또, guided re-colorization은 input MS와 비슷한 color를 갖게하는데, input MS 이미지에서 주위에서 가장 가까운 MS pixel 색을 가져온다. -> 이 recolorized image는 맨 처음 output인 HF content와 결합되어 최종적으로 다시 칠해진 output 생성. -> guided re-colorization은 testing time 에서는 post-processing step으로 사용되고, 학습중에는 self-supervision signal로 사용된다.

 ![image](https://user-images.githubusercontent.com/55138488/90097669-73ad4680-dd71-11ea-8db9-7288fe42885c.png)

## 2. Related Works  
1. Deep learning-based pan-sharpening method : PNN(SRCNN), PanNet(Resnet), DSen2(EDSR), S3 loss
2. Perceptual loss : VGG를 사용한 perceptual loss 와 human visual system 은 correlation이 있다. CAP는 VGG채널이 structural information에 sensitive 함을 이용한다.  

## 3. Method
