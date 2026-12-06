# 实验运行说明

以下命令均在 `labs/` 目录执行。默认使用 CPU、`seed=42`，每组实验使用独立输出目录。再次运行同一组实验时，请给 `--out` 指定一个新的目录，程序不会覆盖已有结果。

## 实验一：PyTorch 基础与梯度下降比较

```bash
python lab1.py --lr 0.01 --out outputs/l1_lr001
python lab1.py --lr 0.1 --out outputs/l1_lr01
python lab1.py --lr 0.5 --out outputs/l1_lr05
```

## 实验二：多元线性回归与逻辑回归

```bash
python lab2.py --task regression --out outputs/l2_reg_base
python lab2.py --task regression --lr 0.1 --out outputs/l2_reg_lr
python lab2.py --task regression --batch-size 128 --out outputs/l2_reg_batch
python lab2.py --task binary --out outputs/l2_bin_base
python lab2.py --task binary --lr 0.1 --out outputs/l2_bin_lr
python lab2.py --task binary --batch-size 128 --out outputs/l2_bin_batch
```

## 实验三：全连接网络与卷积网络分类

```bash
python lab3.py --dataset iris --epochs 100 --out outputs/l3_iris16
python lab3.py --dataset iris --epochs 100 --hidden 32 --out outputs/l3_iris32
python lab3.py --dataset mnist --download --out outputs/l3_mnist
python lab3.py --dataset cifar10 --download --out outputs/l3_cifar
```

MNIST 和 CIFAR-10 首次下载需要网络。已有完整 `data/` 目录时可去掉 `--download`。

## 实验四：RNN 与 LSTM 字符级文本生成

```bash
python lab4.py --model rnn --out outputs/l4_rnn24
python lab4.py --model lstm --out outputs/l4_lstm24
python lab4.py --model lstm --seq-len 48 --out outputs/l4_lstm48
```

默认读取脚本同目录的 `corpus.txt`。每组保存训练记录、最终指标及生成文本。

## 调试与输出

需要快速检查环境和代码时，可在命令末尾加 `--smoke`，并使用另外的输出目录。图像分类的 smoke 模式使用人工数据，只用于调试，不能作为正式实验结果。

各组输出包括 `config.json`、`metrics.json`、`history.csv` 和相关曲线；分类任务还保存预测与混淆矩阵，字符生成任务保存 `generated.txt`。部分任务会生成 `best.pt`，这些运行产物由 `.gitignore` 排除。
