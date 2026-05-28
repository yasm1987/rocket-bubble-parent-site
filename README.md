# 火箭泡英语口语馆 静态网站版 V3

修复内容：
1. 表单可提交到 Netlify Forms 后台
2. 提交成功后跳转到 `/thank-you.html`
3. 手机/微信浏览器再次进入时强制回到首页顶部，不会停留在 `#booking` 或页面中间

上传文件：
- index.html
- thank-you.html
- README.md

Netlify 设置：
- Build command：留空
- Publish directory：留空，或填 `.`
- Base directory：留空

表单后台：
Netlify → Site → Forms → trial-booking
