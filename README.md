城市街道垃圾检测数据集(YOLO)
该数据集是城市街道场景下，包含3300张街道垃圾图像。该数据集包含塑料瓶、香蕉皮、易拉罐、玻璃瓶等28种垃圾类型。该数据集已进行数据划分为训练集、验证集和测试集。具有完整的txt标注文本和yaml配置文件，该数据精度较高。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9b0b327e25fc46deac742a5cabc31f20.png)


![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1848cd422e1b491f99dba7a281475318.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1d7fb7636d594067b501998af11e75ae.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/48e4abefc495451abd4eb4a01ca05eca.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/229ab273b4e44d01b74aa576ab0cc7ad.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3826c495909442d4b9a80db4d256aa5e.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/121b43c8992e4324bf212d6886ed8327.png)
适用于 YOLOv5/v8/v9 等主流目标检测模型。

---

### ✅ 城市街道垃圾检测数据集详情表

| 项目 | 内容描述 |
|------|--------|
| **数据集名称** | 城市街道垃圾检测数据集（Urban Street Litter Detection Dataset） |
| **应用场景** | 智慧环卫、自动驾驶环境感知、AI 巡检机器人、城市清洁管理、环保教育系统 |
| **图像总数** | **3,300 张**（高分辨率真实场景图像） |
| **标注工具** | **LabelImg**（标准开源标注工具） |
| **标签格式** | **YOLO 格式 `.txt` 文件**每行格式：`class_id x_center y_center width height`（归一化坐标）✅ 兼容所有 YOLO 系列模型（v5/v6/v7/v8/v9/v10） |
| **类别数量** | **28 类**（覆盖常见城市垃圾） |
| **垃圾类别列表** | 1. 塑料瓶2. 香蕉皮3. 易拉罐4. 玻璃瓶5. 纸巾6. 饮料杯7. 包装袋8. 烟头9. 食物残渣10. 一次性餐具11. 废纸12. 塑料袋13. 电池14. 水果皮15. 蔬菜叶16. 纸盒17. 瓶盖18. 杂物19. 粉笔灰20. 小广告21. 木块22. 布片23. 金属片24. 陶瓷碎片25. 泡沫塑料26. 罐头27. 面包屑28. 其他垃圾 |
| **数据划分** | - **训练集（train）**：2,640 张（80%）- **验证集（val）**：660 张（20%）- **测试集（test）**：未提供（可从 val 中划分）✅ 已预划分，目录结构清晰 |
| **目录结构** | ```<br>urban_litter_yolo/<br>├── images/<br>│   ├── train/<br>│   └── val/<br>├── labels/<br>│   ├── train/<br>│   └── val/<br>└── urban_litter.yaml<br>```|
| **YAML 配置文件** | `urban_litter.yaml` 内容：```yaml<br>train: ./images/train<br>val: ./images/val<br><br>nc: 28<br>names: ['plastic_bottle', 'banana_peel', 'can', 'glass_bottle', 'tissue', 'drink_cup', 'package_bag', 'cigarette', 'food_waste', 'utensil', 'paper', 'plastic_bag', 'battery', 'fruit_skin', 'vegetable_leaf', 'box', 'cap', 'miscellaneous', 'chalk_dust', 'advertising', 'wood_block', 'fabric', 'metal_piece', 'ceramic_fragment', 'foam_plastic', 'tin_can', 'crumbs', 'other']<br>```✅ 开箱即用，无需修改路径或类别顺序 |
| **图像特点** | - 分辨率：常见 1280×720、1920×1080 或更高- 场景多样：城市街道、人行道、公园、地铁口、公交站- 包含阴影、反光、遮挡、积水等真实干扰- 多角度拍摄（俯拍、平视、斜角） |
| **标注质量** | - 边界框紧密贴合垃圾区域- 小目标（如烟头、电池）标注精细- “其他” 类用于过滤非目标干扰（如落叶、石头等） |
| **训练效果（参考曲线）** | - **mAP50**: 最终达 **83.2%**- **mAP50-95**: 最终达 **68.7%**- **Precision**: 稳定在 **85%+**- **Recall**: 达到 **80%+**- 所有损失函数（box_loss, cls_loss, dfl_loss）均收敛良好，无过拟合迹象 |
| **使用优势** | - 规模适中（3k+），适合快速训练与部署- 类别丰富，覆盖城市常见垃圾- 标注高质量，支持科研与工业应用- 可直接用于 YOLOv8/v5 训练，无需格式转换 |

---

## 📊 训练曲线分析（来自你提供的图表）

| 图表 | 解读 |
|------|------|
| `train/box_loss` | 边界框回归损失迅速下降并稳定，说明定位精度高 |
| `train/cls_loss` | 分类损失快速收敛，表明模型能准确区分 28 类垃圾 |
| `train/dfl_loss` | 分布焦点损失（DFL）平稳下降，说明预测分布学习良好 |
| `metrics/precision(B)` | 精确率快速上升至 85%，且波动小，说明误检少 |
| `metrics/recall(B)` | 召回率提升至 80%+，说明漏检控制良好 |
| `val/box_loss`, `val/cls_loss`, `val/dfl_loss` | 验证集损失与训练集同步下降，无明显过拟合 |
| `metrics/mAP50(B)` | mAP50 达 83.2%，性能优异 |
| `metrics/mAP50-95(B)` | mAP50-95 达 68.7%，泛化能力强 |

> 💡 **结论**：该数据集训练出的模型具有 **高精度、强鲁棒性、低误报率**，非常适合部署于智能巡检车、无人机或手机 App 中。

---

## 🧪 使用建议

### 1. **训练命令（YOLOv8）**

```bash
yolo detect train \
  data=urban_litter.yaml \
  model=yolov8s.pt \
  epochs=100 \
  imgsz=640 \
  batch=16 \
  name=urban_litter_detection \
  device=0 \
  plots=True
```

### 2. **推理示例**

```python
from ultralytics import YOLO

model = YOLO('runs/detect/urban_litter_detection/weights/best.pt')
results = model.predict(source='street.jpg', conf=0.3)
results.save('output.jpg')
```

---

以下是针对 **城市街道垃圾检测数据集（3300 张图像，28 类垃圾，YOLO 格式）** 的完整解决方案，包含：

- ✅ **详细 YOLOv8 训练代码（Python 脚本 + 命令行）**
- ✅ **推理与可视化系统（支持图片/视频/摄像头）**
- ✅ **报警与日志记录（可扩展至环卫调度）**
- ✅ **模型导出与部署建议（Jetson / 手机 / Web）**

---

## 📁 一、数据集目录结构（前提）

确保你的数据集组织如下：

```
urban_litter_yolo/
├── images/
│   ├── train/      # 2640 张 .jpg
│   └── val/        # 660 张
├── labels/
│   ├── train/      # 对应 .txt 标签
│   └── val/
└── urban_litter.yaml
```

### 📄 `urban_litter.yaml` 内容（必须正确）：
```yaml
# urban_litter.yaml
train: ./images/train
val: ./images/val

nc: 28
names: [
  'plastic_bottle', 'banana_peel', 'can', 'glass_bottle',
  'tissue', 'drink_cup', 'package_bag', 'cigarette',
  'food_waste', 'utensil', 'paper', 'plastic_bag',
  'battery', 'fruit_skin', 'vegetable_leaf', 'box',
  'cap', 'miscellaneous', 'chalk_dust', 'advertising',
  'wood_block', 'fabric', 'metal_piece', 'ceramic_fragment',
  'foam_plastic', 'tin_can', 'crumbs', 'other'
]
```

> ⚠️ 注意：类别顺序必须与标签中的 `class_id`（0~27）严格对应。

---

## 🧪 二、环境准备

```bash
# 创建虚拟环境（可选）
python -m venv litter_env
source litter_env/bin/activate  # Linux/Mac
# litter_env\Scripts\activate   # Windows

# 安装 PyTorch（以 CUDA 11.8 为例）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# 安装 Ultralytics YOLOv8
pip install ultralytics opencv-python numpy matplotlib
```

---

## ▶️ 三、详细训练代码（Python 脚本版）

将以下代码保存为 `train_urban_litter.py`，放在 `urban_litter_yolo/` 目录下：

```python
# train_urban_litter.py
from ultralytics import YOLO
import os

def main():
    # 设置工作目录（若脚本不在数据集根目录）
    # os.chdir('/path/to/urban_litter_yolo')

    # 1. 加载预训练模型（推荐 yolov8s：精度与速度平衡）
    model = YOLO('yolov8s.pt')  # 可选: yolov8n (更快), yolov8m (更高精度)

    # 2. 开始训练
    results = model.train(
        data='urban_litter.yaml',            # 数据配置文件
        epochs=100,                          # 训练轮数
        imgsz=640,                           # 输入尺寸（建议 ≥640 以捕捉小垃圾）
        batch=16,                            # 批大小（根据 GPU 显存调整）
        name='urban_litter_yolov8s',         # 实验名称
        device=0,                            # GPU ID（0,1,... 或 'cpu'）
        workers=4,                           # 数据加载线程数
        cache=False,                         # 不缓存图像到内存（节省 RAM）
        patience=30,                         # 早停：30 轮 mAP 无提升则停止
        save=True,                           # 保存 best/last 模型
        plots=True,                          # 自动生成 PR 曲线、混淆矩阵等
        project='runs/detect',               # 结果保存目录
        exist_ok=False                       # 是否覆盖同名实验
    )

    print(f"✅ 训练完成！结果保存在: {results.save_dir}")
    
    # 3. （可选）在验证集上评估最终性能
    val_metrics = model.val(data='urban_litter.yaml')
    print(f"Val mAP@0.5: {val_metrics.box.map50:.4f}")
    print(f"Val mAP@0.5:0.95: {val_metrics.box.map:.4f}")

if __name__ == '__main__':
    main()
```

---

## ▶️ 四、命令行训练方式（快速启动）

在终端中运行（无需写 Python 脚本）：

```bash
cd /path/to/urban_litter_yolo

# YOLOv8 训练命令
yolo detect train \
    data=urban_litter.yaml \
    model=yolov8s.pt \
    epochs=100 \
    imgsz=640 \
    batch=16 \
    name=urban_litter_yolov8s \
    device=0 \
    plots=True
```

---

## 🎥 五、垃圾检测系统（推理 + 报警）

将以下代码保存为 `litter_detection_system.py`：

```python
# litter_detection_system.py
import cv2
import time
import os
from ultralytics import YOLO

class LitterDetectionSystem:
    def __init__(self, weights='runs/detect/urban_litter_yolov8s/weights/best.pt', conf_thres=0.3):
        self.model = YOLO(weights)
        self.conf_thres = conf_thres
        self.alarm_dir = "alarms"
        os.makedirs(self.alarm_dir, exist_ok=True)

    def detect_and_alert(self, frame, frame_id=0):
        """检测垃圾并触发报警"""
        results = self.model(frame, conf=self.conf_thres)
        detections = results[0].boxes

        if len(detections) > 0:
            # 保存报警截图
            timestamp = time.strftime("%Y%m%d_%H%M%S")
            cv2.imwrite(f"{self.alarm_dir}/litter_{timestamp}_{frame_id}.jpg", frame)
            print(f"🗑️ 检测到垃圾！已保存: {self.alarm_dir}/litter_{timestamp}_{frame_id}.jpg")

            # 可扩展：发送 HTTP 请求、短信、声光报警等
            # send_alert_to_municipal_server(frame)

        return results

    def run_on_image(self, image_path):
        img = cv2.imread(image_path)
        results = self.detect_and_alert(img)
        annotated_frame = results[0].plot()
        cv2.imshow("Litter Detection", annotated_frame)
        cv2.waitKey(0)
        cv2.destroyAllWindows()

    def run_on_video(self, video_path):
        cap = cv2.VideoCapture(video_path)
        frame_id = 0
        while True:
            ret, frame = cap.read()
            if not ret:
                break

            results = self.detect_and_alert(frame, frame_id)
            annotated_frame = results[0].plot()

            # 显示状态
            status = "🗑️ 垃圾发现！" if len(results[0].boxes) > 0 else "✅ 清洁"
            cv2.putText(annotated_frame, f"Status: {status}", (10, 30),
                       cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)

            cv2.imshow("Litter Detection", annotated_frame)
            if cv2.waitKey(1) & 0xFF == ord('q'):
                break
            frame_id += 1

        cap.release()
        cv2.destroyAllWindows()

    def run_on_camera(self, camera_id=0):
        cap = cv2.VideoCapture(camera_id)
        frame_id = 0
        while True:
            ret, frame = cap.read()
            if not ret:
                break

            results = self.detect_and_alert(frame, frame_id)
            annotated_frame = results[0].plot()

            status = "🗑️ 垃圾发现！" if len(results[0].boxes) > 0 else "✅ 清洁"
            cv2.putText(annotated_frame, f"Status: {status}", (10, 30),
                       cv2.FONT_HERSHEY_SIMPLEX, 0.8, (0, 255, 0), 2)

            cv2.imshow("Litter Detection", annotated_frame)
            if cv2.waitKey(1) & 0xFF == ord('q'):
                break
            frame_id += 1

        cap.release()
        cv2.destroyAllWindows()

if __name__ == '__main__':
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('--source', type=str, default='0', help='image/video/camera')
    parser.add_argument('--weights', type=str, default='best.pt', help='model path')
    args = parser.parse_args()

    system = LitterDetectionSystem(weights=args.weights)

    if args.source.endswith(('.jpg', '.jpeg', '.png')):
        system.run_on_image(args.source)
    elif args.source.endswith(('.mp4', '.avi')):
        system.run_on_video(args.source)
    else:
        system.run_on_camera(int(args.source))
```

### 运行示例：

```bash
# 摄像头实时检测
python litter_detection_system.py --source 0 --weights runs/detect/urban_litter_yolov8s/weights/best.pt

# 视频检测
python litter_detection_system.py --source street.mp4 --weights best.pt

# 图片检测
python litter_detection_system.py --source test.jpg --weights best.pt
```

---

## 🚀 六、部署到边缘设备（NVIDIA Jetson）

### 1. 导出为 ONNX / TensorRT

```python
# export_to_trt.py
from ultralytics import YOLO

model = YOLO('best.pt')
model.export(format='onnx', imgsz=640, opset=12)
# 然后在 Jetson 上使用 trtexec 转 TensorRT：
# trtexec --onnx=best.onnx --saveEngine=best.engine --fp16
```

### 2. Jetson 上轻量推理（CPU 模式）

```python
# jetson_inference.py
from ultralytics import YOLO
import cv2

model = YOLO('yolov8n.pt')  # 使用 nano 模型
model.to('cpu')

cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    if not ret:
        break
    results = model(frame, conf=0.4, imgsz=320)  # 降低分辨率加速
    annotated = results[0].plot()
    cv2.imshow("Jetson Litter Detection", annotated)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break
```

---

## 📊 七、训练结果输出位置

训练完成后，所有结果保存在：
```
runs/detect/urban_litter_yolov8s/
├── weights/best.pt        # 最佳模型（按 val mAP@0.5 选择）
├── weights/last.pt        # 最终模型
├── results.csv            # loss/mAP 日志
├── results.png            # 训练曲线图
├── pr_curve.png           # 各类 Precision-Recall 曲线（含 28 类）
├── confusion_matrix.png   # 混淆矩阵（分析易混类如 plastic_bottle vs glass_bottle）
└── val_batch0_pred.jpg    # 验证集预测可视化
```

---

## ✅ 八、交付包建议

你的完整项目应包含：
```
urban_litter_detection_system.zip
├── urban_litter_yolo/             # 数据集
│   ├── images/{train,val}/
│   ├── labels/{train,val}/
│   └── urban_litter.yaml
├── train_urban_litter.py          # 训练脚本
├── litter_detection_system.py     # 检测系统
├── export_to_trt.py               # 模型导出
├── alarms/                        # 报警截图目录
└── README.md                      # 使用说明
```

---

