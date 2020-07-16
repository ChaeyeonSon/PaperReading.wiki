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
m = mean filter(??)(31x31 box filter), element-wise multiplication, eta = 4, e = small value  
<img src="https://user-images.githubusercontent.com/55138488/87631608-a49a5b80-c772-11ea-81b8-86fa4f72dc2f.png" height="50">   
<img src="https://user-images.githubusercontent.com/55138488/87631623-acf29680-c772-11ea-830e-fae6c0bc7160.png" height="60">    
<img src="https://user-images.githubusercontent.com/55138488/87631735-ec20e780-c772-11ea-85f3-9bf1c3caf27a.png" height="60">    
=> **L_S3 = L_c + w_a*L_a** , w_a = 1(weighting value)

## 3. EXPERIMENT RESULTS AND DISCUSSIONS  
WV-3이 가장 작은 GSD(high resolution)을 갖고 있어 데이터 셋으로 사용.  
32x32 size의 MS/ 128x128 PAN으로 학습, 0~1로 normalize  
![image](https://user-images.githubusercontent.com/55138488/87632333-23dc5f00-c774-11ea-8a6c-f89dd4e168a0.png)  
![image](https://user-images.githubusercontent.com/55138488/87632541-951c1200-c774-11ea-9162-22f80b6e8d8f.png)
![image](https://user-images.githubusercontent.com/55138488/87632467-6e5ddb80-c774-11ea-85e2-64e028b55145.png)-> moving에서 ghost같은 효과나 건물의 double edge가 많이 사라짐.
