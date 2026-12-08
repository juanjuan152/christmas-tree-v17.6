# Christmas Tree v17.6

单文件圣诞树页面：纯 HTML + Canvas 2D，无任何外部依赖、无需构建，双击 `index.html` 就能看。

## 部署到 GitHub Pages（两种方式任选）

### 方式一：网页上传（不用装 Git，1 分钟）

1. 打开 https://github.com/new ，Repository name 填 `christmas-tree-v17.6`，选 Public，点击 **Create repository**。
2. 进入仓库页面 → **Add file** → **Upload files**，把本目录的 `index.html` 拖进去 → **Commit changes**。
3. 仓库 **Settings** → 左侧 **Pages** → Source 选 **Deploy from a branch** → Branch 选 `main`、目录 `/ (root)` → **Save**。
4. 等 1～2 分钟刷新页面，访问地址为：
   `https://<你的用户名>.github.io/christmas-tree-v17.6/`

### 方式二：命令行

```bash
cd christmas-tree
git init
git add index.html README.md
git commit -m "add christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推完同样去 **Settings → Pages** 选 `main` / `/ (root)` 并保存。

## 页面能力

- 拖动旋转、滚轮缩放，自动缓慢自转
- 点击画面放烟花式点光（带涟漪光环）
- 右下角 ♪ 开关：WebAudio 合成的 Jingle Bells 铃声
- 飘雪、星芒树顶星、玻璃装饰球、金色灯带
- 自适应手机竖屏 / 桌面横屏，DPR 适配高清屏
