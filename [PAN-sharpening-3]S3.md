# S3: A Spectral-Spatial Structure Loss for Pan-Sharpening Networks  
https://arxiv.org/pdf/1906.05480.pdf  
PAN sharpening: LR의 Multi spectral(MS) image와 HR의 panchromatic(PAN) 이미지를 가지고 PAN의 Resolution의 MS 이미지 생성.  
PAN과 MS는 많은 pixel misalignment가 존재 가능.  
기존에는 단순 L1 등으로 spectral loss만 최소화했었는데 이는 strong edge에서 double-edge artifacts나 움직이는 물체에서 고스팅 효과가 나타나기도 한다.  
**correlation map을 기반으로 하는 기발한 Spectral-spatial Structure(S3) loss function제안.**  
다양한 CNN 구조에서 적용 가능.  

## 1. Introduction  
### A. Related Work  
SR task 발전을 기반으로 PAN sharpening 도 발전
> SRCNN -> PNN  
> ResNet -> PanNet  
> EDSR -> DSen2  
> bidirectional pyramid network(BDPN)   

### B. Contribution  
기존 loss는 WV3처럼 shorter GSD(높은 Resolution)에서 움직이는 차나 빌딩 edge 등에 대해서 visually not good.   
GSD가 작을수록 misalignment가 커지는데 acquisition time 차이가 피할 수 없기 때문.  
![image](https://user-images.githubusercontent.com/55138488/87628858-d14b7480-c76c-11ea-820c-e004d17b21bd.png)  
S3 = spectral loss(output, MS target) + spatial loss(output, PAN input)  
두 loss 는 MS target과 PAN 의 correlation map에서 계산.  
spectral loss


