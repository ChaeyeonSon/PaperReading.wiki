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