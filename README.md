# YOLOv8训练500张图像的珊瑚目标检测数据集 数据集包含14个类别 YOLO格式模型训练
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9d34825ad18c4628a4770794a17a2b27.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2b79f0b44b8647258a1256df36d8f9f8.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7d10a9d37e564d338652f5e7b89ef370.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eade23c8d57e49cf892be17c3a91d92b.png)
使用YOLOv8来训练一个包含500张图像的珊瑚目标检测数据集。这个数据集包含14个类别，已标注为YOLO格式，可以直接用于模型训练。

数据集描述
数据量：500张图像
类别：
0: Arborescent（树状的）
1: Caespitose-a（丛生的-a）
2: Caespitose-b（丛生的-b）
3: Columnar（柱状的）
4: Corymbose（伞房状的）
5: Digitate（指状的）
6: Encrusting（附生的）
7: Foliose（叶状的）
8: Massive-Faviidae（巨型的-海葵科）
9: Massive-Merulinidae（巨型的-梅鲁利亚科）
10: Massive-Mussidae（巨型的-穆斯科科）
11: Massive-Poritidae（巨型的-孔穴科）
12: Solitary（孤立的）
13: Tabular（表状的）
标注格式：YOLO格式
应用场景：珊瑚目标检测
数据集组织
假设你的数据集目录结构如下：

深色版本
coral_detection_dataset/
├── images/
│   ├── train/
│   │   ├── 000001.jpg
│   │   ├── 000002.jpg
│   │   └── ...
│   ├── val/
│   │   ├── 000001.jpg
│   │   ├── 000002.jpg
│   │   └── ...
│   └── test/
│       ├── 000001.jpg
│       ├── 000002.jpg
│       └── ...
├── labels/
│   ├── train/
│   │   ├── 000001.txt
│   │   ├── 000002.txt
│   │   └── ...
│   ├── val/
│   │   ├── 000001.txt
│   │   ├── 000002.txt
│   │   └── ...
│   └── test/
│       ├── 000001.txt
│       ├── 000002.txt
│       └── ...
└── data.yaml  # 数据配置文件
数据配置文件
创建或确认data.yaml文件是否正确配置了数据集路径和类别信息：

yaml
深色版本
train: ./images/train/  # 训练集图像路径
val: ./images/val/  # 验证集图像路径
test: ./images/test/  # 测试集图像路径

# Classes
nc: 14  # 类别数量
names: 
  - Arborescent
  - Caespitose-a
  - Caespitose-b
  - Columnar
  - Corymbose
  - Digitate
  - Encrusting
  - Foliose
  - Massive-Faviidae
  - Massive-Merulinidae
  - Massive-Mussidae
  - Massive-Poritidae
  - Solitary
  - Tabular  # 类别名称列表
数据集划分
将数据集划分为训练集、验证集和测试集。可以使用以下脚本：

python
深色版本
import os
import random
from shutil import copyfile

# 定义源目录和目标目录
source_images_dir = './coral_detection_dataset/images'
source_labels_dir = './coral_detection_dataset/labels'
target_train_dir = './coral_detection_dataset/images/train'
target_val_dir = './coral_detection_dataset/images/val'
target_test_dir = './coral_detection_dataset/images/test'
target_train_labels_dir = './coral_detection_dataset/labels/train'
target_val_labels_dir = './coral_detection_dataset/labels/val'
target_test_labels_dir = './coral_detection_dataset/labels/test'

# 创建目标目录
os.makedirs(target_train_dir, exist_ok=True)
os.makedirs(target_val_dir, exist_ok=True)
os.makedirs(target_test_dir, exist_ok=True)
os.makedirs(target_train_labels_dir, exist_ok=True)
os.makedirs(target_val_labels_dir, exist_ok=True)
os.makedirs(target_test_labels_dir, exist_ok=True)

# 获取所有图像文件
all_images = [f for f in os.listdir(source_images_dir) if f.endswith('.jpg')]
random.shuffle(all_images)

# 划分数据集
train_ratio = 0.8
val_ratio = 0.1
test_ratio = 0.1

train_split = int(train_ratio * len(all_images))
val_split = train_split + int(val_ratio * len(all_images))

train_images = all_images[:train_split]
val_images = all_images[train_split:val_split]
test_images = all_images[val_split:]

# 复制图像文件和对应的标注文件
def copy_files(image_list, target_image_dir, target_label_dir):
    for img in image_list:
        copyfile(os.path.join(source_images_dir, img), os.path.join(target_image_dir, img))
        label = img.replace('.jpg', '.txt')
        copyfile(os.path.join(source_labels_dir, label), os.path.join(target_label_dir, label))

copy_files(train_images, target_train_dir, target_train_labels_dir)
copy_files(val_images, target_val_dir, target_val_labels_dir)
copy_files(test_images, target_test_dir, target_test_labels_dir)
安装YOLOv8
如果你还没有安装YOLOv8，可以使用以下命令安装：

bash
深色版本
pip install ultralytics
训练模型
使用YOLOv8训练模型的命令非常简单，你可以直接使用以下命令开始训练：

bash
深色版本
cd path/to/coral_detection_dataset/

# 克隆YOLOv8仓库
git clone https://github.com/ultralytics/ultralytics.git
cd ultralytics

# 开始训练
python yolo.py detect train data=../data.yaml model=yolov8n.pt epochs=100 imgsz=640 batch=16
在这个命令中：

data=../data.yaml：指定数据配置文件。
model=yolov8n.pt：指定预训练权重，这里使用的是YOLOv8的小模型。
epochs=100：训练轮数。
imgsz=640：输入图像的大小。
batch=16：批量大小。
模型评估
训练完成后，可以使用以下命令评估模型在验证集上的表现：

bash
深色版本
python yolo.py detect val data=../data.yaml model=runs/detect/train/weights/best.pt imgsz=640
这里的runs/detect/train/weights/best.pt是训练过程中产生的最佳模型权重文件。

模型预测
你可以使用训练好的模型对新图像进行预测：

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/100ce4e10ec549ae8728a8a3c049100f.png)

python yolo.py detect predict source=path/to/your/image.jpg model=runs/detect/train/weights/best.pt imgsz=640 conf=0.4 iou=0.5
查看训练结果
训练过程中的日志和结果会保存在runs/detect/目录下，你可以查看训练过程中的损失、精度等信息。

数据增强
为了进一步提高模型性能，可以使用数据增强技术。以下是一个简单的数据增强示例：

安装albumentations库：
pip install -U albumentations
在yolo.py中添加数据增强：
python
深色版本
import albumentations as A
from albumentations.pytorch import ToTensorV2
import cv2
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/313af62400fe4e7898b30bc1e9e466da.png)

# 定义数据增强
transform = A.Compose([
    A.RandomSizedCrop(min_max_height=(400, 640), height=640, width=640, p=0.5),
    A.HorizontalFlip(p=0.5),
    A.VerticalFlip(p=0.5),
    A.Rotate(limit=10, p=0.5, border_mode=cv2.BORDER_CONSTANT),
    A.ColorJitter(brightness=0.2, contrast=0.2, saturation=0.2, hue=0.2, p=0.5),
    A.GaussNoise(var_limit=(10.0, 50.0), p=0.5),
    A.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
    ToTensorV2()
], bbox_params=A.BboxParams(format='yolo', label_fields=['class_labels']))

# 在数据加载器中应用数据增强
def collate_fn(batch):
    images, targets = zip(*batch)
    transformed_images = []
    transformed_targets = []

    for img, target in zip(images, targets):
        bboxes = target['bboxes']
        class_labels = target['labels']
        augmented = transform(image=img, bboxes=bboxes, class_labels=class_labels)
        transformed_images.append(augmented['image'])
        transformed_targets.append({
            'bboxes': augmented['bboxes'],
            'labels': augmented['class_labels']
        })

    return torch.stack(transformed_images), transformed_targets
注意事项
数据集质量：确保数据集的质量，包括清晰度、标注准确性等。
模型选择：可以选择更强大的模型版本（如YOLOv8m、YOLOv8l等）以提高性能。
超参数调整：根据实际情况调整超参数，如批量大小（batch）、图像大小（imgsz）等。
监控性能：训练过程中监控损失函数和mAP指标，确保模型收敛。
通过上述步骤，你可以使用YOLOv8来训练一个珊瑚目标检测数据集，并使用训练好的模型进行预测
