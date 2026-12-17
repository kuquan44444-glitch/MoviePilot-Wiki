---
title: Using Tencent Cloud CDN as a WeCom Reverse Proxy
description: Historical guide - using Tencent Cloud CDN to forward the WeCom interface
published: 1
date: 2026-12-17T11:20:00.000Z
tags: English
editor: markdown
dateCreated: 2024-08-21T04:36:55.554Z
---

## 0. Preparation
1. Apply for a Tencent Cloud account and enable the CDN service
2. Apply for WeCom (Enterprise WeChat) and create an application ![Illustration of creating a WeCom application](https://p.sda1.dev/18/858800e3a3d5d5f9bf788d50273e7b59/image.png)
3. A domain name, filed or not
4. An SSL certificate (required)
## 1. CDN Configuration
1. Log in to Tencent Cloud and open the [CDN management page](https://console.cloud.tencent.com/cdn/domains)
2. Click Add Domain and enter the acceleration domain; if it is filed, choose domestic acceleration, otherwise choose overseas acceleration
3. Configure the other items as shown; adding a usage limit rule is recommended (1G per month is enough) to prevent excessive traffic from draining the account balance; you can also add a per-IP access frequency limit to defend against some CC attacks ![Illustration of other Tencent CDN settings](https://p.sda1.dev/18/a3756e3b08412d9c8623173b26542d1e/image.png)
4. Configure HTTPS and the CNAME record, resolve the domain to the domain provided by Tencent Cloud, and submit after verification succeeds
5. Open the origin configuration interface in the acceleration domain settings, configure the origin HTTP request header, and add a rule as shown ![Illustration of adding an X-Forwarded-For header rule](https://p.sda1.dev/18/1b6baf8d5b5fc2821357a86acedc6570/image.png)
6. After all configuration is done, wait for the acceleration domain configuration to take effect
## 2. WeCom Configuration
1. Open the [WeCom management console](https://work.weixin.qq.com/wework_admin/frame#apps), click Application Management, and choose the application just created

2.1 Configure the enterprise trusted IP; for overseas acceleration you can fill in the following IPs, for domestic acceleration look them up yourself
```
101.33.17.22;101.33.17.55;101.33.17.73;101.33.17.76;107.155.58.10;107.155.58.28;107.155.58.7;107.155.58.8;107.155.58.9;18.162.220.166;18.167.169.187;203.205.136.235;43.152.14.32;43.152.23.34;43.152.24.50;43.152.25.101;43.152.25.102;43.152.25.98;43.159.69.117;43.159.69.54;43.159.69.61;54.150.37.130
```
2.2
You can use `nslookup your-domain.com` to get the CDN origin IP, and add this IP to hosts and the enterprise trusted IPs, for example
```
#hosts
101.33.17.22  api.qywxpush.email.cdn.dnsv1.com
```
3. Fill `WECHAT_PROXY=https://test.com` into the environment variables, where `test.com` is the acceleration domain (you can test with ``https://api.qywxpush.email``)
4. Use WeChat to scan the QR code in [WeChat Plugin](https://work.weixin.qq.com/wework_admin/frame#profile/wxPlugin) and follow the plugin
