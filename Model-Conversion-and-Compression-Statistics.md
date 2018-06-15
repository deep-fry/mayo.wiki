Conversion
===

name            | net                     | baseline      | pretrained                      | retrained
-----           | ---                     | ---           | --                              | -------
AlexNet         | [PyTorch][alexnet]      | 56.55%/79.09% | [55.86%/78.60%][alexnet_pre]    | [56.47%/79.05%][alexnet_re]
SqueezeNet v1.0 | [PyTorch][squeezenet]   | 58.10%/80.42% | [56.45%/79.24%][squeezev10_pre] | [57.75%/80.36%][squeezev10_pre] [3]
SqueezeNet v1.1 | [PyTorch][squeezenet]   | 58.19%/80.62% | [56.99%/79.78%][squeezev11_pre] | [57.90%/80.28%][squeezev11_pre] [3]
Inception V3    | [TF-Slim][inception_v3] | 78.0%/93.9%   | [77.98%/93.94%][inception_pre]  | Not necessary
MobileNet V1    | [TF-Slim][mobilenet_v1] | 70.7%/89.5%   | [70.53%/89.57%, 70.75%/89.53%][mobilenet_pre] [1]  | Not necessary
VGG-16          | [TF-Slim][vgg16]        | 71.5%/89.8%   | 65.69%/86.61% [2]                | [70.82%/89.93%][vgg_re]
VGG-16bn          | [Pytorch][vgg16bn]    | 73.37%/91.5%  | [72.56%/91.09%][vgg16bn]           | Not necessary
ResNet18         | [Pytorch][resnet18]    | 69.76%/89.08%  | [68.98%/88.68%][resnet18]           | Not necessary

\[1] With `fill=True` and `fill=False` respectively.

\[2] Result from [#8](https://github.com/admk/mayo-dev/issues/8).

\[3] Retrained for around 25 epochs starting from the pretrained models.

[alexnet]: https://github.com/pytorch/vision/blob/master/torchvision/models/alexnet.py
[squeezenet]: https://github.com/pytorch/vision/blob/master/torchvision/models/squeezenet.py
[inception_v3]: https://github.com/tensorflow/models/blob/master/research/slim/nets/inception_v3.py
[mobilenet_v1]: https://github.com/tensorflow/models/blob/master/research/slim/nets/mobilenet_v1.py
[vgg16]: https://github.com/tensorflow/models/blob/master/research/slim/nets/vgg.py
[squeezev10_pre]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBNTIzYm8tcXR5WFE
[squeezev11_pre]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBQ3FDT3ViaUdoS28
[inception_pre]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBSVI5cDdnYldTNG8
[alexnet_pre]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBbS1QOXhHTWNKQ2c
[mobilenet_pre]: https://drive.google.com/drive/folders/0B_KUNNVmrtyYei1BU1g3QjFtZGM
[vgg_re]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBVDNnSFdIMjF1aFU
[alexnet_re]: https://drive.google.com/drive/folders/0BzeQtEi5iRFBbS1QOXhHTWNKQ2c
[vgg16bn]: https://drive.google.com/drive/folders/1MGFU5zG1X2wsUwwRtpSedYzjIluwtQ8k
[resnet18]: https://drive.google.com/drive/folders/19vJO4idzLcAS2ZVkbFtxw__b7swHhz3F

Compression
===

Pruning
---

**Our Results**

Network| Size | CR  | top1 error (%)       | top5 error (%)       
--------  | ------- | -------- | -------- |-------
[LeNet5](https://drive.google.com/drive/folders/0BzeQtEi5iRFBdG90eTlLbGVOUjA)| 1.11% | 90.1x     |  0.7%  | - 
[CifarNet](https://drive.google.com/drive/folders/0BzeQtEi5iRFBTDRWMGJ5VlFIbEk)| 4.16% | 24.0x     |  18.81%  | 1.28% 
[CifarNet-baseline](https://drive.google.com/drive/folders/0BzeQtEi5iRFBTDRWMGJ5VlFIbEk)| - | -     |  18.35%  | 1.35%
[AlexNet](https://drive.google.com/drive/folders/0BzeQtEi5iRFBUHNsSzNaMkZrTG8)| 4.58% | 21.83x     |  45.41%  | 21.6%
[AlexNet-baseline](https://drive.google.com/drive/folders/0BzeQtEi5iRFBbS1QOXhHTWNKQ2c)| - | -     |  44.14%  | 21.4%
[SqueezeNet10](https://drive.google.com/drive/folders/1RlhHtNOsSzzVgcFmuedbpUCIQYIaR5_p?usp=sharing)| 48.25% |   2.07x   | 43.82%      | 20.87%
[SqueezeNet10-baseline](https://drive.google.com/drive/folders/0BzeQtEi5iRFBNTIzYm8tcXR5WFE?usp=sharing)| - |   -   | 43.55%      | 20.76%
[SqueezeNet11](https://drive.google.com/drive/folders/1yUmR21Cf-Oq0tzDm-YsuAceBL57aAJX0?usp=sharing)| 46.35% |    2.16x  | 43.74%      | 20.58%
[SqueezeNet11-baseline](https://drive.google.com/drive/folders/0BzeQtEi5iRFBQ3FDT3ViaUdoS28?usp=sharing)| - |   -           | 43.01%      | 20.22%
[Mobilenet]()| - |   -           | 29.47%      |  10.05%
[Mobilenet-baseline]()| - |   -           |  -      |  -
[Resnet18](https://drive.google.com/drive/folders/1n5_-YsnoYgx784F1uxLL-eEUHnwob0Au)| 19.50% |   5.13x           |  30.74%     |  10.87%
[Resnet18-baseline](https://drive.google.com/drive/folders/19vJO4idzLcAS2ZVkbFtxw__b7swHhz3F)| - |   -           |  31.02%     |  11.32%

**Deep Compression**

name    | baseline   | baseline accuracy       | density | accuracy
---     | ---        | ---                     | ---     | ---
AlexNet | [11%][dc]  | [57.22%/80.27%][dc] [1] |         |
VGG-16  | [7.7%][dc] | [68.83%/89.09%][dc] [1] |         |

\[1]: After all compression pipeline stages.

[dc]: https://arxiv.org/pdf/1510.00149.pdf

[**Paper Results**](http://papers.nips.cc/paper/6165-dynamic-network-surgery-for-efficient-dnns.pdf)

Network| Size | CR  | top1 (%)       | top5 (%)       
--------  | ------- | -------- | -------- |-------
[LeNet5](https://drive.google.com/drive/folders/0BzeQtEi5iRFBdG90eTlLbGVOUjA)| - | 108x     |  0.91%  | - 
AlexNet| - | 17.7x     |  43.09%  | - 


