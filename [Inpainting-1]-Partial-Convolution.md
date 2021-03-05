# Image Inpainting for Irregular Holes Using Partial Convolution

## 1. Introduction
- Image inpainting : filling in holes in an image
- goal of this paper : inpainting for irregular hole patterns, semantically meaningful prediction smoothly without additional post-processing or blending oper.
- 기존 conv를 이용한 U-net의 딥러닝은 고정된 값으로 제거된 컨텐츠를 대체하는 방법이라 initial hole value에 많은 영향
- 또, post-processing 필요하지만 refinement도 artifact를 없애지는 못함.
- 많은 접근이 직사각형 구멍에만 접근한다는 제한이 있는데, 오히려 오버피팅되는 경향
=> irregular mask를 다루기 위해 partial convolutional layer를 제안한다. 
- **partial convolutional layer** : masked and re-normalized conv를 mask-update step으로 만드는 것. segmentation-aware conv에서 참조하지만 이 논문에서는 binary mask가 주어졌을 때 각 레이어에서 non-hole region에 따라 결과가 정해진다.  
- **automatic mask update step**을 통해 unmasked 부분에서 마스크를 지워나간다. -> 충분한 레이어가 있으면 큰 마스크도 제거 가능.  

## 2. Related Work
- Non-learning : only handle narrow holes
> patch-based method(large computation cost)
- Deep learning based method 
> Content Encoder 결과를 postprocessing 함. refinement network도 사용하기도 하고, global&local discriminator를 활용하기도 하고, poisson blending을 postprocessing으로 사용.
> mask placeholder value를 무시하려는 노력 > latent space에서 corrupted image에 closest encoding 찾기, 외부 데이터 없이 스스로 corrupted image 완성 -> 하지만 매 이미지마다 다른 하이퍼 파라미터 필요, 여러번 반복 필수
- 이 논문은 hole region에서 placeholder value에 의존하지 않고 single feedforward pass와 skip link 이용으로 좋은 결과가 나온다.
-  masked or reweighted convolution operation의 활용이라고 할 수 있다. (ex. pixelCNN, soft attention mask, reweighted convolution, shepard convolution, mask convolution->reweighting denominator and updated mask)

## 3. Approach
### 3.1 Partial Convolutional Layer
W는 conv filter weight, b는 bias, X는 feature value, M은 corresponding binary mask  
![image](https://user-images.githubusercontent.com/55138488/110076755-5cdf4780-7dc8-11eb-9d0e-12417685588f.png)  
The scaling factor sum(1)/sum(M) 는 마스크가 없는 input(=valid input)의 다양한 양을 조정하기 위해 적절한 스케일링을 위해 적용.  
valid input이 하나라도 있으면 그 location은 valid하다고 1로 마크하고 아닐 경우 0으로 해서 mask를 업데이트 한다.  
### 3.2 Network Architecture and Implementation  
**Implementation** straight forward implementation은 binary mask를 정의하고 partial 과 같은 사이즈의 커널로 fixed convolution을 이용해 업데이트한다.  
**Network Design** UNet-like architecture, skip link는 두개의 feature map과 두 개의 mask를 각각 concat하여 다음 partial conv의 feature과 mask input으로 사용한다. 마지막 partial conv에서는 모델이 non=hole pixel을 복사하도록 original input과 original mask를 concat하여 포함한다.  
**Partial Convolution as Padding** 보통의 패딩대신 이미지 경계에서 적절한 masking으로 partial conv를 사용했는데 이로인해 inpainted content 의 image 경계에서 invalid value에 영향을 받지 않게 되었다.  

### 3.3 Loss Functions
- ![image](https://user-images.githubusercontent.com/55138488/110080634-0f65d900-7dce-11eb-812b-944c6619b809.png)  
- ![image](https://user-images.githubusercontent.com/55138488/110080700-2e646b00-7dce-11eb-9fd2-23e3461f2acd.png)  
I_comp는 raw output 이지만 non-hole pixel들은 GT로 설정된 image이다. N은 ![image](https://user-images.githubusercontent.com/55138488/110081429-412b6f80-7dcf-11eb-98b7-1e587eb11209.png)에서 element 개수이고, ![image](https://user-images.githubusercontent.com/55138488/110081429-412b6f80-7dcf-11eb-98b7-1e587eb11209.png)
는 pretrained VGG-16의 higher level feature space로 I를 project한 것이고, 이때 p는 p번째 activation map(pool1, pool2, pool3 사용)을 의미. 이 activation map들의 l1을 구한 것이 perceptual loss.  
- ![image](https://user-images.githubusercontent.com/55138488/110081686-a717f700-7dcf-11eb-8ab0-e01b7943074d.png)  
autocorrelation(Gram matrix)을 각 feature map에 적용하고 L1을 구한 것이 style-loss.  
K_p는 normalization factor 1/(C_p*H_p*W_p)  
- ![image](https://user-images.githubusercontent.com/55138488/110082621-f14da800-7dd0-11eb-936c-ca91adae0a3e.png)  
TV loss 는 hole 지역의 1-pixel dilation region인 R에서 smoothing penalty
- 최종 loss ![image](https://user-images.githubusercontent.com/55138488/110087124-98810e00-7dd6-11eb-9ceb-58f4de41393c.png)   
- ablation study  
![image](https://user-images.githubusercontent.com/55138488/110087415-f7df1e00-7dd6-11eb-9e90-99f2212816e7.png)  
b-> style loss 필요, f-> style loss 가 작으면 fish scale 아티팩트, j-> perceputal loss가 없으면 grid-shaped  

## 4. Experiment
### 4.1 Irregular Mask Dataset 
mask data(random streaks and holes of arbitrary shapes): 55116 training / 24866 testing (512x512 size) -> add random dilation, rotation, cropping 해서 train과 test 진행
또 image border에 mask가 있는 경우와 없는 경우로 test set 나눠서 진행
hole size에 따라 6개의 카테고리로 나눠서 각 카테고리마다 1000개의 mask를 포함하도록함.  
### 4.2 Training Process
**Training Data** ImageNet dataset, Places2 dataset, CelebA-HQ  
**Initial Training and Fine-Tuning** 구멍들 때문에 구멍들의 mean, variance 가 계산되며 BN 사용시 문제가 나타난다. => 초반 트레이닝 때는 learning rate를 0.0002로 사용하며 BN을 학습시키고, 후에 0.00005의 lr로 encoder의 BN 파라미터를 고정시키고, decoder에서는 BN을 계속 사용했다.  
### 4.5 Comparisons 
![image](https://user-images.githubusercontent.com/55138488/110091304-a84f2100-7ddb-11eb-8e43-adef96910f1a.png)  
![image](https://user-images.githubusercontent.com/55138488/110091745-21e70f00-7ddc-11eb-8017-69776fa2a4ee.png)  
![image](https://user-images.githubusercontent.com/55138488/110091793-30352b00-7ddc-11eb-8240-59510d5211f2.png)  
Conv는 hole placeholder values를 조정하는데 있어 distinct artifact가 생긴 것이 보임.
![image](https://user-images.githubusercontent.com/55138488/110091810-36c3a280-7ddc-11eb-8147-839f6fab49a5.png)  
![image](https://user-images.githubusercontent.com/55138488/110092208-ae91cd00-7ddc-11eb-9a1a-7ea7f3d0cb50.png)  
User study로 limited time 과 unlimited time 실험 수행/ image boundary 근처에 홀이 있는 경우와 없는 경우도 따로 report.  
-unlimited time: 다른 방식으로 만들어진 두 사진을 보고 시간 제한 없이 무엇이 더 realistic 한지 평가
-limited time: GT와 모든 방법을 비교해서 어떤 것이 더 natural 한지 선택  
=> 논문 method가 대부분 케이스에서 different time periods 와 hole-to-image area ratios에서 가장 우수함을 보임.

## 5. Discussion & Extension
- limitation : 문에서 bar 같은 sparsely structure image에 대해서는 실패했고, 가장 큰 구멍들에 대해서는 잘 안됐다. 
- extension to image super resolution : 
![image](https://user-images.githubusercontent.com/55138488/110092541-0d574680-7ddd-11eb-9668-9417f2b8e709.png)  




