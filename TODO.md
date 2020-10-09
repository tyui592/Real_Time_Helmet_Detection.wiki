#### Backbone
- [x] Hourglass [[Paper, ECCV 2016](https://arxiv.org/pdf/1603.06937.pdf)]
  - Usage: default (`--num-stack 1 --hourglass-inch 128 --increase-ch 0`)
- [ ] VGG
- [ ] ResNet
- [ ] CSPDarknet53

#### Neck
- [x] SPP (Spatial Pyramid Pooling) [[Paper, TPAMI 2015](https://arxiv.org/abs/1406.4729)]
  - Usage: `--neck-pool SPP` (default: `--neck-pool None`)
- [ ] SAM (Spatial Attention Module) [[Paper, ECCV 2018](https://arxiv.org/abs/1807.06521)]
- [ ] PAN (Path Aggregation Network) [[Paper, CVPR 2018](https://arxiv.org/abs/1803.01534)]


#### Head
- [x] CenterNet [[Paper, Arxiv 2019](https://arxiv.org/abs/1904.07850)]
  - Usage: default
- [ ] YOLOv3 [[Paper, Arxiv 2018](https://arxiv.org/abs/1804.02767)]
- [ ] FSAF (Feature Selective Anchor-Free) [[Paper, 2019 CVPR](https://arxiv.org/pdf/1903.00621.pdf)]

#### Layer
- [ ] Deformable Convolution

#### BoF (Bag of Freebies)
- [ ] CutMix data augmentation
- [ ] Mosaic data augmentation
- [ ] DropBlock regularization
- [ ] Cosine annealing scheduler [[Paper, ICLR 2017](https://arxiv.org/abs/1608.03983)]
- [x] Random training shapes
  - Usage: `--multiscale-flag --multiscale 320 640 64`
- [x] Focal Loss
  - Usage: default (`--focal-alpha 2.0 --focal-beta 4.0`)
- [ ] Smooth L1 Loss
- [ ] DIoU Loss
- [ ] IoU Loss


#### BoS (Bag of Specials)
- [x] Mish [[Paper, ECCV 2020](https://arxiv.org/abs/1908.08681)]
  - Usage: `--activation Mish`(default: `--activation ReLU`)
- [x] SPP (Spatial Pyramid Pooling) [[Paper, TPAMI 2015](https://arxiv.org/abs/1406.4729)]
  - Usage: `--pool SPP` (default: `--pool Max`)
- [x] Soft-NMS [[Paper, ICCV 2017](https://openaccess.thecvf.com/content_ICCV_2017/papers/Bodla_Soft-NMS_--_Improving_ICCV_2017_paper.pdf)]
  - Usage: `--nms soft-nms` (default: `--nms nms`)
- [ ] DIoU-NMS

#### Implementation
- [x] normalized (relative) coordinate prediction
  - Usage: `--normalized-coord` (The loss weight needs to be modified when using this flag.)
- [ ] Resume training
- [x] Single image prediction
- [ ] Load pretrained model
  - [ ] Load pretrained backbone
- [ ] Set learning rate per module differently
- [ ] Validation durning training
- [ ] Clean code
- [ ] [Loading a torchscript model in c++](https://github.com/tyui592/pytorch_to_cpp)
  - [x] Load model and Check prediction results ([outputs of python and c++ are slightly different](https://github.com/tyui592/pytorch_to_cpp/issues/2))
  - [x] Run at cpu and gpu
  - [ ] Demo
    - [ ] Inference with a single image or a video
    - [ ] Draw Bounding boxes
- [ ] Multisclae prediction
- [ ] Horizontal Flip prediction 
