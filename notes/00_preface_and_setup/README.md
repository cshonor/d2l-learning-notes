# 00 Preface and Setup

## 安装深度学习框架和 d2l 软件包

这是《动手学深度学习》（D2L）官方推荐的稳定组合，版本严格匹配、兼容可靠。

在安装前请先确认本机是否有可用 NVIDIA GPU，以及 CUDA 版本是否为 11.3（GPU 方案需要）。

### Conda 快速开始（推荐）

你已经安装了 conda，建议先创建独立环境再安装依赖，避免版本冲突。

```bash
conda create -n d2l python=3.9 -y
conda activate d2l
```

然后根据你的设备选择 CPU 或 GPU 方案安装（见下文安装命令）。

### 完整安装命令（直接复制）

#### CPU 版（无显卡 / 笔记本）

```bash
pip install torch==1.12.0 torchvision==0.13.0 d2l==0.17.6 -i https://pypi.tuna.tsinghua.edu.cn/simple
```

#### GPU 版（NVIDIA 显卡 + CUDA 11.3）

```bash
pip install torch==1.12.0+cu113 torchvision==0.13.0+cu113 -f https://download.pytorch.org/whl/torch_stable.html -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install d2l==0.17.6 -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 版本兼容性说明

- `torch==1.12.0` 与 `torchvision==0.13.0` 为官方配对版本，避免接口和运行时错误。
- `d2l==0.17.6` 是 D2L v2 配套库，建议与 PyTorch 1.12.x 搭配使用。
- Python 版本建议 `3.8 ~ 3.10`，其中 `3.9` 通常最稳定。

### 安装验证（确认成功）

```bash
python -c "import torch,torchvision,d2l;print(torch.__version__,torchvision.__version__,d2l.__version__)"
```

预期输出示例：

```text
1.12.0 0.13.0 0.17.6
```

### 常见问题

1. 下载慢 / 超时：使用清华镜像（安装命令已包含 `-i`）。
2. 依赖冲突：建议先创建独立虚拟环境再安装。

```bash
conda create -n d2l python=3.9
conda activate d2l
```

3. GPU 安装失败：先确认 CUDA 11.3 已正确安装，再执行 GPU 版命令。

## 下载并运行 D2L 配套 Notebook

### 官方步骤（命令行）

```bash
mkdir d2l-zh && cd d2l-zh
curl https://zh-v2.d2l.ai/d2l-zh-2.0.0.zip -o d2l-zh.zip
unzip d2l-zh.zip && rm d2l-zh.zip
cd pytorch
jupyter notebook
```

步骤说明：

1. 创建并进入工作目录 `d2l-zh`。
2. 下载 D2L 中文版配套代码压缩包。
3. 解压并删除 zip 压缩包（删除为可选）。
4. 进入 `pytorch` 目录（与本笔记默认框架一致）。
5. 启动 Jupyter Notebook 并在浏览器中打开 `.ipynb` 运行。

### 跨平台注意事项

- Windows（PowerShell / CMD）：
  - 也可直接在浏览器下载 `https://zh-v2.d2l.ai/d2l-zh-2.0.0.zip`，手动解压后进入 `pytorch` 目录执行 `jupyter notebook`。
- macOS：
  - 默认有 `curl`，如缺少 `unzip` 可用 `brew install unzip`。
- Linux（Ubuntu / Debian）：
  - 如缺少工具可安装 `curl` 和 `unzip`：

```bash
sudo apt install curl unzip
```

### 运行排查

1. `jupyter: command not found`

```bash
pip install jupyter
```

2. 运行 notebook 缺少依赖（如 `d2l`）

```bash
pip install d2l torch torchvision
```

3. 下载慢或失败
   - 直接浏览器下载后手动解压，再运行 notebook。

## 本章产出

- [ ] 完成 Python 环境准备（建议虚拟环境）
- [ ] 安装并验证 `torch` / `torchvision` / `d2l`
- [ ] 记录环境信息（Python 版本、CUDA 版本、设备信息）
- [ ] 成功启动 `jupyter notebook` 并运行至少 1 个官方示例

## 附图

- `setup.png`（课程截图）

