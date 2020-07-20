# S3: A Spectral-Spatial Structure Loss for Pan-Sharpening Networks  
https://arxiv.org/pdf/1906.05480.pdf  
- PAN sharpening: LR의 Multi spectral(MS) image와 HR의 panchromatic(PAN) 이미지를 가지고 PAN의 Resolution의 MS 이미지 생성.  
- PAN과 MS는 많은 pixel misalignment가 존재 가능.  
- 기존에는 단순 L1 등으로 spectral loss만 최소화했었는데 이는 strong edge에서 double-edge artifacts나 움직이는 물체에서 고스팅 효과가 나타나기도 한다.  
- **correlation map을 기반으로 하는 기발한 Spectral-spatial Structure(S3) loss function제안.**  
- 다양한 CNN 구조에서 적용 가능.  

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
- S3 = spectral loss(output, MS target) + spatial loss(output, PAN input)  
- 두 loss 는 MS target과 PAN 의 correlation map에서 계산.  
- spectral loss = 평균 MS target과 PAN이 높게 correlate된 곳에 선택적으로 적용.  
- spatial loss = 결과와 PAN의 gradient maps  

## 2. Proposed Method  
> P0: PAN image, M1: lower resolution의 MS, G0: original scale PS img  
> P1: PAN image down sampled, M2: downsampled MS for training, G1: lower scale PS img 
  
<img src="https://user-images.githubusercontent.com/55138488/87631439-40779780-c772-11ea-8c11-f5e087f60814.png" height="60"> <img src="https://user-images.githubusercontent.com/55138488/87631458-4bcac300-c772-11ea-90ff-4995678d29f7.png" height="60">  
M^ is grayed M, correlation map S  
(cov는 왤까)
![image](https://user-images.githubusercontent.com/55138488/87631494-5edd9300-c772-11ea-982a-2e0d0aee7c33.png)  
m = mean filter(31x31 box filter, 1로 가득찬 filter), element-wise multiplication, gamma = 4, e = small value   
correlation map인 S 가 loss의 weight가 되는 것이다.  
spectral loss <img src="https://user-images.githubusercontent.com/55138488/87631608-a49a5b80-c772-11ea-81b8-86fa4f72dc2f.png" height="50"> -> color map 에 correltation으로 weight  
spatial loss <img src="https://user-images.githubusercontent.com/55138488/87631623-acf29680-c772-11ea-830e-fae6c0bc7160.png" height="60"> -> edge map 에 2-S(음의 correlation)으로 weight   
<img src="https://user-images.githubusercontent.com/55138488/87631735-ec20e780-c772-11ea-85f3-9bf1c3caf27a.png" height="60">   
(correlation이 높은 곳은 color에 대해 더욱 feedback, 낮은 곳은 edge에 대해 더욱 feedback)   
=> **L_S3 = L_c + w_a*L_a** , w_a = 1(weighting value)  
(모든 hyper parameter 는 halo artifact 등의 다양한 부작용이 생기지 않도록 유의하며 조절)  

## 3. EXPERIMENT RESULTS AND DISCUSSIONS  
WV-3이 가장 작은 GSD(high resolution)을 갖고 있어 데이터 셋으로 사용.  
32x32 size의 MS/ 128x128 PAN으로 학습, 0~1로 normalize  
![image](https://user-images.githubusercontent.com/55138488/87632333-23dc5f00-c774-11ea-8a6c-f89dd4e168a0.png)  
> ERGAS : for spectral distortion, lower is better  
> SCC : spatial correlation coefficient for spatial distortion, higher is better  
- S3는 SCC는 높아지지만 ERGAS 수치는 약간 안 좋아진다.->ERGAS는 MS와 PAN의 spectral distortion을 계산하는데 MS-PAN misalign에는 효과적이지않다. 단순히 color 이미지의 위치 관계만 계산하고 alignment가 달라지는 것 고려 x.    
- 더욱 효과적인 metric, n-ERGAS 제안 -> 여러개의 pixel translation에 대해 144개 이미지를 얻고 이 이미지와 MS input을 비교해 여러개의 ERGAS 점수를 얻은 후 smallest score를 최종 score 로 선택.   
- 기존 loss는 두 metric(ERGAS, n-ERGAS) 점수가 비슷한 반면 S3 적용한 것은 ERGAS 보다는 모두 더 낮은 점수(좋은 성능)를 얻었다.-> 실제로 spectral distortion을 minimize 하려고 노력한다.  
![image](https://user-images.githubusercontent.com/55138488/87632631-baa91b80-c774-11ea-80ef-9d199c25043d.png)
![image](https://user-images.githubusercontent.com/55138488/87632467-6e5ddb80-c774-11ea-85e2-64e028b55145.png)  
-> moving에서 ghost같은 효과나 건물의 double edge가 많이 사라짐. 가장자리에도 artifact 안보이고 더욱 edge, 지붕, 자동차 
등이 더욱 sharp한 결과를 얻을 수 있으나 자동차 주변에서 여전히 spectral artifact가 보여 개선의 여지가 존재.  
=> S3 loss는 향상된 시각적 품질과 적은 artifact의 이미지를 위해 다양한 네트워크에 적용 가능.  
=> WV3가 아닌 다른 데이터셋(WV2, K3A)로 훈련한 DSen2-S3 는 spectral 왜곡은 약간 높지만 spatial detail은 PAN과 훨씬 유사하기 때문에 다른 유형의 위성 데이터셋에도 효과적이다.  
![image](https://user-images.githubusercontent.com/55138488/87900048-200b4e00-ca8e-11ea-91c2-28fc3b4a4397.png)  
-> correlation map을 사용하지 않을 경우 artifact가 사라지지 않으며 spectral 왜곡이 움직이는 자동차 주변에서 더 많이 보인다.  
-> correlation 은 S3 Loss에서 매우 중요한 역할.