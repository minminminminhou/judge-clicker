# 判断连点器 · 火影手游「忍道交锋」自动刷新

一个只在**判定清楚之后才动手**的安卓连点器。用无障碍手势点屏幕，用 MediaProjection 抓一帧判断卡面，**不截图落盘、不录像、不联网**。

## 下载

| 通道 | 地址 |
|---|---|
| GitHub Release（APK 直链） | https://github.com/minminminminhou/judge-clicker/releases/download/v28/judge-clicker-v28.apk |
| 百度网盘（含 APK / 说明 / 源码 / 截图） | https://pan.baidu.com/s/1X-hu9i0mi0Op9J4KFfjIzA?pwd=qmc1 提取码 `qmc1`（永久有效） |

APK 大小 107,077 字节，SHA-256 `595EC980335818C381E1C13D04BDBB1AEE63E0DA1395941E57D7FA2D08812B1E`。

## 它解决什么问题

「忍道交锋」的挑战卡按品质和奖励箱数分档，只有 **S 品质 + 8 箱**值得保留，其余都该刷掉。但 S 卡和普通卡长得像、数字 4 和 8 在小图上极易看错，刷错一次就把 S/8 刷没了。

这个工具的做法是：**所有判定都在点按钮之前完成，任何不确定的情况一律停手保卡。**

## 判定规则

| 读到 | 动作 |
|---|---|
| S + 8 | 立刻停，卡保留 |
| S + 4（两帧确认） | 点刷新 → 弹窗点「确认」→ 继续刷 |
| S 但二次判断不是 S/4 | 停，卡保留，不点任何按钮 |
| A / B 任意箱数 | 点刷新继续刷 |
| A + 8 / B + 8 | 继续刷（只在 S+8 停） |
| 弹窗里箱数不是 4 | 点「取消」保卡，停 |

**绝不点「点击领奖」。**

## 关键实现

- **品质字母**：HSV 色相判定，S ≈ 30°（橙）、A ≈ 270°（紫）、B ≈ 210°（蓝），不受徽章金环旋转、分辨率变化影响；梯度模板只在色相读不出时兜底。
- **奖励箱数 4/8**：白字二值掩膜做归一化互相关，在刷新按钮周围整块区域收集所有 4/8 候选，只取横向离刷新按钮最近的那个，因此单卡、三卡、大小图布局变化都不会读错邻卡。
- **S 二次判断**：读到 S 先不点任何按钮，隔 0.18 秒再抓一帧，两帧都是 S/4 才继续。
- **残影过滤**：点完刷新/确认后等 0.75 秒再读；若读数与刚刷掉那张完全一致，判为翻牌动画残影，跳过重读。
- **抓屏**：MediaProjection + ImageReader，半分辨率（3200 宽 → 1600×720），一帧约 40–110 ms。

## 构建

需要 JDK 17、Android build-tools（aapt2 / d8 / apksigner / zipalign）、platform android-33 的 android.jar。

```bash
export JAVA_HOME=/path/to/jdk-17
bash android/build.sh          # 产出 android/判断连点器.apk
```

脚本会依次执行 aapt2 compile → link → javac（source/target 8）→ d8 → 打包 classes.dex → zipalign → apksigner。`set -eo pipefail`，编译错误会直接中断，不会拿旧 class 打包。

## 安装

Android 7.0+。装好后按提示开启两项权限：

1. **悬浮窗**（显示面板）
2. **无障碍服务**（模拟点击）

再点「开始判断」，选择屏幕共享授权即可。面板可拖动，别压在第三张卡的徽章和奖励数字上。

## 目录

```
android/
├── src/com/doubao/judgeclicker/
│   ├── Core.java            纯算法：NCC 模板匹配、掩膜、连通域、色相分类、弹窗判定、数字候选
│   ├── Detector.java        模板构建
│   ├── TplData.java         内嵌模板数据
│   ├── ClickerService.java  前台服务：抓屏循环 + 判定引擎 + 悬浮面板
│   ├── AutoClickService.java 无障碍手势
│   └── MainActivity.java    权限引导
├── tools/com/doubao/judgeclicker/DesktopTest.java  JVM 离线验证（直接用真实截图跑生产代码）
├── res/
├── AndroidManifest.xml
└── build.sh
```

## 版本

**v28** — 色相优先识别、刷新后等 0.75 秒、残影过滤。

## 声明

个人自用工具，仅为减少重复点击。只在游戏规则允许的范围内操作界面，不修改游戏数据、不注入进程、不读取游戏内存。使用风险自负。
