# Ancestry Calculator Studio

版本：v1.6.29 · 2027-01-02

## 文件说明
- `index.html`：单文件祖源计算器（已内联 zip/gz 解析与计算引擎，可直接部署到 GitHub Pages）。
- `.nojekyll`：告诉 GitHub Pages 不做 Jekyll 处理。
- `README.md`：本说明。

## 部署方式（覆盖现有仓库根目录即可）
1. 解压本包，把 `admix-container/` 里的全部文件（含隐藏文件 `.nojekyll`）复制到 GitHub 仓库 `Admix-container` 根目录，覆盖旧的 `index.html`。
2. 仓库 Settings → Pages → Source 选择 `Deploy from a branch`，Branch 选 `main` / `(root)` 保存。
3. 等 1–2 分钟访问 https://mothdna.github.io/Admix-container/ ，按 Ctrl+F5 强制刷新避免旧缓存。
   页脚版本号应显示 `v1.6.29 · 2027-01-02`。

## v1.6.29 外挂说明
- 示例计算器包与 7Z/RAR 解码器均走 Gitee 主链路：
  - 解码器仓库：`mothdna/decoding-compressed-package`（`libarchive-glue.js` + `libarchive-decoder.wasm.gz`，仅遇到 7z/rar 时经 `api/v5` 并行下载并本地缓存，不进仓库、不影响 Pages 体积）。
  - 分卷下载（如 K22 两分卷）已改为并行拉取；Gitee 接口异常时自动并发多线路兜底。
- 本包不附带计算器 zip 数据文件，仓库里原有的计算器 `.zip` 文件保持不动即可，不要删除。
