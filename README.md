# 基于改进YOLOv8算法的钢材瑕疵辅助检测系统



# 概要
该项目提出了改进的YOLOv8算法。首先，提出了一种残差注意力机制，即带有残差连接的CBAM注意机制ResCBAM，并将其添加到YOLOv8模型的头部，以提升模型提取特征的能力，同时防止模型过拟合。GhostConv用于替代主干中的普通卷积，使模型更轻量化同时保证性能。同时，引入了WIOU损失函数，取代了原CIOU损失函数，以避免小靶点对损失函数产生过大影响的问题，并缓解数据集不平衡的问题。实验结果显示，与原始YOLOv8模型相比，所提出的改进YOLOv8模型mAP50的检测率为80.9%，显著提升了检测的准确性和效率，这对于保障产品质量和降低检测成本具有重要意义。该模型也部署在网页端，用户可以访问网页上传图片或拍照以供检测，并可保存结果。


# 数据集
数据集下载: https://pan.baidu.com/s/1K-mTgSJfhFrcVSO8MUqHbQ?pwd=6666 

已经按照80%-10%-10%的比例划分好了训练集,验证集和测试集

# 快速上手
1) 下载数据集，解压，并将相关文件夹移到项目中，最后的目录如下所示:

       yolov8_Imporved-Defect_detection
          ├── README.md
          ├── imgs
          ├── NEU-DET
          ├── ultralytics
          ├── train.py
          ├── requirements.txt

2) 配置环境
  命令: pip install -r requirements.txt
  注: 部分插件可能冗余,下载时注意版本号

3) 模型训练
  由于原工程与本机的ultralytics库存在版本冲突,无法使用命令行配置参数训练
  因此仅可通过train.py脚本启动.
  开始训练前,应注意:
  1.确定好训练权重,并更改训练参数的.yaml文件(在scales处取消注释,默认使用 m )
  2.更改数据.yaml文件中的路径,并确认分类数目和类别
  3.默认不使用官方预训练模型加速,若要开启预训练权重,请传参main(if_pretrain=True)

4) 模型保存
  训练时各种结果保存到 run/train1
  但本项目有待解决的bug,新一次训练既不会覆盖train1也不会生成一个新的目录,而是直接接入原来的train1
  解决办法是每一次训练后都将文件夹手动改至非'train1'的名字

5) 模型推理
    1.使用detect.py,详情请看脚本开头介绍
    2.可以将detect.py封装成上位机软件,命令如下:
      pyinstaller --noconsole --name="YOLO检测助手" detect.py


# 注意!
本工程仅改编非自创,原作请见以下链接:
https://github.com/LZY-233/yolov8_Imporved-Defect_detection?tab=readme-ov-file

# 参考文献
https://github.com/ultralytics/ultralytics
