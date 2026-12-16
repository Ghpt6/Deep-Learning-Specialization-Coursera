# 深度学习专项课程（Coursera）

感谢吴恩达（Andrew Ng）和 Coursera 团队推出这套深入浅出的深度学习专项课程。
本仓库收录了课程的编程作业、测验和拓展实验。编程作业保留了需要你自己完成的练习。

## 一键安装本地环境

无需提前安装 Python 或 Conda。克隆仓库后，在仓库根目录运行对应系统的安装脚本即可。

课程文件的目录层级较深。在 Windows 上克隆仓库时，请按下面的方式启用 Git 的长路径支持。

```powershell
git clone -c core.longpaths=true https://github.com/Ghpt6/Deep-Learning-Specialization-Coursera.git
```

**Windows（PowerShell）**

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

**macOS / Linux**

```bash
bash setup.sh
```

**安装过程**

1. 脚本会优先使用本机已有的 uv，最低版本为 **0.11.24**。如果版本过低，请先手动升级。如果尚未安装，脚本会通过 Astral 官方安装程序安装 **uv 0.11.24**。
2. 脚本会准备由 uv 管理的 **Python 3.10.20**，检查并补齐课程资料，再根据各门课的 `uv.lock` 文件创建五个独立的 Python 环境。
3. 脚本会为每门课注册一个 Jupyter 内核，检查能否导入所需的库、完成基本计算并正常启动内核。

如果下载中断，重新运行同一条命令即可。课程资料支持断点续传，uv 也会复用已缓存的软件包。

**系统与下载要求**

- 支持 Windows x64、Linux x86_64（glibc）以及搭载 Intel 处理器或 Apple Silicon 芯片的 macOS 设备。
- 这些环境使用 CPU，安装脚本不配置 CUDA 或 GPU 驱动。
- 安装时需要访问 `astral.sh`、GitHub 和 PyPI。安装第 5 门课的环境还需要访问 `download.pytorch.org`。
- 请为课程资料、压缩包缓存和五个独立环境预留足够的磁盘空间。首次下载 TensorFlow 和 PyTorch 可能需要较长时间。

**各门课的环境与依赖**

| 课程 | 独立环境 | 主要依赖库 |
| --- | --- | --- |
| 1 — 神经网络与深度学习 | `environments/course1/.venv` | NumPy、SciPy、scikit-learn、h5py、Matplotlib、Pillow |
| 2 — 改善深层神经网络 | `environments/course2/.venv` | 第 1 门课所用的库，以及 TensorFlow/Keras、dlai-tools |
| 3 — 机器学习项目的组织与策略 | `environments/course3/.venv` | 数值计算工具和 Jupyter。这门课没有编程作业，可用此环境自行实验 |
| 4 — 卷积神经网络 | `environments/course4/.venv` | TensorFlow/Keras、imageio、pandas、图像处理工具 |
| 5 — 序列模型 | `environments/course5/.venv` | TensorFlow/Keras、music21、mido、pydub、emoji、Faker/Babel、Transformers、Datasets、CPU 版 PyTorch、Accelerate、seqeval |

五个环境都包含 `ipykernel` 和 `ipywidgets`。各门课共用 uv 的下载缓存，解释器、安装的依赖和锁定文件则相互独立。将环境统一放在 `environments/` 下，有助于避免 Windows 上因课程目录名过长而引发的路径问题。

### 在 VS Code 中选择内核（Kernel）

1. 在 VS Code 中打开 **`Deep-Learning.code-workspace`**，或在仓库根目录运行 `code Deep-Learning.code-workspace`。工作区包含五个课程文件夹及各自的解释器设置。你也可以直接打开仓库文件夹。
2. 如果出现提示，请安装推荐的 **Python**、**Python Environments** 和 **Jupyter** 扩展。
3. 打开要做的练习（`.ipynb`），依次点击 **Select Kernel → Select Another Kernel… → Python Environments…**，选择对应课程的 `dls-course-N` 环境。部分版本的 Jupyter 扩展也会在 **Jupyter Kernels** 下列出名为 **DLS Course N - …** 的内核。名称末尾的短后缀用于区分同一仓库的不同副本，避免注册内核时相互覆盖。
4. 运行一个单元格，确认内核能正常启动。工作区已将 Notebook 的工作目录设为该文件所在的目录，方便导入实验模块和按相对路径读取数据。

**找不到对应的内核时**

- 如果菜单中只列出内核来源，请点击 **Python Environments…** 展开环境列表。
- 如果安装时 VS Code 已经打开，请执行 **Developer: Reload Window**，然后重新选择内核。
- 如果列表仍未更新，请执行 **Python Environments: Refresh All Environment Managers**，或通过 **Python: Select Interpreter → Enter interpreter path** 手动指定下方的解释器路径。将 `N` 换成课程编号（1 到 5）。

  - Windows 使用 `environments/courseN/.venv/Scripts/python.exe`
  - macOS 和 Linux 使用 `environments/courseN/.venv/bin/python`

VS Code 会记住每份 Notebook 的内核选择。切换 Python 解释器后，已打开的 Notebook 可能仍在使用原来的内核，请在 **Select Kernel** 中确认。详情请参阅[内核选择指南](https://code.visualstudio.com/docs/datascience/jupyter-kernel-management)和 [uv 与 Jupyter 集成指南](https://docs.astral.sh/uv/guides/integration/jupyter/)。

### 按课程安装或检查环境

```powershell
.\setup.ps1 -Course 2       # 仅安装、注册并检查第 2 门课程
.\setup.ps1 -Course 1,5     # 安装两门课程的环境
.\setup.ps1 -CheckOnly     # 检查现有的全部五个环境及内核
```

```bash
bash setup.sh --course 2
bash setup.sh --course 1 5
bash setup.sh --check-only
```

也可以在 VS Code 中选择 **Terminal → Run Task**，然后运行 **DLS: Install all course environments** 或 **DLS: Check all course environments**。

注册内核时使用的是解释器的绝对路径。如果移动了仓库，请在新位置重新创建虚拟环境，并运行安装脚本重新注册内核。

### 依赖维护与兼容性

每门课的 `environments/courseN/` 目录中都有独立的 `pyproject.toml`、`.python-version` 和 `uv.lock`。安装脚本使用 **`uv sync --locked`**。如果锁定文件与依赖配置不一致，安装就会停止，以免意外更改依赖版本。

如需调整依赖，请先编辑对应课程的依赖清单，再更新锁定文件并重新配置环境。以第 2 门课为例，运行以下命令。

```bash
uv lock --project environments/course2
uv run --no-project --python 3.10.20 scripts/setup_envs.py --course 2
```

请将依赖清单和更新后的锁定文件一并提交。不要提交 `.venv` 目录或本机专用的 Jupyter 内核配置文件（kernelspec）。

为了兼容课程代码中的旧版 API，仓库指定了 **NumPy 1.23.5**、**TensorFlow 2.10.1**（Apple Silicon 上为 2.10.0）、**Keras 2.10.0** 和 **emoji 0.6.0** 等版本。课程用到的 `np.int`、`np.bool`、`Adam(lr=..., decay=...)`、SavedModel 加载接口和 `emoji.emojize(use_aliases=True)` 在新版本中已有变动，部分接口已被移除。

实验目录中的旧版 `requirements.txt` 是为 Python 3.7 准备的，仅作历史记录保留。请使用对应课程的环境，避免在其中再次安装这份旧依赖清单。

**本地环境与课程平台的区别**

安装脚本只检查环境能否正常运行。练习仍需自行完成，脚本不会评判答案，本地环境也不包含 Coursera 的自动评分服务。下文介绍如何获取大型数据集、预训练权重和分词器（tokenizer）。

仓库还针对课程代码做了两处兼容性调整。

- 风格迁移实验使用 Pillow 保存图像，替代已移除的 `scipy.misc.imsave`。
- 命名实体识别（NER）实验用 `%pip` 安装指定版本的 seqeval，确保软件包安装到当前内核对应的环境中。

音频环境检查涵盖课程用到的 WAV 和 MIDI 处理。若要转换 MP3 文件，还需在系统中另行安装 FFmpeg。

### 自动获取课程资料

全部 **2,758 个补充文件**（包括原先由 Git 跟踪的 39 个文件）都已打包到 [supplements-v1 发布页](https://github.com/Ghpt6/Deep-Learning-Specialization-Coursera/releases/tag/supplements-v1)。这些文件不再由 Git 跟踪，也不使用 Git LFS。克隆仓库后，运行安装脚本即可将资料还原到相应的实验目录。

`tar.gz` 压缩包约为 **3.23 GiB**，按顺序分成 **13 卷**，每卷不超过 **256 MiB**，低于 GitHub Release 单个附件 2 GiB 的上限。解压后的资料约占 **3.84 GiB**。首次安装还需为压缩包缓存和课程环境预留磁盘空间。

`setup.ps1` 和 `setup.sh` 按以下流程检查和恢复资料。

1. 根据 `supplements/manifest.json` 核对所选课程各文件的大小和 SHA-256 校验值。校验通过的文件保持原样。如果全部通过，就不会下载资料包。
2. 若有文件缺失或损坏，脚本会优先使用 `downloads/supplements/releases/` 中的缓存。缺少的分卷从清单指定的 GitHub Release 下载。
3. 各分卷和完整压缩包都通过校验后，脚本会按原目录结构还原所需文件。已有文件若未通过校验，会先备份到缓存目录下的 `backups/` 中。
4. 资料齐全后，脚本继续配置课程环境。再次运行时会跳过已通过校验的文件。使用 `-CheckOnly` 或 `--check-only` 时，脚本只做检查，不会下载或修复课程资料。

所有课程共用一个资料包。即使只安装一门课，首次补齐资料时也需要下载整个压缩包，但只会还原所选课程的资料。下载公开发布的资料包无需登录 GitHub。首次安装课程环境时仍需访问相应的软件包源。

如果只想恢复或检查资料，可以单独运行以下命令。第一条恢复全部课程的资料，第二条只检查第 4 门课的资料。

```bash
uv run --no-project --python 3.10.20 scripts/supplement_assets.py
uv run --no-project --python 3.10.20 scripts/supplement_assets.py --course 4 --check-only
```

**更新资料包（供维护者参考）**

用 `uv run --no-project python scripts/build_supplement_release.py --tag supplements-v2` 从校验通过的本地资料生成新版本。输出目录为 `downloads/supplements/release/`，Git 会忽略该目录。发布附件后，再提交更新后的清单。清单中记录了固定的发布版本、文件路径、大小和校验值，不会自动切换到 `latest` 版本。

`.gitignore` 已排除全部补充资料和压缩包缓存。本地还原这些资料后，无须将它们重新提交到 Git。

## 如何完成练习

练习以交互式 Python Notebook（`.ipynb`）的形式提供。用 VS Code 打开文件，选择对应课程的内核，即可逐个单元格完成练习。也可以使用 [Google Colaboratory](https://colab.research.google.com/)、[Deepnote](https://deepnote.com/) 或 [Jupyter Notebook](https://jupyter.org/)。

欢迎将本仓库 Fork 到自己的账号下学习。如果发现资料缺失，请在 GitHub 上提交 Issue。祝学习愉快！

## 关于实验目录中的下载链接

各实验目录的 README 保留了原作者提供的 Google Drive 链接，方便手动下载。安装脚本会自动从指定版本的 GitHub Release 获取这些资料，因此正常安装时无须逐个打开链接。
