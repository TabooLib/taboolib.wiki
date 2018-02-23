### 目录：
+ [Language2 使用帮助](https://github.com/Bkm016/TabooLib/wiki/Language2-%E4%BD%BF%E7%94%A8%E5%B8%AE%E5%8A%A9)
---
#### 如何启用更新检测?
打开 `"TabooLib/config.yml"` 文件将配置 `UPDATE-CHECK` 改为 `true`。  
如果没有这个选项就在底部加上，启用更新检测你将会在服务器启动时获取本插件的最新版本。
```yaml
...

# 是否启用调试模式
# 启用后将收到来自其他插件的调试信息
DEBUG: false

# 是否启用更新检测
UPDATE-CHECK: true

...
```