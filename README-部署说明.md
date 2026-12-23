# 樊萱个人作品集独立部署说明

本文件夹中的 `index.html` 是网站入口，`assets` 文件夹包含图片、视频等全部资源。部署时请保持文件夹结构不变。

## 方式一：GitHub Pages

1. 注册并登录 GitHub，新建一个公开仓库，例如 `fanxuan-portfolio`。
2. 将本文件夹中的 `index.html` 和 `assets` 全部上传到仓库根目录。
3. 进入仓库的 `Settings` → `Pages`。
4. `Source` 选择 `Deploy from a branch`。
5. `Branch` 选择 `main` / `root`，点击 `Save`。
6. 等待 1–3 分钟，在 Pages 页面查看生成的网址。

## 方式二：Cloudflare Pages

1. 登录 Cloudflare Dashboard，进入 `Workers & Pages`。
2. 选择 `Create` → `Pages` → `Upload assets`。
3. 上传本文件夹，注意要上传文件夹内的内容，使 `index.html` 位于根目录。
4. 填写项目名称并部署，完成后会得到一个 `pages.dev` 网址。

## 本地预览

在本文件夹中打开终端，运行：

```bash
python3 -m http.server 8000
```

然后浏览器访问 `http://localhost:8000`。

## 注意

- 不要只上传 `index.html`，否则图片和视频会丢失。
- 不要把 `assets` 文件夹改名或移动。
- 微信内打开时，建议使用已备案的正式域名；如果只是 `github.io`、`pages.dev` 等免费域名，微信可能显示安全提示或限制部分功能。
