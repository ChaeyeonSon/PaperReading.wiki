# Super resolution of Sentinel 2 images: Learning a globally applicable deep neural network
Sentinel-2 위성영상은 13개의 spectral band로 되어있고, virtually infinite 한 양의 데이터로 매우 다양한 기후와 지형을 커버하고 있다.  
학습은 real Sentinel-2를 downsampling 한 LR에서 학습하여 40->20m GSD, 360->60m GSD 학습.  
RMSE에서는 기존보다 거의 50퍼정도 좋은 성능을 보이고, spectral 특징 보존을 더욱 잘한다.

## 1. Introduction
각 spectrum band는 viewing direction이 같지만 storage&transmission BW제한으로 Resolution이 2-6(20m, 60m GSD)으로 각각 다르다.  
목표는 모든 band가 가장 높은 spatial resolution(10m GSD)에서 사용할 수 있게 하는 것이다.  
S2는 공짜로 world-wide coverage한 데이터를 사용할 수 있어 중요하기에 특별히 이 데이터에 대해 SR 진행.  
기존의 naive 방식은 blurry하거나 additional information이 거의 없어 CNN 같은 smart한 upsampling 방식 적용.  
목표는 기존 밴드의 spectral information를 보존하면서 최고의 reconstruction 정확도  
2개의 CNN(20m->10m GSD : 40m->20m 로 학습 ; 60m -> 10m GSD : 360m->60m로 학습; => 합성적으로 downsample org S2 img)  
합성 데이터에서 실험 결과-> mapping 은 large extent scale-invariant하며 reduced resolution에서 학습가능하다는 주장 지지.  
single model에 대해 학습했음에도 S2 data의 광범위함 덕분에 특정 context에 overfit되지 않고 성능도 기존보다도 뛰어남.  

특징 : 1. 높은 정확도의 모든 super-resolved band, 2. 더 좋은 spectral 특성 보존, 3. 좋아진 연산 속도, 4. retraining 없어도 S2만으로 글로벌한 적용, 5. end-2-end system, retrain도 가능, 6. free, publicly 이용가능한 코드와 네트워크 weight  

## 2. Related Work

## 3. Input data  
Sentinel 2A, 2B  
남극 빼고 모든 지형 커버, 13 band의 multispectral images

