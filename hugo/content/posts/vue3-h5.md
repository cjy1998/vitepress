+++
title = "移动端适配"
date = "2026-03-29"
original = false
copyright = false
hiddenInHomeList = false
tags = ["Vue"]
+++

# 移动端适配
## 移动端适配方案
 - 利用rem按根节点（body）的字体大小来缩放
 - 利用vh/vw按屏幕高度和宽度来缩放
## 使用post-css实现移动端适配
1. 安装
   ```bash
    npm i postcss autoprefixer postcss-pxtorem -D
   ````
2. 在根目录新建config文件
    
3. 