# dsh-answer-top

回答结束后，自动滚到这一轮回答的开头 —— 长回答不用再手动往上翻。

<!-- 截图/GIF：回答结束 → 自动跳回这轮回答第一行 -->

## 它能做什么

DeepSeek Harness 的 AI 回答完，页面停在**末尾**。回答一长，想从头读就得手动往上翻半天。

装上它之后：**回答结束的瞬间，自动滚到这轮回答的第一行**，直接从头往下读。

- 只对**最后一轮**生效，翻历史消息不打扰
- 回答太短（低于阈值）**不滚**，避免页面无意义跳动
- 输入框下方常驻「⤒ 回滚」按钮，随时手动回滚
- 开关、阈值都可在设置页调整

## 安装

```bat
dsh plugin --profile desktop add dsh-answer-top
```

本地开发 / 从源码安装：

```bat
dsh plugin --profile desktop add link:<你的插件目录>
```

## 使用

装完重启 DSH 即生效，默认开启。

- **开关**：DSH 设置 → 「自动回滚」→ 总开关
- **触发阈值**：回答高度低于 `视口 × 25%` 或 `80px`（取更高）时不滚，可拖滑块调
- **手动回滚**：输入框下方「⤒ 回滚」按钮

## 隐私

不联网、不上传、不收集任何数据。所有设置只存在本机浏览器 `localStorage`，卸载即清。

## 常见问题

**关了开关还在滚？** 多半是旧版本缓存，在浏览器控制台执行：

```js
localStorage.removeItem('dsh-answer-top:config')
localStorage.removeItem('dsh-answer-top')
location.reload()
```

**升级 DSH 后失效？** 插件依赖 DSH 的 DOM 契约，升级后属性名可能变化，来 GitHub 提 issue。

## License

MIT
