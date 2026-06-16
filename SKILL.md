---
name: wechat-read
description: Use when the user asks to read a WeChat Official Account article (mp.weixin.qq.com link). Bypasses anti-scraping (Jina / WebFetch / curl all blocked or return CAPTCHA pages) by fetching raw UTF-8 bytes via PowerShell HttpWebRequest with a browser UA, then extracts body from either the legacy `js_content` div OR the new immersive-stream `content_noencode` JS variable — both containers covered so older APPSO-style articles and newer 沉浸式 stream articles all work.
---

# WeChat Article Reader

读 `mp.weixin.qq.com` 文章的稳定姿势。微信公众号反爬层层叠叠：

| 路径 | 结果 |
|---|---|
| Jina (`r.jina.ai/...`) | ❌ 返回"环境异常 + 验证码"页 |
| Claude 自带 WebFetch | ❌ Anthropic 后端走出口被拦 |
| PowerShell `Invoke-WebRequest` | ⚠️ 能拿 200，但 UTF-8 字节被当 GBK 解，全篇乱码 |
| `HttpWebRequest` 原始字节 + 浏览器 UA | ✅ 实测稳定 |

## When to use

- URL 形如 `https://mp.weixin.qq.com/s/...`
- 用户说"读这篇微信文章"、"看下这个公众号"、贴公众号链接让你解读
- 任何需要拿到公众号正文的场景（摘要、对比、提取一手数据）

## Step 1：原始字节下载（PowerShell）

```powershell
$url = "<wx-url>"
$out = "$env:TEMP\wx_raw.html"

$req = [System.Net.HttpWebRequest]::Create($url)
$req.UserAgent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
$req.Headers.Add("Accept-Language","zh-CN,zh;q=0.9")
$req.Timeout = 30000

$resp = $req.GetResponse()
$ms = New-Object System.IO.MemoryStream
$resp.GetResponseStream().CopyTo($ms)
[System.IO.File]::WriteAllBytes($out, $ms.ToArray())
$resp.Close()

"len=" + $ms.Length
"sha8=" + (Get-FileHash $out -Algorithm SHA256).Hash.Substring(0,8)
```

**为什么必须这样**：`Invoke-WebRequest` 内部对 response body 做编码推断时，会把 UTF-8 字节按系统码页（中文 Windows = GBK / cp936）解码——所有中文字符变乱码。`HttpWebRequest` + `WriteAllBytes` 走原始字节路径，由后续 Python 按 UTF-8 解码，干净。

## Step 2：双容器提取（Python）

微信文章正文有两种存放方式：

| 类型 | 容器 | 典型公众号 |
|------|------|----------|
| **旧版** | `<div id="js_content">...</div>` | APPSO、知名科技号、传统排版 |
| **新版"沉浸式"流式文章** | inline JS 变量 `content_noencode: '<html-string>'` | 短内容创作者、AI 圈个人号 |

新版 HTML 里 `js_content` 完全不存在，正文塞在 JS 里、`\x0a` 是换行。**两种都试**：

```python
import re, html, datetime

with open(r"<path-to-html>", encoding="utf-8") as f:
    h = f.read()

def find_meta(name):
    m = re.search(r'<meta[^>]+(?:property|name)="' + name + r'"[^>]+content="([^"]*)"', h)
    return html.unescape(m.group(1)) if m else None

title = find_meta("og:title")

# 路径 A：旧版 js_content
m = re.search(r'<div[^>]*id="js_content"[^>]*>(.*?)</div>\s*<script', h, re.S)
body_html = ""

if m:
    body_html = m.group(1)
else:
    # 路径 B：新版 content_noencode JS string
    i = h.find("content_noencode:")
    if i > 0:
        i = h.find("'", i)
        j = i + 1
        buf = []
        while j < len(h):
            c = h[j]
            if c == "\\" and j + 1 < len(h):
                nx = h[j+1]
                if nx == "x" and j + 3 < len(h):
                    buf.append(chr(int(h[j+2:j+4], 16))); j += 4; continue
                if nx == "u" and j + 5 < len(h):
                    buf.append(chr(int(h[j+2:j+6], 16))); j += 6; continue
                buf.append({'n':'\n','t':'\t','r':'\r',"'":"'",'"':'"','\\':'\\','/':'/'}.get(nx, nx))
                j += 2; continue
            if c == "'":
                break
            buf.append(c); j += 1
        body_html = "".join(buf)

# 去标签
body = re.sub(r'<br[^>]*>', '\n', body_html)
body = re.sub(r'</p>', '\n\n', body)
body = re.sub(r'</(h[1-6]|li|blockquote|section|div)>', '\n', body)
body = re.sub(r'<style[^>]*>.*?</style>', '', body, flags=re.S)
body = re.sub(r'<script[^>]*>.*?</script>', '', body, flags=re.S)
body = re.sub(r'<[^>]+>', '', body)
body = html.unescape(body)
body = re.sub(r'\n{3,}', '\n\n', body).strip()

print(f"TITLE: {title}")
print(f"chars: {len(body)}")
```

## 元数据提取

| 字段 | 出处 |
|------|------|
| 标题 | `<meta property="og:title" content="...">` |
| 公众号名 | `var nickname = htmlDecode("...")`（旧版有，新版常缺） |
| 发布时间 | `var ct = "<unix-timestamp>"`（同上） |
| 原文 URL | `<meta property="og:url" content="...">` |

新版沉浸式文章 `nickname` / `ct` 大概率拿不到，老实写"作者未知 / 时间未知"，**不要编**。

## 已知陷阱

- ❌ 只看 `js_content` 容器 → 新版沉浸式文章一律 0 字符正文
- ❌ Python 直接 `urllib.request` → 微信检测后返回反爬页（无浏览器 UA + Accept-Language）
- ❌ `Invoke-WebRequest -OutFile` → 同样存在编码推断问题
- ❌ 假设 `content_noencode` 是 JSON 编码 → 实际是 JS string 转义（`\x0a` 而不是 `
`）
- ⚠️ 微信会偶发对 IP 加风控，连续抓多篇要 `Start-Sleep` 至少 2 秒间隔
- ⚠️ 部分文章正文里有"段落是图片"的内容，`content_noencode` / `js_content` 里只有 `<img>`，需要单独提 `data-src` 走 OCR 或 vision

## 实测案例

发现日期：2026-06-16

| 公众号 | 文章 | 容器 | 结果 |
|---|---|---|---|
| APPSO | 《Claude Fable 5 平替指南突然爆火》 | `js_content`（旧版） | ✅ 4240 字 |
| 周天财经 | 《Claude终于松口，第三方Agent能共享额度了》 | `content_noencode`（新版） | ✅ 781 字 |

两个版本一份脚本兜底，跑通。
