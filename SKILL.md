---
name: flight-birthday-site
description: Build or update a cinematic aviation-themed birthday website with a private boarding gate, a first-person cockpit flight past a landmark, a timed fireworks greeting, and an optional travel globe and city diary. Use when adapting this flow to a new recipient, changing an individual scene, or verifying and publishing the resulting site.
license: MIT
---

# 飞行生日网站

用真实地标和清晰的飞行节奏把生日祝福串起来。交付一个可以本地运行的网页项目。修改已有网站时，先确认当前入口和路由，再定位用户点名的画面或阶段。在交付前重走该阶段的前后两步，避免短改动切断后续内容。

## 确定体验和内容

- 将乘客昵称、年龄、航班号、倒计时目标与时区、目的地文案、祝福段落和可选署名集中配置。登机密码和会话密钥放在服务端。示例使用虚构身份和独立配置。
- 主流程为「登机页 → 驾驶舱待命 → 点击 START FLIGHT → 滑跑、离地、穿云 → 飞越地标 → 进近、接地、滑行 → 生日数字 → 点击数字看祝福和烟花 → 自动回到数字」。从生日页可进入动态世界地图、旅行地球、城市日记，以及用户选用的登机牌、倒计时和其他章节。
- 为各场景留清晰入口。驾驶舱和烟花是两段独立的音画体验。支持直接跳过飞行、静音、2D 显示和系统减少动态效果偏好。背景音乐随明确操作才开始，切页或结束时停止。
- 专项实现详见 [驾驶舱与生日秀](FLIGHT-AND-BIRTHDAY.md)。使用世界地图、城市日记、登机验证或上线时读 [旅行地图与发布](TRAVEL-AND-DEPLOY.md)。两份参考也列出了原型的关键文件名，便于定位已有实现。

## 构建和交付

1. 在已有工作区保留可用实现。新建项目可用 React 和 Vite 管理页面、Canvas 2D 绘制驾驶舱和烟花、Three.js 绘制地球。根据实际场景选择手写时间轴或 GSAP，避免同一个动画同时依赖多个主时钟。
2. 先打通各阶段和分享路径，再打磨镜头与音效。用有来源记录的原创或许可素材。地标实拍、生成插画、示意路线和真实记录各自标明。
3. 运行项目的测试与生产构建。用桌面浏览器以及窄屏 WebKit 检查完整流程，包含错误密码、慢加载、静音、落地跳转、烟花循环和已启用的地图功能。用减少动态效果或强制 2D 再跑一遍核心体验。
4. 用户要求发布时更新他授权的项目，检查正式 HTTPS 地址的无痕访问与资源响应。交付可分享的网址或本地预览地址，并写明验证覆盖的设备、场景和实际限制。
