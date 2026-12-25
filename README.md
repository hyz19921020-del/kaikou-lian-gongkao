# 开口练 · 公考面试 AI 陪练移动网页原型

这是第一阶段的可运行原型，已经包含完整的单题训练闭环。

- 选题与换题
- 准备倒计时
- 微信式按住说话
- 上传录音
- 音频权限不可用时自动进入演示录音模式
- 答题报告与六维评分展示
- 语音转写示例
- 再答一次和练下一道
- 126 道带来源的公开回忆版题目
- 关键词、题型和年份筛选
- 练习记录与本机统计

## 使用方式

直接打开 `index.html` 即可查看页面。

如果需要测试真实麦克风，请通过本地网页服务打开，因为浏览器通常只允许在 `localhost` 或 HTTPS 页面访问麦克风。

```powershell
cd E:\Codex\2026-12-24\new-chat\outputs
node -e "const http=require('http'),fs=require('fs'),path=require('path');http.createServer((req,res)=>{const p=path.join(process.cwd(),req.url==='/'?'index.html':req.url);fs.readFile(p,(e,d)=>{if(e){res.statusCode=404;return res.end('Not found')}res.end(d)})}).listen(8765,()=>console.log('http://localhost:8765'))"
```

然后在浏览器打开 `http://localhost:8765`。

当前版本已经接入 126 道带来源的公开回忆版题目。题面可能因考生记忆和公开整理存在细节差异，正式商用前需要继续做版权核验和教研校对。

语音识别和评分报告仍采用前端演示数据。下一步可以把录音上传、ASR 转写和真实评分 API 接入到现有页面。
