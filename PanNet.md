# PanNet: A deep network architecture for pan-sharpening   
a deep network architecture for the pan sharpening problem  
- Keyword: spectra-mapping for spectral preservation; high-pass component로 학습 for spatial preservation  
* spectral image = color low resolution image = multi-spectral
* spatial = gray-scale high resolution image = PAN image = panochromatic

## 1. Introduction  
목표인 pan-sharpening은 PAN + LRMS 데이터로 PAN size의 high resolution multi spectral image 만드는 것  
1. spectra-mapping(spectral information을 upsampling 하여 propagate), spatial structure에 집중하고자 high-pass domain으로 학습  
2. end-2-end system; 자동화된 mapping  
3. 위성별로 image value range가 일정하지 않은데, high-pass domain 에서 학습하는 것으로 문제 해결 -> 새로운 위성에서도 good  

## 2. PanNet: A deep network for pan-sharpening
![image](https://user-images.githubusercontent.com/55138488/86762519-aa60b480-c081-11ea-95cd-81c24d94b5bc.png)  
### 2.1 Background and motivation  
기존의 대부분 loss 형태  
![image](https://user-images.githubusercontent.com/55138488/86762968-f875b800-c081-11ea-819d-07c2c500c59f.png)  
>For structural consistency,  
><img src = "https://user-images.githubusercontent.com/55138488/86763137-13e0c300-c082-11ea-8aeb-df41199a95f6.png" width="40%">  
>For spectral consistency,  
><img src = "https://user-images.githubusercontent.com/55138488/86763251-29ee8380-c082-11ea-9a70-a1ba14c06473.png" width="40%">  
> f3는 desired image constraints on X

### 2.2 PanNet architecture  
![image](https://user-images.githubusercontent.com/55138488/86764964-7e463300-c083-11ea-84de-2d01cff32f4e.png)  
PanNet은 세번째 형태이지만 세개 다 실험; 첫번째는 spectra-mapping이 빠져있는 일반 resnet; 두번째는 spectra-mapping 추가(spectral preservation); 세번째는 high-pass domain training 까지 추가(structural preservation)  

최종 loss는  
<img src = "https://user-images.githubusercontent.com/55138488/86765140-bd748400-c083-11ea-9523-25dfef938479.png" width="40%"> 
