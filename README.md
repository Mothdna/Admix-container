# Ancestry Calculator Studio

版本：v1.6.31 · 2027-01-02（v1.6.30 无损精简版）

## 文件说明
- `index.html`：单文件祖源计算器（已内联 zip/gz 解析与计算引擎，可直接部署到 GitHub Pages）。
  - 体积优化：原始大小 515,909 B → 484,855 B（减少约 30.3 KB，6.02%）；gzip 传输约 154.2 KB（减少约 9.9 KB）。功能、计算数值、界面样式与过渡动效与 v1.6.30 一致。
- `.nojekyll`：告诉 GitHub Pages 不做 Jekyll 处理。
- `README.md`：本说明。

## 部署方式（覆盖现有仓库根目录即可）
1. 解压本包，把 `admix-container/` 里的全部文件（含隐藏文件 `.nojekyll`）复制到 GitHub 仓库 `Admix-container` 根目录，覆盖旧的 `index.html`。
2. 仓库 Settings → Pages → Source 选择 `Deploy from a branch`，Branch 选 `main` / `(root)` 保存。
3. GitHub Pages 有 10 分钟 HTML 缓存（max-age=600）：等 1–2 分钟后访问 https://mothdna.github.io/Admix-container/?v=1.6.31 或按 Ctrl+F5 强制刷新。
   页脚版本号应显示 `v1.6.31 · 2027-01-02`。

## 下载与解码链路说明（与 v1.6.30 相同，只走 Gitee 仓库链路）
- **解码器（7z / RAR）**：固定从 Gitee 仓库 `mothdna/decoding-compressed-package` 的 `api/v5` 拉取 `libarchive-glue.js` 与 `libarchive-decoder.wasm.gz`；仅遇到 7z/rar 才下载，成功一次后缓存到本机 localStorage，二次使用 0 网络请求。单请求 20s 硬超时 + 间隔 1.5s 原接口重试一次，不走第三方代理。
- **Gitee 示例计算器包**：固定走 `various-calculators` / `other-calculators` / `lh16-r2` 三个 Gitee 仓库的 `api/v5`；K22 两分卷并行下载合并并做并发去重；失败按间隔顺序重试（最多 3 次），不请求 proxy.cors.dev 或 GitHub 镜像；触发匿名限流（60 次/分/出口 IP）时卡片显示「重试」和中文说明，已下载的包本机自动缓存。
- **Azure 官方包**（K47_Official 等）保持原下载链路未变。
- 本包不附带计算器 zip 数据文件，仓库里原有的计算器 `.zip` 文件保持不动即可，不要删除。
