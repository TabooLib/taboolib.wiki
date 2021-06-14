# 前言
这个模块基本是我(Zoyn)在维护, 所以我就来写写这个粒子库里面都有些啥吧

- [ParticleObject(粒子特效对象)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#particleobject%E7%B2%92%E5%AD%90%E7%89%B9%E6%95%88%E5%AF%B9%E8%B1%A1)
- [Projector(投影器)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#projector%E6%8A%95%E5%BD%B1%E5%99%A8)
- [Coordinate(坐标器)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#coordinate%E5%9D%90%E6%A0%87%E5%99%A8)
- [EquationRenderer(函数渲染器)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#equationrenderer%E5%87%BD%E6%95%B0%E6%B8%B2%E6%9F%93%E5%99%A8)
- [BezierCurve(贝塞尔曲线)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#beziercurve%E8%B4%9D%E5%A1%9E%E5%B0%94%E6%9B%B2%E7%BA%BF)
- [Matrix(矩阵)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#matrix%E7%9F%A9%E9%98%B5)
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
- [Line(线)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#line%E7%BA%BF)
- [Arc(弧)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#line%E7%BA%BF)
- [Ray(射线)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#line%E7%BA%BF)
### 一般特效
- [Circle(圆)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#circle%E5%9C%86)
- [Sphere(球)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#sphere%E7%90%83)
- [Polygon(多边形)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#polygon%E5%A4%9A%E8%BE%B9%E5%BD%A2)
- [Astroid(星形线)](https://github.com/TabooLib/TabooLib/wiki/EffectModule(%E7%89%B9%E6%95%88%E6%A8%A1%E5%9D%97)#astroid%E6%98%9F%E5%BD%A2%E7%BA%BF)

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

# Projector(投影器)
## 关于投影器
投影器算法由 @Bryan33 所提供，所谓投影器则是向量的投影，通过投影器，我们可以将原本2D或3D的图形，利用投影器投射至你所给定的向量的朝向上
## 如何使用
投影器目前有两种，TwoDProjector和ThreeDProjector, TwoDProjector则是只会投影2D的图像，如果你原本要投影一个3D的图形, 那么则只会投射一个2D的平面，ThreeDProjector则是会投影出3D的图形出来，具体使用方法可以翻阅代码
## 一些例子
### 在玩家脸上画圆(TwoDProjector)
```java
Vector vector = player.getLocation().getDirection();
Location location = player.getLocation();
World world = location.getWorld();
BiFunction<Double, Double, Location> method = TwoDProjector.create2DProjector(location, vector);
Bukkit.getScheduler().runTaskTimer(this, () -> {
    for (int i = 0; i < 360; i++) {
        double rad = Math.toRadians(i);
        double x = Math.cos(rad);
        double z = Math.sin(rad);
        // 通过投影器开始转换坐标
        Location loc = method.apply(x, z);
        world.spawnParticle(Particle.VILLAGER_HAPPY, loc, 1, 0, 0, 0, 0);
    }
}, 0L, 10L);
```
具体效果：  
![2dprojector.png](https://i.loli.net/2021/06/14/klSxP49OdJqh2is.png)
### 发射螺旋(ThreeDProjector)
```java
Vector vector = player.getLocation().getDirection();
Location location = player.getLocation();
World world = location.getWorld();
ThreeDProjector projector = new ThreeDProjector(location, vector);
Bukkit.getScheduler().runTaskTimer(this, () -> {
    double y = 0;
    for (int i = 0; i < 8 * 360; i += 20) {
        double rad = Math.toRadians(i);
        double x = Math.cos(rad);
        y += 0.1;
        double z = Math.sin(rad);
        // 通过投影器开始转换坐标
        Location loc = projector.apply(x, y, z);
        world.spawnParticle(Particle.VILLAGER_HAPPY, loc, 1, 0, 0, 0, 0);
    }
}, 0L, 10L);
```
具体效果：  
![3dprojector.png](https://i.loli.net/2021/06/14/yYg2AedTUKZVpRB.png)

# Coordinate(坐标器)
// TODO

# EquationRenderer(函数渲染器)
## 如何使用
函数渲染器是特效模块里的一个可用于教学的功能，主要是用于渲染出函数的图像，详情内容可以看下方的例子代码
## 一些例子
### 一个抛物线
渲染一个 ```f(x) = x²``` 的函数
```java
GeneralEquationRenderer renderer = new GeneralEquationRenderer(player.getLocation(), x -> {
    return Math.pow(x, 2);
});
renderer.alwaysShowAsync();
```
## 参数方程渲染器
参数方程主要是利用第三个变量t来同时表示x和y  
看到下面的例子主要是这个渲染这个函数  
```
{ x = 2*(cost)³
{ y = 2*(sint)³
```
t的范围都可以在构造器中自行设定，详情可以翻代码  
```java
ParametricEquationRenderer renderer = new ParametricEquationRenderer(player.getLocation(), t -> 2 * Math.pow(Math.cos(t), 3), t -> 2 * Math.pow(Math.sin(t), 3));
renderer.alwaysShowAsync();
```
### 利用参数方程渲染器来绘制圆
```java
ParametricEquationRenderer renderer = new ParametricEquationRenderer(player.getLocation(), Math::cos, Math::sin);
renderer.setDt(30);
renderer.alwaysShowAsync();
```
上面的公式在数学上其实就是
```
{ x = cost
{ y = sint
```
上方的setDt, 则是设置 t每次增加的量即增量, 回到这道题来说则是角度数(angle)

## 极坐标方程渲染器
就直接用就好了,原理就是通过给定的 θ 来计算 ρ  
之后再还原回x和y就行
```java
PolarEquationRenderer renderer1 = new PolarEquationRenderer(player.getLocation(), theta -> {
    return 1.5 * Math.sin(2 * theta);
});
renderer1.alwaysShowAsync();
```
# BezierCurve(贝塞尔曲线)
贝塞尔曲线是一个可以只用 3个点 或 4个点以上, 就可以描绘出一个美丽的曲线的工具  
目前暂时仅提供 3个点 和 4个点 的贝塞尔曲线构造

## 二阶贝塞尔曲线
提供 3 个点, 即可生成一条较为平滑的曲线
```java
Location p0 = player.getLocation();
Location p1 = player.getEyeLocation();
Location p2 = player.getLocation().add(2, 0, 0);
TwoRankBezierCurve twoRank = new TwoRankBezierCurve(p0, p1, p2);
twoRank.alwaysShowAsync();
```
![TwoRankBezier.png](https://i.loli.net/2020/11/02/gwXroM3PTG1WK5p.png)

## 三阶贝塞尔曲线
提供 4 个点, 即生成一条较为平滑的曲线
```java
Location p0 = player.getLocation();
Location p1 = player.getLocation().add(0, 3, 0);
Location p2 = player.getLocation().add(3, 0, 0);
Location p3 = p2.clone().add(2, 5, 0);
ThreeRankBezierCurve threeRank = new ThreeRankBezierCurve(p0, p1, p2, p3);
threeRank.alwaysShowAsync();
```
![ThreeRankBezier.png](https://i.loli.net/2020/11/02/d5gBwLJzlsPyAe6.png)
# Matrix(矩阵)
## 基本概念
// TODO
## 基本使用
// TODO
## 制作你的矩阵
// TODO
