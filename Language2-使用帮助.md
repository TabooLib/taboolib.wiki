> 本教程所用到 **TabooLib** 为 **3.54** 版本
---

### 目录:

+ [工具介绍](#工具介绍)
+ [开发者帮助](#开发者帮助)
  + [如何创建语言文件](#如何创建语言文件)
  + [如何重载语言文件](#如何重载语言文件)
  + [如何调用语言文件](#如何调用语言文件)
+ [服主帮助](#服主帮助)
  + [语言文件在哪](#语言文件在哪)
  + [语言文件类型](#语言文件类型)
    + [[text]](#text)
    + [[title]](#title)
    + [[action]](#action)
    + [[json]](#json)
    + [[sound]](#sound)
    + [[book]](#book)
  + [PlaceholderAPI](#placeholderapi)
  + [错误代码](#错误代码)
+ [插件命令](#插件命令)
  + [变量的使用](#变量的使用)
  + [插件配合](#插件配合)

---
### 工具介绍
这是一款高自由度的语言文件工具，它可以帮助开发者们更便捷的设置插件提示信息，也可以为服主们带来更直观的语言配置文件。  
允许在 `TITLE、ACTION、JSON、MESSAGE、SOUND(3.73)` 四种类型中速快切换，而无需任何多余的代码。  
  
**开发者**:  
```java
// 发送给玩家
language2.get("MESSAGE").send(player);
// 发送给后台
language2.get("MESSAGE").console();
// 全服
language2.get("MESSAGE").broadcast();
```
  
**服主**:  
```yaml
MESSAGE:
- '[json]'
- '提示信息'
- '    text: 这是一条 JSON 信息'
```
---
### 开发者帮助
#### 如何创建语言文件
1. 在你的插件目录下创建文件夹 `Language2`，并新建一个文件，这里我使用的是 `Language2.yml`  
![](https://i.loli.net/2018/02/13/5a82d119117cd.png)
2. 随后在插件启动方法中根据以下代码创建实例
```java
public class Language2Demo extends JavaPlugin {
	
	private Language2 language2;
	
	@Override
	public void onEnable() {
		/**
		 * 语言文件叫什么名字第一个参数就写什么
		 * 如果留空则默认载入 "zh_CN.yml"
		 * 
		 * 如果文件不存在则会抛出 "FileNotFoundException" 异常
		 */
		language2 = new Language2("Language2", this);
	}
}
```
  
#### 如何重载语言文件
重载语言文件的方式有两种
1. 在原文件的基础上重载
```java
language2.reload();
```
2. 在新文件的基础上重载，该方式会释放 **Language2** 文件夹内的语言文件
```java
language2.reload("Language2_Copy");
```
  
#### 如何调用语言文件
调用的方式非常简单，没有任何复杂的代码。  
无需任何类型上的判断，这一切都交给 **Language2** 去做。
```java
        @EventHandler
	public void onCommand(PlayerCommandPreprocessEvent e) {
		if (e.getMessage().equals("/test")) {
			e.setCancelled(true);
			// 提示信息
			language2.get("MESSAGE").send(e.getPlayer());
		}
	}
```
---
### 服主帮助
#### 语言文件在哪
如果你的插件使用了 **Language2** 工具，那么你可以在 `"plugins/插件名/Language2"` 文件夹内找到相应的语言文件  
![](https://i.loli.net/2018/02/13/5a82d612c81b6.png)
  
---
#### 语言文件类型
##### Text
这是一种最简单的语言文件类型，无需任何注释即可使用。
```yaml
MESSAGE-1: '这是单行的一般提示'
MESSAGE-2: 
- '这是多行的一般提示'
- '允许多行!'
MESSAGE-3: 
- '[text]'
- '这个类型注释是允许省略的'
- '但是组合类型必须写'
```
---
##### Title
这种类型为大标题信息，它允许你自定义淡入、淡出以及持续时间。
```yaml
MESSAGE-1:
# 语言类型注释，缩进为 4 个空格
- '[title]'
# 大标题（可省略，默认为空）
- '    title: 大标题'
# 小标题（可省略，默认为空）
- '    subtitle: 小标题'
# 持续时间（可省略，淡入|持续|淡出，单位为 ticks，即 1/20 秒）
- '    stay: 10|40|10'
  
MESSAGE-2:
- '[title]'
- '    title: 单行大标题'
  
MESSAGE-3:
- '[title]'
- '    subtitle: 单行小标题'
  
MESSAGE-ALL:
- '[title]'
- '    title: 大标题'
- '    subtitle: 小标题'
- '    stay: 10|40|10'
```
---
##### Action
这种类型为动作栏信息，它允许你自定义持续时间
```yaml
MESSAGE-1:
# 语言类型注释，缩进为 4 个空格
- '[action]'
# 动作栏文本
- '    text: 动作栏提示'
# 重复几次（可省略，你可以理解为持续几秒）
- '    repeat: 1'
  
MESSAGE-2:
- '[action]'
- '    text: 持续1秒的动作栏提示'
  
MESSAGE-ALL:
- '[action]'
- '    text: 动作栏提示'
- '    repeat: 1'
```
---
##### Json
这种类型为 Json 信息，它允许你自定义点击动作，展示内容等功能。  
这个功能稍微有些复杂，如果你看不懂，把这个例子放到服务器里运行测试一下就会了。

示例1：
```yaml
MESSAGE-1:
# 语言类型注释，缩进为 4 个空格，所有缩进内容皆可省略。
- '[json]'
# 文本内容
- '文本内容 - 1'
# JSON内容
- '    text: 鼠标放到这里展示的内容'
# 换行
- '[break]'
# 文本内容
- '文本内容 - 2'
# JSON内容
- '    text: 点击输入指令/say HelloWorld!'
- '    command: /say HelloWorld!'
# 换行
- '[break]'
# 文本内容
- '文本内容 - 3'
# JSON内容
- '    text: 点击打印指令/say HelloWorld!'
- '    suggest: /say HelloWorld!'
```
玩家对话框看到的内容：
```console
文本内容 - 1
文本内容 - 2
文本内容 - 3
```
示例2：
```yaml
MESSAGE-2:
- '[json]'
- '大家好, 我是 ['
- '渣渣辉'
- '    text: 渣渣辉'
- '] 我在 ['
- '贪玩蓝月'
- '    text: 贪玩蓝月||点击输入指令 /say 我最爱玩贪玩蓝月'
- '    command: /say 我最爱玩贪玩蓝月'
- '] 等你。'
- '[break]'
- '点一下, 弯一年! 装备不花 ['
- '一分钱'
- '    suggest: /say 装备不花一分钱!'
- ']'
```
玩家对话框看到的内容：
```console
大家好, 我是 [渣渣辉] 我在 [贪玩蓝月] 等你。
点一下, 弯一年! 装备不花 [一分钱]
```
可用变量类型：（该类型的参数与 BOOK 不同，请勿混淆）
```yaml
text: 悬浮文本
# 示范
EXAMPLE:
- '测试'
- '    text: 悬浮文本'

command: 执行指令（由玩家执行）
# 示范
EXAMPLE:
- '测试'
- '    command: /say 666'

suggest: 打印指令（将指令复制到对话框中）
# 示范
EXAMPLE:
- '测试'
- '    suggest: /say 按下回车发送'

url: 打开连接（必须以 http:// 或 https:// 开头）
# 示范
EXAMPLE:
- '测试'
- '    url: http://www.mcbbs.net'

item: 悬浮物品（参数为 TabooLib 保存的物品名称）
# 示范
EXAMPLE:
- '测试'
- '    showitem: KingAxe'
```
---
##### Sound
这种类型需要 `3.73` 版本才能使用，允许向玩家发送音效。  
并允许和其他类型一起使用（3.73 版本新增多类型）。  

示例1：
```yaml
MESSAGE:
# 语言类型注释，缩进为 4 个空格，所有缩进内容皆可省略。
- '[text]'
- '一般提示'
- '[sound]'
# 音效提示，格式为 1.9+，可在 MinecraftWIKI 中获取。
- 'BLOCK_ANVIL_USE-1-1'
```
玩家对话框看到的内容：
```console
一般提示
```
并且还会收到 `BLOCK_ANVIL_USE` 音效。

---
##### Book
这种类型需要 `3.76` 版本才能使用，用来向玩家发送书本界面。  
因为内部构造器不同的缘故，所以这个会比 JSON 类型更加简单易懂。  

示例1：
```yaml
BOOK-TEXT:
# 书本类型注释
- '[book]'
- '书本单行文本'
- '&4书本单行文本'
- '&4&l书本单行文本'
# 翻页注释。
- '[page]'
- '<@1>'
- '<@1> | <@1> 单行重复变量'
- '<@1> | <@2> 单行不同变量'
# 书本内容变量，注意！所有变量必须写到 [book] 类型底部
# 因为一旦检测到 "@option" 这几个关键字，便会停止书本内容的检测。
- '@option:1'
- '    text: 文本'
- '    command: /say 执行命令1'
- '    showtext: 显示文本1'
- '@option:2'
- '    text: 测试'
- '    command: /say 执行命令2'
- '    showtext: 显示文本2'
```
可用变量类型：（该类型的参数与 JSON 不同，请勿混淆）
```yaml
text: 展示文本
# 示范
EXAMPLE:
- '@option:0'
- '    text: 测试'

command: 执行指令（由玩家执行）
# 示范
- '@option:0'
- '    command: /say 666'

suggest: 打印指令（将指令复制到对话框中）
# 示范
- '@option:0'
- '    suggest: /say 按下回车发送'

url: 打开连接（必须以 http:// 或 https:// 开头）
# 示范
- '@option:0'
- '    url: http://www.mcbbs.net'

page: 翻页（必须是数字）
# 示范
- '@option:0'
- '    page: 1'

showtext: 悬浮文字（鼠标放到展示文本上显示的内容）
# 示范
- '@option:0'
- '    showtext: 这里是悬浮文字'

showitem: 悬浮物品（参数为 TabooLib 保存的物品名称）
# 示范
- '@option:0'
- '    showitem: KingAxe'
```
---
#### PlaceholderAPI
**Lanuage2** 允许为每一条语言文件，单独配置是否启用 PlaceholderAPI。  
不管是 `JSON` 还是 `TITLE` 都能完美支持。

```yaml
# 占位符注释可以追加到任何类型之后
MESSAGE-1:
# 语言类型注释
# 占位符注释需要追加到第一行类型末尾，不可单独写。
- '[text][papi]'
- '&f变量提示, 玩家名称: %player_name%'
  
MESSAGE-2:
- '[action][papi]'
- '    text: 动作栏提示，玩家 %player_name%'
- '    repeat: 1'
```
---
#### 错误代码
你不用担心你的语言文件会无法生效，就算你填写的是 `TITLE` 类型，后台也能正常接收到文本提示。  
而无需担心你写错类型导致无法发送信息，**Language2** 会根据你的语言文件反馈以下错误代码。
  
```yaml
  0: 语言文件不存在
  1: 语言文本不存在
  10: 大标题语言类型识别异常
  11: 动作栏语言类型识别异常
  12: 动作栏重复次数异常
  20: JSON 空文本异常
  21: JSON 语言类型识别异常
  30: 大标题不兼容当前版本服务器
  31: 动作栏不兼容当前版本服务器
  40: 语言文件类型异常
  51: BOOK 语言类型识别异常
  52: BOOK 语言类型 url 地址错误（http:// or https://）
```

比如说你的 JSON 写成这个样子。
```yaml
MESSAGE-1:
- '[JSON]'
- '    command: /say 这是错误的JSON提示'
```
玩家对话框会看到以下内容：
```console
[<ERROR-20: MESSAGE-1>]
```
根据这些错误代码检查你的错误原因和错误地点
  
---
### 插件命令
以下命令使用 **TabooLib** 自带的 **Language2** 语言库
+ /language2 reload —— 重载语言库
+ /language2 send [玩家] [语言] <变量> —— 向玩家发送提示
  
#### 变量的使用
如何使用 `/lang2 send` 命令中的变量功能?  
首先你需要在 **TabooLib** 的语言库中找到相应的语言提示（没有就新写一个）
```yaml
TEXT: '&f正常的提示 变量: $0'
```
看到文本中的 $0 了吗，这就是 `/lang2 send` 命令的变量。  
这时候你在游戏内输入指令 `lang2 send ID TEXT 测试变量`  
  
你会在对话框看到以下内容：
```console
&f正常的提示 变量: 测试变量
```
当然你可以这样写
```yaml
TEXT: '&f正常的提示 变量: $0, $1, $2'
```
然后在游戏内输入指令 `lang2 send ID TEXT 变量1|变量2|变量3`  
  
你会在对话框看到以下内容：
```console
&f正常的提示 变量: 变量1, 变量2, 变量3
```
  
#### 插件配合
这个变量允许使用在任何类型的语言文本中，你可能会问我这个玩意儿有啥用？  
你可以在其他插件中，向玩家发送 **TabooLib** 语言库中的内容。
  
举个例子，假如你有一款小游戏插件，会在游戏结束后执行自定义命令:
```yaml
# 变量 %player% 玩家
# 变量 %winner% 胜利者
# 变量 %kills% 杀敌数  
COMMAND-END:
- 'language2 send %player% WIN %winner%|%kills%'
```
TabooLib 语言库内添加:
```yaml
WIN:
- '[title]'
- '    title: 玩家 $0 胜出!'
- '    subtitle: 杀敌数: $1'
- '    stay: 20|200|20'
```
  
这时游戏结束后，所有玩家就会收到大标题的胜出提示

---