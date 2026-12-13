---
title: "zoomeye的使用与子域名搜索"
date: "2026-11-13"
layout: "single"
description: "pikachu 靶场 SQL 数字型与字符型注入学习"
tags:
    - 被动扫描
    - Web安全
categories:
    - 课堂作业
---
### 利用zoomeye进行搜索并进行子域名搜索  
1、进行对使用wordpress模板的网站进行搜索  
![](/images/wordpress)  
2、进行对开启了ssh服务的中国设备进行查找  
![](/images/openssh.png)  


### 进行子域名的搜索  
子域名的搜索方式  
一、被动扫描  
可以从可获取的来源来分析，常用的可以有一下几种方式  
1、证书透明度日志  
2、搜索引擎，可以通过google或者zoomeye进行搜索  
3、第三方dns数据库  
实操例子  
使用的是证书扫描：  
![](/images/ctr.png)  
二、主动扫描  
直接对目标进行枚举爆破等方式进行获得子域名，但需要注意法律边界  
例子  
使用工具gobuster  
```bash
gobuster dns --domain vulnweb.com --wordlist /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --output result.txt
```
得到结果  
![](/images/result.png)  