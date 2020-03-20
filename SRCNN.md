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
**Patch Extraction and Representation**  

<img width="358" alt="fig2" src="https://user-images.githubusercontent.com/55138488/77151540-7dd85b00-6ad9-11ea-85f6-f6376c9ca823.PNG">
