# qiaomu-blog-publish Skill

这个目录放的是配套的 Claude Skill，用来把 Markdown、纯文本或网页内容直接发布到你自己的 Qiaomu Blog。

## 能做什么

- 发布本地 Markdown 文件到博客
- 抓取网页正文后发布到博客
- 自动上传本地图片和第三方图片
- 选择分类和发布状态（发布参数使用分类 `name`，不是分类 URL 的 `slug`）
- 正式发布并验收后，自动生成公众号横封和方形分享图，发回当前对话。默认草稿不触发。

## 安装

把这个目录复制或软链接到：

```bash
~/.claude/skills/qiaomu-blog-publish/
```

至少需要保留：

- `SKILL.md`

### 启用公众号封面

在同一智能体中安装 [qiaomu-cover-designer](https://github.com/joeseesun/qiaomu-cover-designer)，启用图像生成工具，安装 [ImageMagick 7](https://imagemagick.org/script/download.php)。

```bash
npx skills add joeseesun/qiaomu-cover-designer
magick -version
```

例如“把这篇 Markdown 正式发布到博客”。验证文章后，智能体会展示横图并给出三种尺寸的链接。说“只发布，不做封面”可跳过。未配置生图环境时仍可发文，之后可以只补封面。封面默认只在当前对话交付。

## 配置

推荐两种方式之一：

### 1. 环境变量

```bash
export QIAOMU_BLOG_API_TOKEN="qm_xxx"
```

### 2. 配置文件

```json
{
  "apiUrl": "https://your-domain.com",
  "token": "qm_xxx"
}
```

保存到：

```bash
~/.claude/skills/qiaomu-blog-publish/config.json
```

API Token 可以在你自己的博客后台 `设置 -> API Token` 里生成。

## 使用示例

```bash
/qiaomu-blog-publish ~/Documents/my-article.md
/qiaomu-blog-publish https://example.com/article
```

也可以直接说：

- “把这篇文章发布到博客”
- “发布成草稿”
- “发到 Qiaomu Blog”
