---
title: RSS
subtitle: 
date: 2026-12-07T13:32:06+08:00
lastmod: 2026-12-07T13:32:06+08:00
slug: 904d754
draft: false
author: 
  name: blusewill
  link: https://blusewill.top/
  email: owner@blusewill.top
  avatar: /zh-tw/img/pfp.webp
description:
keywords:
comment: true
weight: 0
tags:
  - RSS
  - 自架
  - 伺服器
categories:
  - 小品來聊天
hiddenFromHomePage: false
hiddenFromSearch: false
hiddenFromRss: false
hiddenFromRelated: false
summary:
toc: true
repost:
  enable: false
  url:

# See details front matter: https://fixit.lruihao.cn/documentation/content-management/introduction/#front-matter
---

自從租了伺服器過後，就會想要在上面架設很多東西

其中一個就是 FreshRSS 的伺服器，因為我個人很懶惰不想要在訂閱一次全部的頻道

![FreshRSS](/zh-tw/img/rss/librewolf_WVxgaHav5M.webp)

所以通常都是用這個來訂閱新聞網站或是其他的資訊！

## 遇到的困難

其實第一個你會在這路上遇到的第一個麻煩，就是網站本身沒有提供 RSS 的連接給你！

所以你會需要透過他的後端 API 去抓取，然後轉換成 RSS 的 XML 檔案

或者是透過 FreshRSS 裡面的 HTML + XPath 功能來抓取！

但通常遇到的都是網站沒有提供居多，且 HTML + XPath 也不能抓的請況下

就要透過研究後端的 API 了！

我目前有兩個是透過後端 API 來抓取的

其中一個是 Telegram 的頻道，另外一個是百靈果的正常新聞

那 Telegram 頻道的話，我是使用這個 NPM 包

https://github.com/nuzulul/telegram-rss

他不需要登入就可以把 Telegram 的頻道整理成 RSS 格式了，相當好用！

![Telegram RSS](/zh-tw/img/rss/librewolf_a7v8CBfYce.webp)

而一些其他的網站，你只需要跟 AI 來回幾次基本上就會有結果了！

你就可以架設到你的 Cloudflare Workers 上，讓他去幫你抓網站的內容！

![Cloudflare Workers](/zh-tw/img/rss/librewolf_t9KshmP06I.webp)

然後第二個其實如果你跟我一樣架設在公開 VPS 網站上面的話

你會遇到的問題是 403 居多

![403](/zh-tw/img/rss/librewolf_akBR8CBKLe.webp)

因為很多網站都會鎖定 IP 導致我無法訂閱他們的 RSS 頻道

也算是麻煩的一點！

最後一個就是，避免會刷版的 RSS 也就是台灣大部分的媒體！

真的不誇張，我 RSS 剛剛重新整理跳出了還有 55 篇文章未讀！

一個小時耶，可以產出這麼多文章 XDD

相較公視的頻率就比較低一點，推薦訂閱 XD

## 這樣可以做到什麼效果

很多人用完 RSS 的時候，應該都是覺得我終於有自由的感覺！

而我是：我終於把我平時想要看的東西整合在一起了！

因為自己以前雖說也有訂閱其他的 RSS 但是我還沒有長久的伺服器可以保持著

現在是有能力了！所以就訂閱很多很多人的 RSS

還有一些我平時想要知道的資訊也訂閱！

非常的棒！所以你還不想要嘗試看看嗎？

小知識：我的網站也有 [RSS](/zh-tw/index.xml) 喔！
