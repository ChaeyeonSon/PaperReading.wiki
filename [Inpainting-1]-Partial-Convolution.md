# Image Inpainting for Irregular Holes Using Partial Convolution

## 1. Introduction
- Image inpainting : filling in holes in an image
- goal of this paper : inpainting for irregular hole patterns, semantically meaningful prediction smoothly without additional post-processing or blending oper.
- 기존 conv 딥러닝은 고정된 값으로 제거된 컨텐츠를 대체하는 방법이라 initial hole value에 많은 영향
- 또, post-processing 필요하지만 refinement도 artifact를 없애지는 못함.
- 많은 접근이 직사각형 구멍에만 접근한다는 제한이 있는데, 오히려 오버피팅되는 경향
=> irregular mask를 다루기 위해 partial convolutional layer를 제안한다. 