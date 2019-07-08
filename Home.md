![](https://i.loli.net/2019/07/06/5d1f802426f2a12175.png)

---

欢迎使用 **TabooLib v5**!  
它不再是插件，不再基于插件机制加载和运行。

---

**更便捷!**  
服主使用时不需要额外下载前置插件，启动类将自动下载和更新。

**更轻量!**  
新版移除了旧版绝大多数功能性代码，并最大程度减少输出信息。

**更规范!**  
新版重新规范了类名方法名，删除了过时的代码并优化使用体验。

---

选择 **TabooLib v5** 能带来什么?

**最便捷的语言文件系统**  
```java
public class ExamplePlugin extends Plugin {

    @Override
    public void onStarting() {
        TLocale.sendToConsole("plugin-starting");
    }
}
```

**更方便第三方库下载**
```java
@Dependency(type = Dependency.Type.LIBRARY, maven = "org.scala-lang:scala-library:2.12.6")
@Dependency(type = Dependency.Type.LIBRARY, maven = "org.jetbrains.kotlin:kotlin-stdlib:1.2.31")
public class ExamplePlugin extends Plugin {
    // ...
}
```

**更方便的监听器注册**
```java
@TListener
public class ExampleListener extends Listener {
    // ...
}
```

**更方便的调度器注册**
```java
public class ExamplePlugin extends Plugin {
    
    @TSchedule(period = 10)
    static void run() {
        // ...
    }
}
```

**更方便的配置文件创建**
```java
public class ExamplePlugin extends Plugin {
    
    @TInject("settings.yml")
    TConfig conf;
}
```

**更方便的数据包操作**
```java
public class ExamplePlugin extends Plugin {

    @TInject
    TPacketListener listener = new TPacketListener() {

            @Override
            public boolean onSend(Player player, Object packet) {
                if (packet instanceof PacketPlayOutChat) {
                    IChatBaseComponent c = (IChatBaseComponent) SimpleReflection.getFieldValue(PacketPlayOutChat.class, packet, "a");
                    return !c.getText().contains("【脏话】");
                }
                return true;
            }
        };
}
```

**更方便的序列化接口**
```java
public class SimpleData implements TSerializable {

    private String text = "123";
    private int number = 100;

    @TSerializeCollection
    private List<Double> numberList = Lists.newArrayList(1.0, 2.0, 3.0);

}
```
> {"serializeObject":{"text":"123","number":"100","numberList":"[\"1.0\",\"2.0\",\"3.0\"]"}}

**更方便的命令创建**
```java
public class ExamplePlugin extends Plugin {
    
    @TInject
    CommandBuilder commadn = CommandBuilder.create("examplecommand", null)
            .execute((sender, args) -> {
                // ...
            });
}
```

**更方便的版本转换**
```java
public class SimpleAiSelector {

    private static PathfinderCreator internalPathfinderCreator;
    private static PathfinderExecutor internalPathfinderExecutor;

    public SimpleAiSelector() {
        try {
            internalPathfinderCreator = (PathfinderCreator) SimpleVersionControl.createNMS("me.skymc.taboolib.common.pathfinder.internal.InternalPathfinderCreator").translate().newInstance();
            internalPathfinderExecutor = (PathfinderExecutor) SimpleVersionControl.createNMS("me.skymc.taboolib.common.pathfinder.internal.InternalPathfinderExecutor").translate().newInstance();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

**更方便的生物 AI 创建**
```java
public class FollowAi extends SimpleAi {

    private Player owner;
    private LivingEntity entity;
    private double speed;
    private double startDistance = 5;
    private double stopDistance = 2;
    private double teleportDistance = 10;

    public FollowAi(Player owner, LivingEntity entity, double speed) {
        this.owner = owner;
        this.entity = entity;
        this.speed = speed;
    }

    @Override
    public boolean shouldExecute() {
        return continueExecute();
    }

    @Override
    public boolean continueExecute() {
        return owner != null && owner.isOnline() && entity != null && entity.isValid();
    }

    @Override
    public void startTask() {
        updateTask();
    }

    @Override
    public void updateTask() {
        if (!entity.getWorld().equals(owner.getWorld()) || entity.getLocation().distance(owner.getLocation()) > teleportDistance) {
            entity.teleport(owner.getLocation());
        } else if (entity.getLocation().distance(owner.getLocation()) > stopDistance) {
            SimpleAiSelector.getExecutor().navigationMove(entity, owner.getLocation(), speed);
        }
    }
}
```

还有很多.