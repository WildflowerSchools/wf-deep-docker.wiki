# Build OpenCV
export VERSION=0
docker build -t wildflowerschools/wf-deep-docker:cuda10.2-opencv-base-v$VERSION -f opencv-base.dockerfile .

# Build Darknet
export VERSION=0
docker build -t wildflowerschools/wf-deep-docker:cuda10.2-darknet-training-v$VERSION -f darknet-training.dockerfile .

# Train Yolo
docker run -d --name darknet-yolov3-training --rm --gpus all \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/darknet-training/data/coco:/build/darknet/data/coco \
    -v /data/darknet-training/data/wf:/build/darknet/data/wf \
    -v /data/darknet-training/data/yolov3:/build/darknet/backup \
    wildflowerschools/wf-deep-docker:cuda10.2-darknet-training-v$VERSION \
    --yolo yolov3 \
    --gpus 0,1 \
    --subdivisions 64 \
    --coco-s3-url s3://wf-sagemaker-us-east-2/final_training_sets/wf-coco-gt-darknet-v0.3.tar.gz \
    --max-batches 3500

# Train v4
docker run -d --name darknet-yolov4-training --rm --gpus all \
    -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
    -v /data/darknet-training/data/coco:/build/darknet/data/coco \
    -v /data/darknet-training/data/wf:/build/darknet/data/wf \
    -v /data/darknet-training/data/yolov4:/build/darknet/backup \
    wildflowerschools/wf-deep-docker:cuda10.2-darknet-training-v$VERSION \
    --yolo yolov4 \
    --gpus 0,1 \
    --subdivisions 64 \
    --coco-s3-url s3://wf-sagemaker-us-east-2/final_training_sets/wf-coco-gt-darknet-v0.3.tar.gz \
    --max-batches 3500 \
    --img-size 704


# Run bash
docker run -ti --entrypoint '' --rm --gpus all \
 -v ${HOME}/.aws/credentials:/root/.aws/credentials:ro \
 -v /data/darknet-training/data/coco:/build/darknet/data/coco \
 -v /data/darknet-training/data/wf:/build/darknet/data/wf \
 -v /data/darknet-training/data/yolov3:/build/darknet/backup \
 wildflowerschools/wf-deep-docker:cuda10.2-darknet-training-v$VERSION bash

# Get Darknet mAP
./darknet detector map data/wf/wf_yolo.data ./backup/yolov3-spp.train.cfg ./backup/yolov3-spp_best.weights -iou_thresh 0.5 -points 101
wget https://wildflower-tech-public.s3.us-east-2.amazonaws.com/models/alphapose/yolov3-spp.weights
./darknet detector map data/wf/wf_yolo.data ./cfg/yolov3-spp.cfg ./yolov3-spp.weights -iou_thresh 0.5 -points 101

# Yolo
wget https://wildflower-tech-public.s3.us-east-2.amazonaws.com/models/alphapose/yolov3-spp.weights
wget https://raw.githubusercontent.com/pjreddie/darknet/master/data/coco.names -O data/wf/coco.names.full
cp data/wf/wf_yolo.data data/wf/wf_yolo.data
sed -i -E "s/classes.*=.*[[:digit:]]+/classes=80/g" data/wf/wf_yolo.data
sed -i -E "s/names.*=.*data\/wf\/coco.names/names=data\/wf\/coco.names.full/g" data/wf/wf_yolo.data
./darknet detector map data/wf/wf_yolo.data ./cfg/yolov3-spp.cfg ./yolov3-spp.weights -iou_thresh 0.5 -points 101


# Generate Coco mAP
apt install -y vim
vi ~/.aws/credentials

wget https://wildflower-tech-public.s3.us-east-2.amazonaws.com/models/alphapose/yolov3-spp.weights

./darknet detector valid ./data/wf/wf_yolo.data cfg/yolov3-spp.cfg ./yolov3-spp.weights -out coco -thresh .25

python3 scripts/s3_download.py --s3-file-url s3://wf-sagemaker-us-east-2/final_training_sets/wf-coco-gt-yolo-v0.1.tar.gz --dest /build/darknet/data/

tar -xvf ./data/wf-coco-gt-yolo-v0.1.tar.gz -C /build/darknet/data

pip3 install wf-pycocotools
pip3 install scikit-learn
pip3 install scikit-image

python3 ./scripts/map_score.py --coco-ann-file /build/darknet/data/wf-coco-gt-yolo-v0.1/wf-val.json --res-file /build/darknet/results/coco.json


./darknet detector valid ./data/wf/wf_yolo.data cfg/yolov3-spp.train.cfg ./backup/yolov3-spp_best.weights -out coco -thresh .25

VIM Fix Ann File
-------------
%s/"category_id": 2/"category_id": 1/g
%s/"category_id": 3/"category_id": 1/g

VIM Fix Det File
-------------
!g/"category_id" 1\,/d

python3 ./scripts/map_score.py --coco-ann-file /build/darknet/data/wf-coco-gt-yolo-v0.1/wf-val.json --res-file /build/darknet/results/coco.json
