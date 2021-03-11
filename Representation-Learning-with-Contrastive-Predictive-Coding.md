# Representation Learning with Contrastive Predictive Coding
- 고차원 데이터에서 useful representation을 추출해내는 univeral unsupervised learning == Contrastive Predictive Coding(CPC), latent space에서 미래를 예측하여 representation 학습  
- use probabilistic contrastive loss, negative sampling  
- 다양한 분야에서도 좋은 성능을 보일 수 있는 좋은 representation 학습  

## 1. Introduction
- representation learning을 향상 시키는 것은 단일 supervised task해결을 위해 specialize가 덜 된 feature가 필요하다. 
- unsupervised learning 전략으로는 future, missing 정보를 예측하는 것(predictive coding)
- predictive coding은 이웃의 word나 image라면 이미지 패치의 상대적 위치나 grey-scale에서 예측하여 representation을 학습한다. 관련된 값들은 함께 공유하는 high-level latent 정보에 의존한다고 예측한다.
- **Propose**: 1. 고차원 데이터를 compact latent embedding space로 압축. 2. latent space에서 powerful autoregressive 모델을 미래에 많은 단계를 예측하기 위해 사용한다. 3. Noise-Contrastive Estimation을 loss function으로 하며 전체 모델이 end2end로 학습되게 한다. 
- CPC는 image, speech, natural language 등 다양한 데이터에 넓게 적용하였고, 같은 메커니즘이 각 도메인에서 관심있는 고차원 정보를 학습하여 좋은 결과를 내는 것을 보였다.

## 2. Contrastive Predicting Coding
### 2.1 Motivation and Intuition
- intuition : 고차원 신호(이미지, 텍스트) 등의 다른 부분 사이의 공유된 정보를 encode하는 representation을 학습하게 하며, low-level information은 버리는 것
- target x(future)와 context c(present) 사이의 정보를 추출하기 보다는 x,c를 compact distributed vector representation으로 encode.
- encoded representation 사이의 mutual information을 최대화하여 input들이 공통으로 갖는 latent variable들을 추출해낸다.
### 2.2 CPC
![image](https://user-images.githubusercontent.com/55138488/110767457-a1238980-8299-11eb-8231-73a8e6d066e0.png)  
- 비선형 인코더g_enc가 input sequence(xt)를 latent representations(zt)의 sequence로 맵핑.
- autoregressive model g_ar이 latent space에서 모든 z를 요약하고 context latent representation ct를 생성.
- 바로 x_t+k를 예측하기 보단 x_t+k 와 c_t 사이의 mutual information을 보존하는 density ratio를 만든다.
![image](https://user-images.githubusercontent.com/55138488/110768779-e0060f00-829a-11eb-8bee-b65012950fc7.png)  
- positive real score 중 simple log-bilinear model 사용
![image](https://user-images.githubusercontent.com/55138488/110768860-f4e2a280-829a-11eb-981e-ad9bb6ae3d95.png)  
- linear transformation Wc 사용되었는데 대신 non-linear or recurrent network 사용 가능.  

- target value를 randomly sampled negative value와 비교하는 Noise-Contrastive Estimation, Importance Sampling 같은 방법으로 p(x), p(x|c) 등의 분포에서 샘플을 사용할 수 있다.
- zt, ct 모두 downstream task의 representation으로 사용할 수 있다.
> 이전의 context가 유용하다면 ct가 이용될 것이다. ex) zt의 receptive field는 phonetic content를 캡쳐하기에 충분한 정보가 없지만 context가 필요없다면 zt가 나을 수도 있다. 
- 어떤 타입의 encoder 와 autoregressive model이든 사용될 수 있다.
> (paper) encoder : strided conv layers with resnet blocks / autoregressive model : GRUs 사용