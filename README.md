# Quantum Mechanics Lecture Slides

**Da-Jian Zhang · Shandong University**

Undergraduate quantum mechanics in 58 lectures across 10 chapters. Each lecture has an editable widescreen (16:9) PowerPoint deck. The slides are in Chinese, and the course website offers Chinese and English navigation.

[Open the course viewer](https://zhangdajian-sdu.github.io/quantum-mechanics-slides/) · [Browse the PowerPoint files](slides/) · [Download the 2026 release](https://github.com/zhangdajian-sdu/quantum-mechanics-slides/releases/tag/v2026)

[中文说明](#中文说明) · [English guide](README.en.md)

## Choose a format

- **Study online.** Select a lecture on the course site. Use the arrow keys on a computer or swipe on a phone to move between slides.
- **Teach or adapt a lecture.** Download its `.pptx` from the site or open a chapter below. For example, [chapter 9, lecture 1](slides/ch9/ch9-s1.pptx) introduces identical particles.
- **Download the full course.** The 2026 release includes separate PDF and PowerPoint archives. It is a dated snapshot. For revisions made after the release, use the files on the default branch.

## Chapter index

| Chapter | Topic | 中文目录 | Lectures |
| --- | --- | --- | ---: |
| [1](slides/ch1/) | Historical background of quantum mechanics | 量子力学产生的历史背景 | 5 |
| [2](slides/ch2/) | Wave function and the Schrödinger equation | 波函数与薛定谔方程 | 5 |
| [3](slides/ch3/) | One-dimensional stationary problems | 一维定态问题 | 5 |
| [4](slides/ch4/) | Observables and operators | 力学量与算符 | 9 |
| [5](slides/ch5/) | Representations | 表象 | 4 |
| [6](slides/ch6/) | Three-dimensional stationary problems | 三维定态问题 | 6 |
| [7](slides/ch7/) | Approximation methods | 近似方法 | 8 |
| [8](slides/ch8/) | Spin | 自旋 | 6 |
| [9](slides/ch9/) | Systems of identical particles | 全同粒子体系 | 4 |
| [10](slides/ch10/) | Scattering | 散射 | 6 |

## Files and figure scripts

Each chapter folder contains pairs of files. For example, [ch9-s1.pptx](slides/ch9/ch9-s1.pptx) is the lecture deck and [ch9-s1.make_figures.py](slides/ch9/ch9-s1.make_figures.py) contains plotting code for that lecture. The [course homepage](docs/index.html) and [viewer](docs/viewer/) are maintained under `docs/`.

**You can view and edit the decks without Python.** To work with the plotting scripts, use Python with NumPy and Matplotlib. Some scripts also use SciPy. All 58 scripts import the original plotting helper `daimon_runtime`, which is absent from this repository. Running them in a fresh environment requires that helper or a local adaptation of the plotting setup. Check the output paths before running a script.

## Credit and reuse

The materials are available under [CC BY-SA 4.0](LICENSE). Credit **Da-Jian Zhang (Shandong University)**, indicate any changes, and distribute adaptations under the same license. For corrections, please include the chapter, lecture, and slide number in an issue or pull request.

## 中文说明

主讲：**张大剑**（山东大学 / Shandong University）

全套本科量子力学课程课件，共 **10 章 58 节**，每节一个独立 16:9 PPT，按「现象引入 → 教材推导 → 案例回扣 → 小结与练习」的统一结构组织。

**在线浏览与下载（课程主页）**：https://zhangdajian-sdu.github.io/quantum-mechanics-slides/

- 主页上每节课件支持**在线翻页查看**（无需下载，支持键盘翻页与手机滑动）
- 也可直接下载对应 `.pptx` 文件
- 本仓库内容采用 **CC BY-SA 4.0** 许可：可自由共享与改编，但须署名「张大剑（山东大学）」、说明是否作了修改，且改编作品须以相同许可协议发布。协议全文见 [LICENSE](LICENSE)。
- 发现错漏欢迎提 Issue 或 Pull Request。
