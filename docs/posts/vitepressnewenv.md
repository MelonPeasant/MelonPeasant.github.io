---
title: VitePress维护
author: 麻瓜【码瓜】
date: '2024-07-22'
---  
# VitePress维护   
换电脑更新博客，核心流程：**克隆仓库 → 装依赖 → 写文章 / 改配置 → 本地预览 → 提交推送 → Actions 自动部署**，下面一步步来，还有注意事项。  
## 新环境安装软件  
- Git
- Node.js（和原来版本保持一致，推荐 20.x）  
检查：打开终端  
```
node -v
git --version
```  
## 配置 Git（只第一次配置）  
```
git config --global user.name "你的GitHub用户名"
git config --global user.email "你GitHub绑定的邮箱"
```
## 配置 GitHub 鉴权（重点，不然 push 失败）  
现在 GitHub 不再支持账号密码 push，两种方式任选其一：  
- 方式 A：SSH（推荐，一劳永逸）  
生成本地 ssh 密钥，把公钥添加到 GitHub → Settings → SSH and GPG keys   
- 方式 B：HTTPS + Personal access token  
克隆用 https 地址，push 的时候密码位置填 token  
## 拉取仓库到新电脑
```
# 选你对应的链接，二选一
# HTTPS
git clone https://github.com/MelonPeasant/blog.git
# SSH（配置好ssh之后用这个）
git clone git@github.com:MelonPeasant/blog.git

cd blog
```
## 安装依赖
不要手动复制旧电脑的 `node_modules`，直接重新安装  
```npm install```  
安装完成后，测试本地能否正常运行：  
```npm run dev```  
访问 `http://localhost:5173`，能打开博客，说明环境没问题。  
## 更新博客（写文章 / 修改页面）  
- 新增文章：在 `docs/posts/` 新建 `xxx.md`
- 修改配置：`docs/.vitepress/config.js`
- 修改首页：`docs/index.md`

写完继续本地预览，确认排版、链接都正常。  
## 提交并推送到 GitHub  
```
# 查看改动了哪些文件
git status

# 添加所有改动
git add .

# 填写提交信息，说明这次更新内容
git commit -m "新增文章：xxxx"

# 推送到远程main分支
git push origin main
```
推送成功后，自动触发 GitHub Actions，等待构建部署完成，网站就更新了。  
## 每次更新博客  
以后再写文章，只需要：  
```
# 先拉取远程最新代码（多人协作很重要；单人写博客建议也养成习惯，防止本地和远程不一致）
git pull origin main

# 写文章、修改文件
npm run dev # 预览

git add .
git commit -m "更新内容"
git push origin main
```
## 高频踩坑提醒
1. **不要上传 node_modules**
仓库里已经有 `.gitignore`，里面写了 `node_modules/`，正常情况下不会提交。
2. 提示权限拒绝：
   - HTTPS 方式：token 过期了，重新生成 PAT
   - SSH 方式：检查公钥有没有加到 GitHub，或者本地 ssh-agent 没加载密钥
3. 拉下来本地运行报错：
   - node 版本差异导致依赖异常：删除 `package-lock.json` + `node_modules`，再 `npm install`
4. 多设备轮流写博客：**每次写之前先 git pull**，避免冲突！
5. 仓库里的 `.github/workflows/deploy.yml` 会跟着仓库一起拉下来，不用重新配置 Actions