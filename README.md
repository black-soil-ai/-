# 途上之乐 · 部署到 GitHub Pages 说明

这个文件夹里是完整的应用本体，**不要改动文件名**：

```
index.html      日记本体（界面 + 逻辑，已在本地验证可安装）
manifest.json   应用清单（图标、名称、全屏模式）
sw.js           Service Worker（离线缓存，缺它浏览器就不给安装）
icon-192.png    图标
icon-512.png    图标
.nojekyll       让 GitHub 原样发布文件
```

---

## 一、上传（电脑上做，5 分钟）

1. 打开 https://github.com ，登录后点右上角 **+ → New repository**
2. 名字填 `tushang-zhile`，选 **Public**，其它不用勾，点 **Create repository**
3. 在新仓库页面点 **uploading an existing file**
4. 把本文件夹里的 **6 个文件全选拖进去**（注意：只拖文件，不要拖外层文件夹）
5. 下方点 **Commit changes**
6. 进 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main** 和 **/(root)**，点 **Save**
7. 等 1 分钟，页面顶部会出现网址，形如：
   `https://你的用户名.github.io/tushang-zhile/`
   **地址必须带最后的 `/`**

## 二、手机上装成应用

1. 用 **Edge 或 Chrome** 打开上面的网址（不要在豆包、微信里点开）
2. 等扉页出来，下拉刷新一次
3. 菜单 → **安装应用 / 安装到此设备**，这次会正常弹出确认
4. 桌面出现墨黑金字「途」图标，打开是全屏无地址栏

iOS / Safari 则是：分享 → 添加到主屏幕。

## 三、手机电脑同步（Supabase）

1. 打开 https://supabase.com 注册，**New project**（免费套餐够用，区域选 Singapore 快一点）
2. 进项目 → 左侧 **SQL Editor** → 把日记里 ⚙ 设置弹层给的那段建表 SQL 粘进去 → **Run**
3. 左侧 **Project Settings → API**，复制两个值：
   - `Project URL`
   - `anon public` key
4. 在日记里点右上角 ⚙，把这两项和自定的同步口令填进去，保存
5. 电脑端、手机端**各填一次**（同样的三个值）
6. 之后任一端保存，另一端刷新即见；断网先存本地，联网自动补传

## 四、旧日记别忘了搬（重要）

现在 doubao.link 那个地址里的日记，存在**那个网址的浏览器本地**，不会自动跟到新地址。

搬迁顺序：
1. 旧地址 → ⚙ 设置 → **导出备份**，存一份 JSON
2. 新地址打开 → ⚙ 设置 → **导入备份**，选那个 JSON
3. 确认目录里日记都在，再配置 Supabase 上传

手机上的旧数据同理：先在手机旧地址导出，再在新地址导入。

---

## 常见问题

**装了但打开是旧界面**：下拉刷新一次；service worker 会更新。
**换版本后不更新**：把 `sw.js` 里的 `tushang-zhile-v3` 改成 v4 再上传，强制刷新缓存。
**图标是空白**：确认 `icon-192.png`、`icon-512.png` 确实上传到了仓库根目录。
**想改仓库名**：改名后网址会变，等于换了一个站点，本地数据不跟过来，需重新备份导入。
