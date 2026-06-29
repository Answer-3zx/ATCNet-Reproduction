# ATCNet 论文复现路线

## 1. 复现目标

本项目复现论文 *Physics-Informed Attention Temporal Convolutional Network for EEG-Based Motor Imagery Classification*（IEEE TII 2023，DOI: `10.1109/TII.2022.3197419`）。

复现分成两条必须区分的实验线：

1. **论文口径复现**：尽量还原作者在 2022 年公开代码中的训练和模型选择方法，用来核对论文的 85.38% subject-dependent 准确率。
2. **无测试集泄漏复现**：只用训练会话划分训练集和验证集，第二会话只做一次最终测试。作者最新版 README 对应的参考准确率是 81.10%。

第一条回答“能否重现论文数字”，第二条回答“模型在规范评估下表现如何”。两组结果不能混写。

## 2. 代码来源与冻结点

| 项目 | 值 |
| --- | --- |
| 作者仓库 | `https://github.com/Altaheri/EEG-ATCNet.git` |
| 本地作者远程 | `upstream` |
| 作者最新版基线 | `f01c80c1ca86ae7708c5075eb4d9663284d323b4` |
| 论文发表期代码 | `bec120f`（2022-09-14） |
| 作者最新版分支 | `main` |
| 本项目复现分支 | `codex/paper-reproduction` |

论文发表期代码仍完整保存在 Git 历史中。后续不会覆盖作者历史，而是在复现分支中增加可重复执行的配置、测试和实验记录。

## 3. 论文验收指标

### Subject-dependent（BCI Competition IV-2a 官方会话划分）

| Subject | Accuracy (%) | Kappa |
| ---: | ---: | ---: |
| 1 | 88.5 | 0.85 |
| 2 | 70.5 | 0.61 |
| 3 | 97.6 | 0.97 |
| 4 | 81.0 | 0.75 |
| 5 | 83.0 | 0.77 |
| 6 | 73.6 | 0.65 |
| 7 | 93.1 | 0.91 |
| 8 | 90.3 | 0.87 |
| 9 | 91.0 | 0.88 |
| **Mean** | **85.38** | **0.805** |

论文还报告 subject-independent（LOSO）平均准确率 **70.97%**、Kappa **0.613**。

实验存在随机波动。最终报告必须包含所有随机种子、均值、标准差和逐被试结果，不能只挑最好的一次。

## 4. 论文配置核对表

| 模块 | 论文/发表期代码配置 |
| --- | --- |
| 数据 | BCI Competition IV-2a，9 subjects，4 classes，22 EEG channels，250 Hz |
| 输入区间 | 每个 trial 的 1.5 s 到 6.0 s，共 1125 samples |
| 输入形状 | `(batch, 1, 22, 1125)` |
| CV-1 | 16 个时间卷积核，kernel size 64 |
| CV-2 | depthwise spatial convolution，depth multiplier 2 |
| Pool-1 | average pooling 8 |
| CV-3 | 32 个卷积核，kernel size 16 |
| Pool-2 | average pooling 7 |
| CV 输出 | 20 个时间向量，每个向量维度 32 |
| Sliding windows | 5 个、stride 1、每窗长度 16 |
| Attention | MHA，2 heads，key/head dimension 8，attention dropout 0.5 |
| TCN | 2 residual blocks，32 filters，kernel size 4，dilation 1/2，dropout 0.3 |
| TCN receptive field | 19；窗口长度 16 不超过 receptive field |
| 优化器 | Adam，learning rate 0.0009 |
| 训练 | batch size 64，最多 1000 epochs，patience 300，10 runs |
| 损失 | categorical cross-entropy |

## 5. 已发现的论文—代码差异

这些差异必须通过实验记录解决，不能悄悄选择一种实现：

- 作者最新版给 ATCNet 加入了新的 L2 和 max-norm 正则化；这不是论文发表期的原始实现。
- 论文写“所有窗口输出拼接后分类”，论文发表期代码默认是每个窗口分别 Dense 后取平均。
- 论文写权重使用 Glorot uniform 初始化；发表期 TCN 代码显式使用 `he_uniform`。
- 论文称输入为 raw/full-band、无 artifact removal；代码还会按训练会话统计量逐通道标准化。
- 论文口径脚本把第二会话同时用作验证、选最佳 checkpoint 和最终测试，因此存在测试信息泄漏。该协议只用于重现历史数字。
- 最新 `main_TrainValTest.py` 使用训练/验证/测试三分法，不能直接与论文 85.38% 数字比较。

## 6. 分阶段路线与过关条件

| 阶段 | 内容 | 过关条件 | 状态 |
| --- | --- | --- | --- |
| S0 | Git 与来源固定 | `upstream` 可追溯；作者最新版与复现分支分离 | 已完成（GitHub `origin` 待创建） |
| S1 | 论文审计 | 参数、指标和代码差异写入本文件 | 已完成 |
| S2 | 环境固定 | 输出 Python/TensorFlow/系统版本；模型可导入 | 待开始 |
| S3 | 数据集准备 | 18 个会话文件齐全；生成大小与哈希清单；不提交数据 | 待开始 |
| S4 | 预处理验证 | 每个 subject 训练/测试各 288 trials；形状、标签范围、标准化检查通过 | 待开始 |
| S5 | 模型结构验证 | CV 输出 `(20, 32)`、5 个 `(16, 32)` 窗口、参数量与论文差异可解释 | 待开始 |
| S6 | 单被试冒烟实验 | Subject 1 可训练、保存、载入、评估，日志可重放 | 待开始 |
| S7 | 论文口径全量实验 | 9 subjects × 10 runs；输出 Accuracy/Kappa/混淆矩阵 | 待开始 |
| S8 | LOSO 全量实验 | 9 folds；输出平均 Accuracy/Kappa | 待开始 |
| S9 | 规范三分法实验 | 测试集不参与调参；与作者最新版 81.10% 参考值比较 | 待开始 |
| S10 | 消融与报告 | CV/AT/SW/TC 消融、偏差分析、最终复现报告 | 待开始 |

## 7. 当前机器的现实约束

当前机器是 Apple Silicon (`arm64`) 和 macOS 15.6，而论文环境是 Python 3.7、TensorFlow 2.7、Ubuntu 20.04、NVIDIA RTX 2070。

因此 S2 会建立两个环境：

- **兼容环境**：用于快速检查数据、模型形状和代码正确性。
- **论文环境**：尽量固定 Python 3.7 + TensorFlow 2.7；在 Apple Silicon 上可能需要 `linux/amd64` 容器，完整训练会明显慢于论文 GPU。

若后续能使用 NVIDIA Linux 主机，再把全量实验迁移过去；配置、随机种子和结果格式保持不变。

## 8. 实验纪律

- 数据、模型权重和大体积输出不提交到 Git。
- 每次实验记录 commit、环境、数据哈希、随机种子、命令和耗时。
- 测试集只在约定的阶段使用。
- 任何偏离论文的改动都要在结果表中单独标注。
- 每一阶段先验证再进入下一阶段。

## 9. 复现工作区约定

后续新增内容统一放在本目录中，作者源码继续保留在仓库根目录：

```text
reproduction/
├── README.md       # 总路线、论文参数与阶段状态
├── environment/    # 环境锁定文件和安装说明
├── configs/        # 论文口径与规范评估配置
├── scripts/        # 数据检查、训练、评估和汇总脚本
├── tests/          # 预处理、张量形状和模型结构测试
├── notes/          # 实验日志与偏差分析
├── data/           # 本地数据，不提交 Git
└── artifacts/      # 权重、图表和运行输出，不提交 Git
```

目录会在对应阶段开始时创建，避免用空目录占位。
