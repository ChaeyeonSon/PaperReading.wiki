# Learning a Deep Convolutional Network for Image Super-Resolution(SRCNN)

## Abstract
SR에 딥러닝 방식을 적용하여 Low-Res img와 High-Res img사이의 end2end mapping을 CNN을 이용해 보여줌.  
traditional sparse-coding-based SR methods 는 deep conv net으로 보일 수 있으며, 그럼에도 논문의 방식은 전통적인 방식과는 다르게 모든 layer를 공동으로 optimize 가능

## 1. Introduction
최근의 SR은 example-based 방식으로, internal similarities 를 이용하거나 external exemplar pairs에서 mapping function 을 배우는 방식  
-> 데이터를 모델링하는데 어려움  
> 대표적인 external example-based 방식: sparse-coding-based method  
>   *  overlapping patches는 densely하게 추출되고 pre-processed 됨.
>   * patch들은 low-resolution dictionary 로 encode 됨.
>   * sparse coefficients 는 high-res dictionary 로 통과되어 high-res 패치를 재구성.
>   * overlapping reconstructed patches 는 모여서 output!
  
-> dictionary 를 optimize 하는 것에만 집중하고 이 pipeline에서 나머지 단계들은 거의 optimize 되지 않음  
=> 이 논문은 위의 pipeline이 deep CNN과 같음을 보이고 직접적으로 low->high end2end mapping을 하고자 함. 또 직접적인 dictionary 학습보다는 히든 레이어로 implicitly하게 학습.

**SRCNN의 특징**
 1. 매우 간단한 구조 
2. 적당한 수의 필터와 레이어로 CPU에서도 우수한 속도 > 기존방식 (fully-forward & X solve optimization problem) 
3. 복원 성능이 데이터셋이 클수록 모델이 클수록 향상된다.
  

## 2. Related Work
* **Image Super-Resolution**   
지금까지 접근법은 LR과 HR 패치 사이에서 매핑하는 법 학습 -> compact dictionary 학습을 다양하게  
Nearest Neighbor/ Sparse-coding-based methods
* **Convolutional Neural Networks**
powerful GPU로 효율적인 학습 가능, ReLU 로 인한 good quality의 빠른 수렴 가능, ImageNet 등 많은 데이터에 쉽게 접근 가능
* **Deep Learning for Image Restoration**
이미 image denoising 이나 post-deblurring denoising 등에서 multi-layer perceptron 이 적용된 연구가 존재한다.

## 3. Convolutional Neural Networks for Super-Resolution
### 3.1 Formulation
_**X**_ : ground truth high-resolution image  
_**Y**_ : pre-processed(interpolated) input image  
goal = _F(**Y**)_ as similar as possible to _**X**_  
_F_ = 1. Patch extraction and representation 2. Non-linear mapping 3. Reconstruction  

**Patch Extraction and Representation.**  
 이미지에서 dense하게 patch를 추출하는 것은 filter를 convolve하는 것과 같다.  
first layer operation F_1 : _F_1(Y)=max(0, W_1 * Y + B_1)_  
W_1, B_1 = filter(size _c x f_1 x f_1 x n_1_), biases(n_1 dimensional vector) 이며 ReLU적용  
<img width="358" alt="fig2" src="https://user-images.githubusercontent.com/55138488/77151540-7dd85b00-6ad9-11ea-85f6-f6376c9ca823.PNG">

**Non-linear Mapping.**  
 second layer operation F_2 : _F_2(Y) = max(0, W_2 * Y + B_2)_  
W_2 는 size _n_1 x 1 x 1 x n_2_, B_2 는 n_2-dimensional vector  
non-linearity 추가를 위해 여러 layer 추가 가능하지만 complexity가 올라간다.  
<img width="365" alt="fig3" src="https://user-images.githubusercontent.com/55138488/77153910-0eb13580-6ade-11ea-9b13-d36d385391c0.PNG">  

**Reconstruction.**  
 전통적인 방법에서 HR patch들이 average 되어 full image 를 구성하게 되는 것처럼 final HR image 구성 conv layer는  
_F(Y) = W_3 * F_x(Y) + B_3_  ,  W_3 의 size는 _n_2 x f_3 x f_3 x c_, B_3 는 c-dimensional vector  
W_3이 같은 image domain 에 있으면 단순 averaging filter, 아니라면 first projecting the coefficients onto image domain 후 averaging 으로 행동할 것이라 예상. 
> (여기에서 image domain 이 무엇을 의미하는지..?)

### 3.2 Relationship to Sparse-Coding-Based Methods
Fig 3으로 볼 수 있듯 sparse-coding-based method 는 CNN으로 볼 수 있다. 하지만 전통적인 방식과 달리 논문의 non-linear operator는 fully feed-forward 하여 효율적으로 계산될 수 있다.  
또 CNN에서는 전통적인 방식과 달리 LR dictionary, HR dictionary, non-linear mapping 이 모두 filter로 관련되어 optimize 될 수 있다.

### 3.3 Loss Function
Mean Squared Error 를 loss function 으로 사용하며 stochastic gradient descent 로 minimize. => high PSNR


## 4. Experiment
**Datasets.** 91 images로 학습; Set5(5 images) : upscaling factors 2,3,4의 성능 평가; Set14(14 images) : upsacling factor 3의 성능 평가  

**Comparisons.** Sparse Coding, K-SVD, Neighbor embedding+locally linear embedding, Neighbor embedding+non-negative least squares, Anchored Neighborhood Regression  

**Implementation Details.** 학습 이미지에서 32x32로 랜덤 크롭된 sub-images를 ground truth image로, low-resolution sample 을 위해 sub-image를 적절한 Gaussian kernel로 blur 처리하고, upscaling factor 로 sub-sample 후, 같은 factor로 bicubic interpolation을 사용해 upscaling 적용. 대략 24800개의 sub-image로 학습 가능.  
학습은 GTX 770으로 3일 정도 걸렸고, filter weight 는 random Gaussian distribution으로 intialize해서 사용하고, learning rate 는 첫번째와 두번째 필터에서는 10^-4, 세번째 필터에서는 10^-5를 사용.

**결과.** SRCNN은 모든 실험에서 평균 PSNR이 가장 높아 가장 좋은 성능을 보인다. 하지만 converge 면에서는 부족함을 보였는데 더욱 많은 training data로 오래 학습시켜야할 것 같다. 또 다른 방법들보다 sharp edge를 보이며, highest PSNR을 얻지 못한 케이스에서도 괜찮은 결과를 보임.  
Running Time 역시 가장 빠른 것을 확인 가능.


## 5. Further Analyses
**5.1 Learned Filters for Super_resolution**: 각 필터 들은 specific functionality를 가지며, 몇몇 거의 0에 가까운 dead filter 도 볼 수 있는데 충분히 오래 학습하면 나타나기도 한다.  
**5.2 Learning Super-Resolution from ImageNet**: 기존 데이터셋보다 ImageNet의 많고 다양한 데이터셋으로 학습을 했을 때 더욱 결과가 좋은 것을 볼 수 있다.  
**5.3 Filter Number & Size: ** filter 개수가 많을 수록 filter 크기 역시 reasonable한 수준에서 더 클 수록 더 좋은 결과를 얻을 수 있다. 하지만 속도는 느려지게 된다.  


## 6. Conclusion
SRCNN 은 약간의 pre/post processing만으로 LR 과 HR image 사이에서 end2end mapping으로 최적화 할 수 있는 방법이다. 이 구조는 다른 low-level vision 문제에 적용될 수 있다.