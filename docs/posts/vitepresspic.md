---
title: VitePress添加图片
author: 麻瓜【码瓜】
date: '2026-12-02'
---  
# 博客添加图片  
> 项目结构：

```
docs/
├─ public/           # 放这里
│  └─ images/        # 博文图片文件夹（自己新建）
│     └─ test.png
├─ posts/
│  └─ 我的文章.md
└─ .vitepress/
```
## 操作方法  
1. 在 `docs/public` 里面新建 `images` 文件夹
2. 图片丢进去，比如 `docs/public/images/2026-11-test.png`
3. Markdown 写法：
```
![图片描述](/images/2026-11-test.png)
```  
> 原理：public 里的文件打包后直接在网站根目录，你的域名是根路径，直接 `/xxx` 访问，**不用写 /blog/**
访问地址：`https://blog.hd0901.eu.org/images/2026-11-test.png`  
> 优点：所有图片统一管理、路径简单；缺点：没被引用的图片也会打包进 dist  
## 避坑重点  
1. 不要再写 `/blog/images/xxx.png`！你已经改成 `base: '/'`，写了会 404  
2. 文件名不要中文、空格，尽量英文 + 日期，避免 GitHub Pages 大小写问题  
3. 图片不要放 `.vitepress` 里面，识别不到   
4. 提交的时候，图片文件一起 git add，不然仓库里没有图片，线上空白  
## 额外  
> 网站的ico就是用本文的方法实现的  
> 如果想图片居中  
```
![图片描述](/images/test.png){style="margin:0 auto;display:block"}
```  
## 示例  
![图片示例](/images/notevitepress.png){style="margin:0 auto;display:block"}