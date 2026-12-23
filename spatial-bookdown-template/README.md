# 空间计量经济学：实操优先 Bookdown 讲义模板

以 Luc Anselin 的空间计量思想为理论背景，采用 **GeoDa + R + 经济学案例** 的教学路径；理论为操作与解释服务。

## 快速启动（在项目根目录运行）

```r
source("install.R")
source("check.R")
# 打开 docs/index.html
```

如只想构建网页：`source("build.R")`。PDF 需要 XeLaTeX 和可用中文字体；HTML 先通过再调 PDF。

## 先上手的 7 个章节

1. `03-weights.Rmd`：画地图、Queen/Rook 邻接、空间滞后、导出 GeoDa Shapefile；
2. `04-moran.Rmd`：全局 Moran's I、999 次置换、散点图；
3. `05-lisa.Rmd`：LISA 象限图、局部 Moran 结果（**象限图不等于显著性过滤的聚类图**）；
4. `06-diagnostics.Rmd`：OLS 残差与 LM 空间诊断；
5. `07-sar.Rmd`：SAR、OLS 对比、直接/间接效应；
6. `08-sem.Rmd` / `09-sdm-slx.Rmd`：SEM / SLX / SDM；
7. `14-case-study.Rmd`：完整课堂案例，生成模型对照表。

其他章节目前保留教学提纲，**不是已完成课程内容**。

## GeoDa 实操流程

在 R 构建讲义时第三章自动写出 `data/geoda/columbus.shp`（及相关配套文件）。打开 GeoDa：File → Open → `columbus.shp`；Tools → Weights Manager → Create → Queen contiguity → 保存 GAL；Space → Univariate Moran's I → `CRIME` → 999 permutations；保存截图。菜单随版本变化。

## 交付/验收

- `source("check.R")` 不报错，`docs/index.html` 可打开；
- 49 个空间单元；Queen/Rook 邻接可画图，权重无非法值；
- GeoDa 与 R 采用同样数据、权重定义、标准化及置换次数；
- 至少提交地图、Moran 检验、OLS/SAR/SEM 对照、SAR impacts、解释文字；
- 讲清楚相关与因果的区别，不把 Moran 象限图冒充显著性 LISA 聚类图。

## 注意

此包在当前交付环境**未经过 R 实际运行验证**，请在本机执行 `source("check.R")` 并根据报错反馈修订。示例 Columbus 数据由 `spData` 包提供。课程文本与 GeoDa 操作流程是原创整理，不是 Luc Anselin 讲义的复制。
