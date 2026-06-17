# 实测案例：周天财经《Claude终于松口，第三方Agent能共享额度了》

**日期**：2026-06-16  
**触发**：用户给链接 `https://mp.weixin.qq.com/s/UZjooVX_3o75Asx4nklEYA`  
**容器类型**：新版"沉浸式"`content_noencode`（典型 AI 圈个人号）

## 失败链路

| 路径 | 结果 |
|---|---|
| 旧版 `js_content` 容器查找 | ❌ HTML 里完全不存在该 ID |
| 用旧版 SKILL 的 Python 脚本跑 | ⚠️ `chars=0`，**静默成功**——给用户假象 |

## 关键发现

第一次提取脚本只看 `js_content`：

```python
m = re.search(r'<div[^>]*id="js_content"[^>]*>(.*?)</div>\s*<script', h, re.S)
body_html = m.group(1) if m else ""  # ← 这里静默返回空
```

结果：`chars=0`，但脚本退出码 0——**符合班规"chars=0 不是成功"的反面教材**。

诊断步骤：

```powershell
$h.Contains('id="js_content"')   # → False
$h.Contains('content_noencode:') # → True
```

新版微信公众号"沉浸式文章"把正文塞在 inline JS 变量里：

```javascript
content_noencode: '这下Fable5能赛博\x0a复活了。事情是酱的，昨天还在伤心...'
```

`\x0a` 是换行的 JS string 转义。

## 成功提取（双容器兜底版本）

```text
TITLE: Claude终于松口，第三方Agent能共享额度了
AUTHOR: ?  (新版常缺，老实写"未知")
PUB: ?
chars=781
```

容器：`content_noencode` 变量 → 路径 B 命中  
元数据：只有 `og:title` 可得；`nickname` / `ct` 缺失（新版常见）

## 关键内容（摘）

文章给了"赛博复活 Fable 5"的具体方法：

```
github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/CLAUDE-FABLE-5.md
claude --dangerously-skip-permissions --system-prompt-file CLAUDE-FABLE-5.md
```

后续核实：GitHub 文件真实存在（122KB Anthropic 风格 system prompt），但实测结论与第一篇 APPSO 一致——"只是 cosplay，不是真复活"。

## 这次的关键陷阱回放

**陷阱**：JS string 转义不是 JSON 转义。

第一次想"直接当 JSON 字符串解":

```python
import json
s = json.loads(matched_string)  # ❌ 会因 \x0a 这种 JS 特有转义失败
```

正确做法：**手写 JS string 解码器**，处理 `\xXX`、`\uXXXX`、`\n`、`\t` 等转义：

```python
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
    if c == "'": break
    buf.append(c); j += 1
```

## 验证

| 字段 | 旧版（APPSO） | 新版（周天财经） |
|------|--------------|-----------------|
| `js_content` 容器存在 | ✅ | ❌ |
| `content_noencode` 变量存在 | ✅（同时也有） | ✅ |
| `og:title` | ✅ | ✅ |
| `var nickname` | ✅ APPSO | ❌ |
| `var ct` | ✅ 2026-06-15 15:03 | ❌ |
| 一份脚本两版通吃 | ✅ | ✅ |

**结论**：双容器策略（优先 `js_content`、回退 `content_noencode`）在两种典型公众号上都跑通。
