# ee代下助手（Tampermonkey / Violentmonkey 油猴脚本）

在 **Rapidgator、Nitroflare、KatFile、Keep2Share、Fboom、Turbobit、Filejoker、Hitfile、DepositFiles、Fikper、Tezfiles** 等 27 个海外网盘（免空）文件页面右下角自动添加一个 **「⚡ 使用 ee代下 满速下载」** 悬浮按钮，点击即可一键跳转到 [ee代下中转平台](https://ksrgszk.cn/) 自动填入当前链接解析高速直链。

- 官网主页：<https://ksrgszk.cn/>
- 油猴脚本官方介绍页：<https://ksrgszk.cn/tools/userscript/>
- 实时网盘支持状态与倍率查询：<https://ksrgszk.cn/pans/>
- IDM / aria2c 满速下载教学：<https://ksrgszk.cn/help/>

---

## 核心特点

- **一键直达解析**：无需手动复制粘贴网盘网址，点击右下角悬浮按钮自动带上当前链接进入代下中心。
- **零侵入 & 零权限**：采用 `@grant none` 与 Shadow DOM 样式隔离，不读取任何 Cookie、不篡改原网页内容、不收集任何隐私数据。
- **覆盖 27+ 主流海外网盘（免空）**：同时兼容常用镜像短链域名（如 `rg.to`、`k2s.cc`、`turb.to`、`hil.to`、`dfiles.eu`、`nitro.download`、`katfile.cloud` 等）。
- **可随时关闭**：支持点击右侧 `×` 一键隐藏当前页面的悬浮按钮。

---

## 安装方法

1. 在 Chrome / Edge / Firefox 浏览器中安装 [Tampermonkey（油猴）](https://www.tampermonkey.net/) 或 [Violentmonkey（暴力猴）](https://violentmonkey.github.io/) 扩展。
2. 点击下方链接一键安装脚本：
   - [点此一键安装 ee-daixia-helper.user.js](https://raw.githubusercontent.com/815101909/ee-daixia-helper/main/ee-daixia-helper.user.js)
3. 打开任意支持的海外网盘文件下载页，点击右下角 **「使用 ee代下 满速下载」** 即可。

---

## 支持的海外网盘（免空）列表

| 网盘名称 | 支持域名 / 镜像 | 独立解析入口 |
| :--- | :--- | :--- |
| **Rapidgator** | `rapidgator.net` / `rg.to` | [Rapidgator 在线解析](https://ksrgszk.cn/app/rapidgator/) |
| **Nitroflare** | `nitroflare.com` / `nitro.download` | [Nitroflare 在线解析](https://ksrgszk.cn/app/nitroflare/) |
| **KatFile** | `katfile.com` / `katfile.cloud` | [KatFile 在线解析](https://ksrgszk.cn/app/katfile/) |
| **Keep2Share** | `k2s.cc` / `keep2share.cc` | [Keep2Share 在线解析](https://ksrgszk.cn/app/keep2share/) |
| **Fboom** | `fboom.me` / `fileboom.me` | [Fboom 在线解析](https://ksrgszk.cn/app/fboom/) |
| **Turbobit** | `turbobit.net` / `turb.to` | [Turbobit 在线解析](https://ksrgszk.cn/app/turbobit/) |
| **Filejoker** | `filejoker.net` | [Filejoker 在线解析](https://ksrgszk.cn/app/filejoker/) |
| **Uploadgig** | `uploadgig.com` | [Uploadgig 在线解析](https://ksrgszk.cn/app/uploadgig/) |
| **MEGA** | `mega.nz` | [MEGA 在线解析](https://ksrgszk.cn/app/mega/) |
| **MediaFire** | `mediafire.com` | [MediaFire 在线解析](https://ksrgszk.cn/app/mediafire/) |
| **Alfafile** | `alfafile.net` | [Alfafile 在线解析](https://ksrgszk.cn/app/alfafile/) |
| **Daofile** | `daofile.com` | [Daofile 在线解析](https://ksrgszk.cn/app/daofile/) |
| **Wdupload / Emload** | `wdupload.com` / `emload.com` | [Wdupload 在线解析](https://ksrgszk.cn/app/wdupload/) |
| **Takefile** | `takefile.link` | [Takefile 在线解析](https://ksrgszk.cn/app/takefile/) |
| **Xubster** | `xubster.com` | [Xubster 在线解析](https://ksrgszk.cn/app/xubster/) |
| **Ex-Load** | `ex-load.com` / `container.cool` | [Ex-Load 在线解析](https://ksrgszk.cn/app/exload/) |
| **Filespace** | `filespace.com` | [Filespace 在线解析](https://ksrgszk.cn/app/filespace/) |
| **FilesMonster** | `filesmonster.com` | [FilesMonster 在线解析](https://ksrgszk.cn/app/filesmonster/) |
| **Novafile** | `novafile.org` / `nfile.cc` | [Novafile 在线解析](https://ksrgszk.cn/app/novafile/) |
| **Hotlink** | `hotlink.cc` | [Hotlink 在线解析](https://ksrgszk.cn/app/hotlink/) |
| **Extmatrix** | `extmatrix.com` | [Extmatrix 在线解析](https://ksrgszk.cn/app/extmatrix/) |
| **Upstore** | `upstore.net` / `upsto.re` | [Upstore 在线解析](https://ksrgszk.cn/app/upstore/) |
| **Wayshare** | `wayshare.cc` | [Wayshare 在线解析](https://ksrgszk.cn/app/wayshare/) |
| **Hitfile** | `hitfile.net` / `hil.to` | [Hitfile 在线解析](https://ksrgszk.cn/app/hitfile/) |
| **DepositFiles** | `depositfiles.com` / `dfiles.eu` / `dfiles.ru` | [DepositFiles 在线解析](https://ksrgszk.cn/app/depositfiles/) |
| **Fikper** | `fikper.com` | [Fikper 在线解析](https://ksrgszk.cn/app/fikper/) |
| **Tezfiles** | `tezfiles.com` | [Tezfiles 在线解析](https://ksrgszk.cn/app/tezfiles/) |

### 更新日志
- **v1.2.0**：新增 **Hitfile (`hitfile.net` / `hil.to`)、DepositFiles (`depositfiles.com` / `dfiles.eu` / `dfiles.ru`)、Fikper (`fikper.com`)、Tezfiles (`tezfiles.com`)** 4 家海外网盘（免空）一键解析支持，覆盖总数增至 27 家；上线官网专属脚本说明页。
- **v1.1.0**：补全全部 23 个海外网盘（免空）名称与域名说明；新增 MEGA 等 SPA 单页网盘路由变化监听，切换文件页自动更新悬浮按钮与链接。
- **v1.0.0**：首次发布，支持 23 个海外网盘右下角一键跳转解析。

---

## 搭配多线程工具跑满本地宽带

转存生成多线路 CDN 直链后，配合多线程下载器可彻底告别 50KB/s 限速与断线重下：

- Windows 推荐：[IDM 16 线程设置教学](https://ksrgszk.cn/help/idm-multithread-guide/)
- Linux / macOS / NAS 推荐：[aria2c 满速下载指令大全](https://ksrgszk.cn/help/aria2c-fullspeed-commands/)
- 原理与排错：[海外网盘（免空）限速原因与解决方案](https://ksrgszk.cn/help/overseas-pan-speed-limit/)

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
