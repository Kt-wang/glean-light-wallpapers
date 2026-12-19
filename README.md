# 拾光壁纸库 · Glean Light

拾光客户端「在线壁纸」页面使用这个公开目录。封面和索引通过 GitHub Raw 读取，原图与视频以 [Release 附件](https://github.com/Kt-wang/glean-light-wallpapers/releases) 发布。浏览时只需加载目录和封面，点击下载后才会保存原文件。

- [查看索引](./index.json)
- [下载资源包](https://github.com/Kt-wang/glean-light-wallpapers/releases)
- [获取拾光客户端](https://github.com/Kt-wang/glean-light-releases/releases/latest)

## 发布壁纸

1. 为新壁纸分配唯一且稳定的英文小写 ID，使用字母、数字和短横线，长度不超过 64 个字符。内容换版时使用新 ID，便于旧客户端区分缓存。
2. 准备横版 JPEG 封面，放入 `covers/<id>.jpg`。原文件放在本地的 `assets/`，该目录不提交到 Git。
3. 新建资源包 Release，例如 `pack-002`，上传小于 2 GiB 的原图或视频。发布后复制对应附件的固定下载链接，保留旧资源包。
4. 在 `index.json` 的 `items` 数组中添加条目，填写 `id`、`title`、`kind`、`tags`、`thumb` 和 `variants`。每个版本都填写实际宽高、文件字节数和下载链接。图片使用 `image`，视频使用 `video`，时长以秒计。
5. 只有一个文件时建议填写 `sha256`，使用 64 位十六进制字符串。多个分辨率共用一个条目时先省略该字段，客户端目前只接受条目级校验值。
6. 确认附件无需登录即可下载，然后将封面和索引一起提交到 `main`。在拾光的在线页面点击「刷新」即可查看新内容。

## 接入地址

旧版拾光可将下面的目录地址添加为静态源，令牌留空。客户端会自动追加 `index.json`。

```text
https://raw.githubusercontent.com/Kt-wang/glean-light-wallpapers/main
```
