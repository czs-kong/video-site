# 陈祖善 · 影像档案

个人影像作品站点，单页静态站，无任何外部依赖（不加载外部字体、CDN、统计脚本）。

## 目录

```
site/
├── index.html              # 页面（样式与脚本都内联）
├── poster.jpg              # 视频封面
├── shots/                  # 20 个分镜静帧（960×540）
└── video/
    ├── shenzhen-1080p.mp4  # 网页压缩版 1080p（约 67MB）
    └── shenzhen-720p.mp4   # 网页压缩版 720p（约 20MB）
```

> 网页版是用成片 `深圳_鹏程万里_圳等你来_240s.mp4` 二次压缩得到的（crf 28 / crf 30，音频 128k / 96k），
> 目的是把单文件压到 GitHub 的 100MB 上限以内。原片 213.9MB 放不进普通 Git 仓库。

## 本地预览

直接双击 `index.html` 即可（视频、图片都是相对路径）。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `video-site`），**不要**勾选 README 初始化。
2. 在本目录执行：

   ```bash
   cd site
   git init
   git add .
   git commit -m "陈祖善 · 影像档案"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/video-site.git
   git push -u origin main
   ```

3. 仓库 → Settings → Pages → Source 选 **Deploy from a branch**，Branch 选 `main` / `/ (root)`，Save。
4. 约 1–2 分钟后访问 `https://<你的用户名>.github.io/video-site/`。

## 修改内容

页面数据由根目录的 `site_build.py` 从 `shots.json` 与 `build/timeline.json` 生成，改完执行 `python site_build.py` 即可重写 `index.html`。
