# 前言
这个模块基本是我(Zoyn)在维护, 所以我就来写写这个粒子库里面都有些啥吧

- [ParticleObject(粒子特效对象)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#particleobject%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)
- [Projector(投影器)](https://github.com/602723113/ParticleLib/wiki/Projector(%E6%8A%95%E5%BD%B1%E5%99%A8))
- [Coordinate(坐标器)](https://github.com/602723113/ParticleLib/wiki/Coordinate(%E5%9D%90%E6%A0%87%E5%99%A8))
- [EquationRenderer(函数渲染器)](https://github.com/602723113/ParticleLib/wiki/EquationRenderer(%E5%87%BD%E6%95%B0%E6%B8%B2%E6%9F%93%E5%99%A8))
- [BezierCurve(贝塞尔曲线)](https://github.com/602723113/ParticleLib/wiki/BezierCurve(%E8%B4%9D%E5%A1%9E%E5%B0%94%E6%9B%B2%E7%BA%BF))
- [Matrix(矩阵)](https://github.com/602723113/ParticleLib/wiki/Matrix(%E7%9F%A9%E9%98%B5))
# ParticleObject(粒子特效对象)
## 首先要说的
基本上所有的**特效类**都已经继承了 ParticleObject 这个类, 首先来说介绍一下这个类的几个自带的方法
### ParticleObject#alwaysShow
可以使得当前的特效一直进行显示, 只不过 ParticleLib 会占用主线程来执行计算

### ParticleObject#alwaysShowAsync
跟 alwaysShow 一样, 只不过 ParticleLib 会使用异步的方式来执行计算并显示特效

### ParticleObject#turnOffTask
目的是关闭当前一直在显示的特效

### ShowType
如果你想知道当前显示特效是 Sync 还是 Async , 你可以使用 getShowType 的方法来获取

## 特效列表
### 基础特效
- [Line(线)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#line%E7%BA%BF)
- [Arc(弧)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#arc%E5%BC%A7)
- [Ray(射线)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#ray%E5%B0%84%E7%BA%BF)
### 一般特效
- [Circle(圆)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#circle%E5%9C%86)
- [Sphere(球)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#sphere%E7%90%83)
- [Polygon(多边形)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#polygon%E5%A4%9A%E8%BE%B9%E5%BD%A2)
- [Astroid(星形线)](https://github.com/602723113/ParticleLib/wiki/ParticleObject-(%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)#astroid%E6%98%9F%E5%BD%A2%E7%BA%BF)

## 基础特效
### Line(线)
通过给定**两个** Location , ParticleLib 会自动帮你做好画线的操作
```java
Player player = ...;
Location loc1 = player.getLocation();
Location loc2 = player.getEyeLocation();
Line line = new Line(loc1, loc2);
line.show();
// 如果你还想使 line 一直显示, 你可以调用
// line.alwaysShowAsync();
```
![Line.png](https://i.loli.net/2020/11/02/C6SvR1ilBcjwANo.png)

### Arc(弧)
```java
Player player = ...;
Arc arc = new Arc(player.getLocation())
    .setAngle(180D) // 设置弧的角度
    .setRadius(1.5) // 设置弧距离原点的距离
    .setStep(2); // 设置弧上的每个粒子点的间隔
arc.show();

// 当然你不想使用上面的链式来做也可以使用下面的构造器之间构造
// Arc arc = new Arc(player.getLocation(), 180D, 1.5, 2);
```
![Arc.png](https://i.loli.net/2020/11/02/NuFptKA6UskdJPf.png)

### Ray(射线)
射线最初的设计为, 用给定的原点与方向即可构筑出一条射线, 而现可以使用射线捕获所击中的实体  
若只需要显示射线可以使用下方的代码
```java
Location launchLocation = player.getEyeLocation().add(player.getLocation().getDirection().multiply(1.2));
Ray ray = new Ray(launchLocation, player.getLocation().getDirection(), 10, 0.02);
ray.show();
```
若需要给射线所击中的实体进行处理，可以对其增加StopType与处理器
```java
Player player = ...;
Location launchLocation = player.getEyeLocation().add(player.getLocation().getDirection().multiply(1.2));
Ray ray = new Ray(launchLocation, player.getLocation().getDirection(), 10, 0.02);
ray.setStopType(Ray.RayStopType.HIT_ENTITY)
        .setHitEntityConsumer(entity -> {
            entity.setCustomName("§a芜湖!");
            entity.setCustomNameVisible(true);
        })
        .setEntityFilter(entity -> entity.getName().equalsIgnoreCase(player.getName()));
ray.show();

// 当然你不想使用上面的链式来做也可以使用下面的构造器直接构造
Ray ray = new Ray(launchLocation, player.getLocation().getDirection(), 10, 0.02, 0.5D, Ray.RayStopType.HIT_ENTITY, entity -> {
    entity.setCustomName("§a芜湖!");
    entity.setCustomNameVisible(true);
}, entity -> entity.getName().equalsIgnoreCase(player.getName()));
```
其中, 上方的 ```0.5D``` 则是 **检测实体时获取周围实体的范围**
具体内容可看到**[具体代码](https://github.com/602723113/ParticleLib/blob/master/src/top/zoyn/particlelib/pobject/Ray.java#L62)**
![Ray.png](https://i.loli.net/2021/04/09/UNTKhRG6t48DxB5.png)

## 一般特效
### Circle(圆)
如果在一开始你只指定了圆的圆点, 那 ParticleLib 就会从全部默认的参数来进行显示
默认参数为: 半径为 1, 粒子点间隔为 1
```java
Player player = ...;
Circle circle = new Circle(player.getLocation());
circle.alwaysShowAsync();

// 当然你也可以和下面一样的方式来设置参数, 或者直接在构造器里直接指定
// circle.setRadius(5D)
//       .setOrigin(player.getLocation().add(1, 0, 0));
```
![Circle.png](https://i.loli.net/2020/11/02/itl7pQ2hMNuLVTI.png)

### Sphere(球)
该球利用的斐波那契算法来生成一个较为致密的球, 而不是以经纬的方式来生成
算法为: https://stackoverflow.com/questions/9600801/evenly-distributing-n-points-on-a-sphere/26127012#26127012
```java
Sphere sphere = new Sphere(player.getLocation());
sphere.alwaysShowAsync();

// 你可以通过下面的几种方式来设置参数

sphere.setRadius(5) // 设置球的半径
      .setOrigin(player.getLocation()) // 设置球的原点
      .setSample(100); // 设置球的采样点个数
```
![Sphere.png](https://i.loli.net/2020/11/02/uaWmdFpIcvogl4O.png)

### Polygon(多边形)
直接上代码吧
```java
Polygon polygon = new Polygon(3, player.getLocation());
polygon.setParticle(Particle.FLAME);
polygon.setStep(0.5);
polygon.alwaysShowAsync();
```
如果你想中途更改多边形的边数也可以直接调用下方的方法
```java
polygon.setSide(4);
```
![Polygon.png](https://i.loli.net/2021/04/09/O7Pkj3m6IvEMeuF.png)
![Polygon2.png](https://i.loli.net/2021/04/09/MlFB9GnJKa31jXL.png)

### Astroid(星形线)
这个是我觉得比较好看的一个特效
```java
Astroid astroid = new Astroid(player.getLocation());
astroid.setParticle(Particle.FIREWORKS_SPARK);
astroid.show();

// 默认的半径长为1, 可以通过调用下面的方法或使用构造器来更改半径长
Astroid astroid = new Astroid(3, player.getLocation());
// 或
astroid.setRadius(3D);
```
![Astroid.png](https://i.loli.net/2021/04/09/mG7BWILirg1UTsD.png)