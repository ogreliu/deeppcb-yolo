# DeepPCB YOLO 格式数据集

PCB（印刷电路板）工业缺陷检测数据集，已转换为标准 YOLO 目标检测格式。

## 数据来源

- 原始仓库：[tangsanli5201/DeepPCB](https://github.com/tangsanli5201/DeepPCB)
- 原始许可：MIT
- 原始格式：`x1 y1 x2 y2 class_id`（绝对像素坐标，class 1~6）
- 本仓库已完成格式转换与校验

## 内容

| 项目 | 数量 |
|---|---|
| 图片 | 1500 张（640x640 JPG） |
| 标注 | 1500 个（YOLO txt） |
| 标注框总数 | 10013 |
| 类别数 | 6 |

### 类别

| ID | 名称 | 说明 | 标注数 |
|---|---|---|---|
| 0 | open | 开路 | 1942 |
| 1 | short | 短路 | 1506 |
| 2 | mousebite | 鼠咬（边缘缺损） | 1965 |
| 3 | spur | 毛刺 | 1625 |
| 4 | copper | 多余铜 | 1474 |
| 5 | pin-hole | 针孔 | 1501 |

## 目录结构

```
.
├── images/          # 1500 张缺陷图
├── labels/          # 1500 个 YOLO 标注（与图片同名）
├── data.yaml        # YOLO 数据集配置
└── README.md
```

标注行格式（标准 YOLO）：

```
class_id  x_center  y_center  width  height    # 全部归一化到 0~1
```

## 使用方式

```python
from ultralytics import YOLO

model = YOLO("yolo11s.pt")
model.train(data="data.yaml", epochs=100, imgsz=640)
```

```bash
# 或命令行
yolo detect train data=data.yaml model=yolo11s.pt epochs=100 imgsz=640
```

## 注意

- `data.yaml` 中 `train` 与 `val` 目前都指向 `images/`（原始数据集未提供划分）。训练前建议按 8:2 自行划分，或修改 `data.yaml` 指向新的子目录。
- 原始 DeepPCB 每张图片对应同一 PCB 板的不同裁剪区域；每组另有无缺陷模板图 `*_temp.jpg`（本仓库未包含）。

## 许可

数据遵循原始数据集 MIT 许可。
