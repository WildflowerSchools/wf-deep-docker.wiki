## Build pytorch
```
export VERSION=XX
docker build -t wildflowerschools/wf-deep-docker:cuda10.2-pytorch-base-v$VERSION -f pytorch-base.dockerfile .
```

## Build alphapose-base
```
export VERSION=XX
docker build -t wildflowerschools/wf-deep-docker:cuda10.2-alphapose-base-v$VERSION -f alphapose-base.dockerfile .
```

## Training
```
export VERSION=XX
export ALPHAPOSE_VERSION=XX
docker run -ti --rm --gpus all --ipc=host \
    --name alphapose-training-v$VERSION \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/alphapose-training/data:/build/AlphaPose/data \
    -v /data/alphapose-training/exp:/build/AlphaPose/exp \
    -v /data/alphapose-training/pretrained_models:/build/AlphaPose/pretrained_models \
    wildflowerschools/wf-deep-docker:cuda10.2-alphapose-base-v$ALPHAPOSE_VERSION \
    train \
    --detector wfyolov4 \
    --img-size 256 \
    --dataset-type wfcoco17 \
    --num-classes 1 \
    --epochs 300 \
    --dataset s3://wf-sagemaker-us-east-2/final_training_sets/wf-coco-gt-alphapose-v0.3.tar.gz \
    --batch-size 8 \
    --pretrained fast_421_res152_256x192
```

## Evaluate

### Bash into container
```
export VERSION=XX
docker run -ti --entrypoint '' --rm --gpus all --ipc=host \
    --name alphapose-inference-v$VERSION \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/alphapose-training/data:/build/AlphaPose/data \
    -v /data/alphapose-training/exp:/build/AlphaPose/exp \
    -v /data/alphapose-training/pretrained_models:/build/AlphaPose/pretrained_models \
    wildflowerschools/wf-deep-docker:cuda10.2-alphapose-base-v$VERSION bash
```

### Run evaluation script
```
./scripts/evaluate.sh \
    --detector-type yolov4 \
    --dataset-type wfcoco17 \
    --config ./data/cfgs/wf_res152_256x192.0.2.yolov4.yaml \
    --model ./data/weights/wf_res152_256x192.0.2.yolov4.pth \
    --coco-dir ./data/wf-coco/wf-coco-gt-alphapose-v0.3 \
    --eval-type keypoints
```

## Inference
```
export VERSION=XX
export ALPHAPOSE_VERSION=XX
docker run -ti --rm --gpus all --ipc=host \
    --name alphapose-inference-v$VERSION \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/alphapose-training/data:/build/AlphaPose/data \
    -v /data/alphapose-training/pretrained_models:/build/AlphaPose/pretrained_models \
    wildflowerschools/wf-deep-docker:cuda10.2-alphapose-base-v$ALPHAPOSE_VERSION \
    inference \
    --detector wfyolov4 \
    --pose-model wf_res152_256x192_yolov4 \
    --tracker-model jde_1088x608
```

```
docker run -ti --rm --gpus all --ipc=host \
    --entrypoint '' \
    --name alphapose-inference-v$VERSION \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/alphapose-training/data:/build/AlphaPose/data \
    -v /data/alphapose-training/pretrained_models:/build/AlphaPose/pretrained_models \
    -v /data/alphapose-training/data/test-images:/build/AlphaPose/input_images \
    wildflowerschools/wf-deep-docker:cuda10.2-alphapose-base-v$ALPHAPOSE_VERSION \
    bash
```

```
python ./scripts/demo_inference.py \
    --cfg /build/AlphaPose/data/pose_cfgs/wf_alphapose_config.yaml \
    --checkpoint /build/AlphaPose/pretrained_models/alphapose-wf_res152_256x192.0.2.yolov4.pth \
    --video /build/AlphaPose/input_images/09-30.mp4 \
    --outdir ./data/output \
    --gpus 1 \
    --detector yolov4
```

## Model locations on GPU

```
# Yolo Models:
#   Darknet Yolov3 - ./detector/yolo/data/yolov3-spp.weights
                   - ./detector/yolo/cfg/yolov3-spp.cfg
#   WF Yolov3 0.1  - /build/AlphaPose/data/cfgs/yolov3-spp.wf.0.1.weights
                   - /build/AlphaPose/data/cfgs/yolov3-spp.wf.0.1.cfg
#   WF Yolov3 0.2  - /build/AlphaPose/data/cfgs/yolov3-spp.wf.0.2.weights
                   - /build/AlphaPose/data/cfgs/yolov3-spp.wf.0.2.cfg
#   WF Yolov4 0.2  - /build/AlphaPose/data/cfgs/yolov4-spp.wf.0.2.weights
                   - /build/AlphaPose/data/cfgs/yolov4-spp.wf.0.2.cfg
# Pose Models:
#   Alphapose    - ./pretrained_models/fast_421_res152_256x192.pth
                 - ./configs/coco/resnet/256x192_res152_lr1e-3_1x-duc.yaml
#   WF1          - ./data/weights/wf_res152_256x192.0.1.pth
                 - ?
#   WF2          - ./data/weights/wf_res152_256x192.0.2.pth
                 - ./data/weights/wf_res152_256x192.0.2.dpg.pth
                 - ./data/cfgs/wf_res152_256x192.0.2.yaml
#   WF2 (yolov4) - ./data/weights/wf_res152_256x192.0.2.yolov4.pth
                 - ./data/cfgs/wf_res152_256x192.0.2.yolov4.yaml
```