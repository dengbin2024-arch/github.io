# 邓斌 · GitHub Pages 学术主页

这是一个可直接发布的静态网站。用浏览器打开 `index.html` 可预览英文首页，`zh.html` 是中文版。主页链接到同目录的公开版简历 `cv_bd_public.pdf`。

## 发布到 GitHub Pages

1. 登录 GitHub，点击 [New repository](https://github.com/new)。仓库名填 `你的用户名.github.io`（用自己的 GitHub 用户名，字母小写），可见性选 **Public**。开启 **Add README**，创建仓库。
2. 解压网站包。进入仓库的 **Code → Add file → Upload files**，把解压后**包含 `index.html` 的目录中的文件**上传到仓库根目录，再点 **Commit changes**。请上传实际文件，不要上传 ZIP 本身或将文件放进额外的外层文件夹。确保 `index.html`、`zh.html`、`cv_bd_public.pdf` 和 `favicon.svg` 位于同一层，保留包内的相对路径。
3. 如果系统隐藏了 `.nojekyll`，可以在仓库用 **Code → Add file → Create new file** 在根目录创建同名文件，并提交。它用来跳过 Jekyll 构建。若仓库初始化生成了默认 `README.md`，可以保留它，也可以换成这份发布说明。
4. 进入 **Settings → Pages**。在 **Build and deployment** 下，选择 **Deploy from a branch**，分支和目录选 **main / (root)**，点击 **Save**。
5. 发布完成后，在 **Settings → Pages** 点 **Visit site**。地址是 `https://你的用户名.github.io/`，首次部署可能需要数分钟。以后更新页面或简历，提交相应文件即可。

[GitHub Pages 官方快速入门](https://docs.github.com/zh/pages/quickstart)

GitHub Pages 可以与现有[大陆主页](https://bindeng-math.com/)并存。保留默认 `.github.io` 地址，无需修改 `bindeng-math.com` 的 DNS。

## 给 GitHub 个人资料页添加简介（可选）

`github.com/你的用户名` 是 GitHub 个人资料页，与上面的独立学术主页是两个地址。若想在资料页显示简介，另建一个名称**恰好与 GitHub 用户名相同**的 **Public** 仓库，把 `PROFILE-README.md` 的内容放进该仓库根目录的 `README.md`，将其中的 `YOUR-USERNAME` 替换为真实用户名，再提交。

[GitHub 个人资料 README 官方说明](https://docs.github.com/zh/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
