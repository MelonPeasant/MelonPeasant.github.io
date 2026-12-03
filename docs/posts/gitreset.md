---
title: Git回滚
author: 麻瓜【码瓜】
date: '2026-12-03'
---
# Git回滚  
要将 Git 仓库回退到某个特定的 commit，可以通过 git reset 或 git revert 命令实现，具体选择取决于你的需求（是否已将代码推送到远程仓库）。  
## 找到目标 commit 的哈希值  
首先需要确定要回退到的 commit 版本，通过以下命令查看提交历史：  
```
git log --oneline
```
该命令会显示简洁的提交记录，格式类似：
```
a1b2c3d (HEAD -> main) 最近的提交信息
e4f5g6h 上一个提交信息
...
x7y8z9w 目标提交信息  # 这是你要回退到的版本
```
记录下目标 commit 的哈希值（例如 x7y8z9w）。  
## 根据场景选择回退方式
### 场景 1：仅本地仓库回退（未推送到远程）
如果需要彻底回退到目标版本（丢弃后续所有提交），使用 git reset：
```
# 彻底回退到目标 commit（工作区、暂存区、HEAD 均同步到目标版本）
git reset --hard x7y8z9w

# 可选：如果只想回退 HEAD 和暂存区，保留工作区修改（谨慎使用）
# git reset --mixed x7y8z9w  # 默认模式，可省略 --mixed
```
- --hard：会直接覆盖工作区和暂存区的内容，未提交的修改会丢失，使用前确保已备份重要内容。  
- 回退后，git log 会看不到目标 commit 之后的提交（但可通过 git reflog 找回）。  

### 场景 2：已推送到远程仓库（需同步远程）
如果目标 commit 之后的版本已推送到远程仓库，直接 git reset 后需要强制推送（可能影响协作），更安全的方式是使用 git revert 创建一个“撤销提交”：  
```
# 创建一个新的 commit，用于撤销从目标 commit 的下一个版本到当前的所有更改
git revert --no-commit x7y8z9w..HEAD
# 提交撤销操作
git commit -m "回退到 commit x7y8z9w"
# 推送到远程（正常推送，无需强制）
git push
```
- git revert 不会删除历史提交，而是新增一个反向提交，适合多人协作场景（避免强制推送覆盖远程历史）。
## 注意事项
- 谨慎使用 git reset --hard，它会永久删除目标 commit 之后的本地修改（可通过 git reflog 找回近期操作记录）。
- 若已推送到远程，强制推送（git push -f）可能覆盖他人提交，需确保团队成员知情。
- 不确定时，优先使用 git revert 保留完整历史，更安全。  

## Git Reset命令详解
> git reset 命令用于回退版本，可以指定退回某一次提交的版本。
git reset 命令语法格式如下：  
```
git reset [--soft | --mixed | --hard] [HEAD]
```
### --mixed  
默认，可以不用带该参数，用于重置暂存区的文件与上一次的提交(commit)保持一致，工作区文件内容保持不变。 
```
git reset [HEAD] 
```
实例：  
```
$ git reset HEAD^            # 回退所有内容到上一个版本  
$ git reset HEAD^ hello.php  # 回退 hello.php 文件的版本到上一个版本  
$ git reset 052e           # 回退到指定版本
```
### --soft  
参数用于回退到某个版本：
```
git reset --soft HEAD
```
实例：
```
$ git reset --soft HEAD~3   # 回退上上上一个版本 
```
### --hard  
参数撤销工作区中所有未提交的修改内容，将暂存区与工作区都回到上一次版本，并删除之前的所有信息提交：  
```
git reset --hard HEAD
```
实例：  
```
$ git reset --hard HEAD~3  # 回退上上上一个版本  
$ git reset –hard bae128  # 回退到某个版本回退点之前的所有信息。 
$ git reset --hard origin/main    # 将本地的状态回退到和远程的一样 
```
注意：谨慎使用 –-hard 参数，它会删除回退点之前的所有信息。  
   
**HEAD 说明**：
- HEAD 表示当前版本
- HEAD^ 上一个版本
- HEAD^^ 上上一个版本
- HEAD^^^ 上上上一个版本
以此类推...  
  
可以使用 ～数字表示  
- HEAD~0 表示当前版本
- HEAD~1 上一个版本
- HEAD^2 上上一个版本
- HEAD^3 上上上一个版本
以此类推...  
### 总结：  
- --soft：  只把 HEAD 移到目标提交，暂存区和工作区原封不动  
- --mixed： [默认]移 HEAD，同时用目标提交的内容重置暂存区，工作区不动，  
- --hard：  三者一起重置，工作区里未提交的改动直接消失。  
