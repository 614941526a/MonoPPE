# MonoPPE
Pedestrian Position Estimation from a Single Surveillance Image

## 1.环境配置 (Environment Setup)

本项目建议使用 [Conda](https://www.anaconda.com/) 进行环境管理。

### a. 创建虚拟环境
在项目根目录下运行以下命令，即可根据 `environment.yml` 自动安装所有依赖：

```bash
conda env create -f environment.yml
```

### b. 激活环境
在项目根目录下运行以下命令，即可根据 `environment.yml` 自动安装所有依赖：

```bash
conda activate positioning
```

### c. (可选) 手动安装核心依赖
-Python 3.11

-PyTorch

-yolo11

### d.依赖说明 (Dependencies)
本项目依赖于 OpenPose，请从官网配置相关环境：
推荐版本：openpose-1.7.0
下载链接：[https://github.com/CMU-Perceptual-Computing-Lab/openpose/releases]
，解压得到openpose文件夹

## 2.OpenPose 使用方法

在 `openpose` 文件夹下运行命令行工具，输入命令：

```bash
bin\OpenPoseDemo.exe \
--image_dir examples/media/ \
--write_images {OUTPUT_IMAGE_DIRECTORY_PATH} \
--write_json output_jsons/
```

运行举例
```bash
bin\OpenPoseDemo.exe --image_dir your_path/cam1 --write_images output_images --write_json output_jsons
```
<img width="829px" height="570px" alt="屏幕截图 2026-04-21 153907" src="https://github.com/user-attachments/assets/c02346ca-f1a4-4bce-aca3-7ecc8b9ee60a" />

json 文件中的 pose_keypoints_2d 字段记录了骨骼点的图像坐标以及置信度。
如
```bash
"pose_keypoints_2d":[483.24,921.747,0.0775208,468.508,948.163,0.940139,...]
```
（483.24,921.747）表⽰0号鼻⼦⻣骼点的图像坐标，0.0775208表⽰其置信度，其他⻣骼点按编号顺序依次向后排列

