# 深度学习课程

本仓库保存四次课程实验的完整代码，课程 AI 项目托管于独立仓库。

| 项目 | 内容 | 代码 |
| --- | --- | --- |
| 实验一 | PyTorch 基础与梯度下降比较 | [lab1.py](labs/lab1.py) |
| 实验二 | 多元线性回归与逻辑回归 | [lab2.py](labs/lab2.py) |
| 实验三 | 全连接网络与卷积网络分类：Iris、MNIST、CIFAR-10 | [lab3.py](labs/lab3.py) |
| 实验四 | RNN 与 LSTM 字符级文本生成 | [lab4.py](labs/lab4.py) |
| 课程 AI 项目 | 拾音（ai-playlist-curator）——本地多模态 AI 智能歌单整理系统 | [独立仓库](https://github.com/lzcxvfs-maker/ai-playlist-curator)（另见 [project/README.md](project/README.md)） |

实验代码以课程学习包为基础，保留了原有 TODO 编号，编号对应的实现已完成。`lab_utils.py` 是共用训练与结果保存工具，`corpus.txt` 是实验四使用的语料。

## 安装与运行

已在 Windows、Python 3.11.16 环境完成实验，正式运行使用 CPU 和随机种子 42。依赖版本见 [requirements.txt](requirements.txt)；本机 PyTorch 和 torchvision 安装包带 `+cu130` 后缀，但实验不要求使用 GPU。

```bash
git clone https://github.com/lzcxvfs-maker/deep-learning-course.git
cd deep-learning-course
python -m venv .venv
```

Windows PowerShell 激活环境：

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS / Linux 激活环境：

```bash
source .venv/bin/activate
```

安装依赖并检查环境：

```bash
python -m pip install -r requirements.txt
cd labs
python check_environment.py
```

全部 16 组实验的命令见 [实验运行说明](labs/README.md)。MNIST 和 CIFAR-10 在首次运行时下载；运行结果保存在 `labs/outputs/`。语料随代码提供，图像数据集、模型权重和本机缓存不纳入 Git。
