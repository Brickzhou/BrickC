# 素材/文案替换说明

1. **结构概览**
   - `index.html`：网页主体，已经把所有图片、视频、文字标注好 `data-*` 属性，方便定位。
   - `assets/css`：存放 CSS 文件，如果要自定义样式可以直接改这里或追加新的 CSS。
   - `assets/js`：存放网页用到的 JS 脚本。
   - `assets/media`：放图片、视频、音频等素材。现在只放了官网 logo，其他文件留空等你替换。
   - `content/text-map.json`：把页面所有文字、按钮、对应的视频文件名都列出来，方便对照修改。

2. **替换文字**
   - 打开 `content/text-map.json`，找到对应区域，比如 `heroSlides` 数组里的 `title`、`description`、`button`。
   - 或者直接在 `index.html` 中搜索 `data-text-id="slide_1.title"` 这样的标记，替换紧挨着的文字即可。

3. **替换图片/视频**
   - 准备好自己的素材文件，比如首页第一屏电脑端大视频，就命名成 `slide1-desktop.mp4` 并放进 `assets/media`。
   - 手机端视频命名为 `slide1-mobile.mp4`，以此类推。
   - 如果想新增别的命名，只要改动 `index.html` 中对应 `<video>` 的 `src` 路径，同时在 `text-map.json` 里也改一下，方便以后查阅。

4. **菜单与社交链接**
   - 所有导航和社交链接都在 `text-map.json` 的 `header` 节点里，改完之后再对应更新 `index.html` 中的 `href`。

5. **如何预览**
   - 双击 `index.html` 用浏览器打开即可。
   - 如果浏览器阻止本地视频自动播放，可以先把视频换成较小的 mp4 或者用浏览器设置允许自动播放。

6. **常见问题**
   - **样式没变？** 确认有没有清除浏览器缓存；或者直接在地址栏输入 `file:///C:/Users/你的用户名/Desktop/refikanadol_site_local/index.html` 强制刷新。
   - **视频太大？** 可以先用压缩工具（如 HandBrake）压到 20~30MB 再放进 `assets/media`。
