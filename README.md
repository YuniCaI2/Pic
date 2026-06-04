# 🖼️ Pic — GitHub 图床

基于 **GitHub + jsDelivr CDN** 的个人图床，免费、高速、稳定。

## 📦 图片访问规则

图片上传后，通过 jsDelivr CDN 加速访问：

```
https://cdn.jsdelivr.net/gh/YuniCaI2/Pic/<文件路径>
```

### 示例

| 方式 | 链接 |
|------|------|
| jsDelivr（推荐） | `https://cdn.jsdelivr.net/gh/YuniCaI2/Pic/120940509_p0.jpg` |
| GitHub Raw | `https://raw.githubusercontent.com/YuniCaI2/Pic/main/120940509_p0.jpg` |

## 🚀 上传图片

### 方式一：命令行

```bash
# 将图片放入仓库目录，然后：
git add .
git commit -m "Add image"
git push
```

### 方式二：PicGo（推荐）

搭配 [PicGo](https://github.com/Molunerfinn/PicGo) 实现截图一键上传，自动复制 CDN 链接。

1. 下载安装 [PicGo](https://github.com/Molunerfinn/PicGo/releases)
2. GitHub 创建 [Personal Access Token](https://github.com/settings/tokens)（勾选 `repo` 权限）
3. PicGo 中配置：

| 配置项 | 值 |
|--------|-----|
| 图床类型 | GitHub |
| 仓库名 | `YuniCaI2/Pic` |
| 分支名 | `main` |
| Token | 你的 GitHub Token |
| 存储路径 | `img/` |
| 自定义域名 | `https://cdn.jsdelivr.net/gh/YuniCaI2/Pic` |

## 📝 注意事项

- 单文件大小建议 **< 20MB**（GitHub 限制）
- jsDelivr 有缓存，新文件首次访问后自动缓存在 CDN 节点
- 勿上传敏感/私密图片，仓库内容为公开可见

---

📌 图床地址：`https://cdn.jsdelivr.net/gh/YuniCaI2/Pic/`
