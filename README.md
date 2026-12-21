<div align="center">

# 007 First Light Simplified Chinese

### 《007：初露锋芒》简体中文翻译修正 Mod

**修正任务指引、挑战条件和对白中的错译，统一菜单与装置用语，补齐中文字幕，共修订 14,576 条简中文本**

<img src="png/cover.png" alt="《007：初露锋芒》简体中文翻译修正 Mod 封面" width="900">

</div>

## Download / 下载

请在 [Releases](https://github.com/intergra/007FirstLight_SimplifiedChinese/releases) 页面的 **Assets** 中下载以下安装包。

```text
007FirstLight_SimplifiedChinese.zip
```

> [!IMPORTANT]
> GitHub 自动生成的 `Source code (zip)` 和 `Source code (tar.gz)` 不包含 Mod 安装文件。

## Overview / 简介

本 Mod 以《007：初露锋芒》的官方简体中文为基础，结合英文原文和任务流程，修正楼层指引、操作提示和挑战条件中的错译。对白字幕则根据人物关系和前后文调整称谓与语气，保留邦德的调侃和双关。

## Main Features / 主要内容

### 菜单、设置与装置

| 游戏中的位置 | 官方简中 | 修正后 |
| --- | --- | --- |
| 主菜单 · Campaign | 活动 | 剧情模式 |
| 存档菜单 | 加载游戏、载入存档文件 | 读取存档 |
| 字幕设置 | 字幕背景透明度 | 字幕背景不透明度 |
| 音频动态范围 · Intimate | 亲密 | 近场 |
| Q 眼镜扫描结果 · Resistant | 抵抗军 | 具有抗性 |
| 好友邀请奖励 | 船员套装 | 机组服 |

- 统一教学、任务和图鉴中的装置名称。Q 眼镜的扫描结果区分“具有抗性”和“免疫”。G2 眼镜的设置说明从“装备装置时隐藏G2眼镜”改为“装备G2眼镜时隐藏其外观”。
- 好友邀请奖励的名称与衣橱保持一致。“绿洲战术服”“荒漠探险家”等外观原本只显示代码，现已补上中文名称和说明。

### 任务指引与挑战条件

- **博物馆晚宴**　英文任务提示按英国习惯把地面层称为 `ground floor`。邦德要去的 `first floor` 对应中文的二楼，任务目标已从“东翼一楼的安保控制室”改为“东翼二楼的监控室”。
- **不速之客 · 顶级安保**　将“在不被发现的情况下穿过监控室”改为“在不被发现的情况下到达监控室”。
- **极地天空 · 第 3 级**　原译让人以为必须等到最后一刻。修正后的提示写明，全程不能受伤，每次按要求将一名敌人击落平台都能重置倒计时。
- **花园派对 · 和平主义者**　两份英文说明的条件不同。通用挑战写的是“全程不伤害任何人”，作战行动写的是“不开一枪”。简中分别保留这两种表述，Mod 不改变挑战判定。

### 战术模拟系统与进度保存

“加倍或死亡”的一轮挑战包含多项任务。为了便于玩家选择变数，修正后的提示写明了各自的生效范围。**增益变数持续整轮挑战，减益变数只在下一项任务中生效。**

任务中途退出会导致本轮挑战失败。保存提示补上了原版漏掉的步骤，提醒玩家**先回到大厅**，再从暂停菜单返回战术模拟系统或主菜单，保留本轮进度。

### 剧情对白与字幕

- 补齐缺失的中文字幕，修正漏译和原意颠倒的对白。原本显示为 `ASSISTANT` 的说话人名称改为“助理”。
- 保留原有的中文字幕分段和显示时间，参照英文字幕补齐缺失的部分。
- 在越南珍珠酒店，邦德的化名统一为“辛金·史迈斯”。礼宾人员迎接他时，字幕保留了那声念错的“圣约翰·史密斯先生”，也保留了邦德带着调侃的纠正——“是辛金·史迈斯，亲爱的”。
- 同一句 “End of the line.”，原版两处都译成了“穷途末路”。修订时结合具体场景，邦德在竞技场的自语译为“最后一站了”，在货梯里的玩笑则译为“终点站到了”。

## Important Notes / 重要说明

- 本 Mod 只修订简体中文文本，沿用游戏内置字体。原版配音、其他语言、游戏规则以及图片和影片中内嵌的文字均保持不变。
- 无需安装 Mod 加载器。如果其他 Mod 也会替换 `Runtime/packagedefinition.txt` 或使用同名补丁文件，请勿直接混装。
- 游戏的最终用户许可协议要求，创建、使用、分发或提供模组须获得明确的书面许可。请在安装或转载前确认相关授权。

## Installation / 安装方法

### 1. 解压 Mod

完全退出游戏，将 `007FirstLight_SimplifiedChinese.zip` 解压到任意位置，打开解压后的文件夹。

![将 Mod 压缩包解压到任意位置](png/step_1.png)

### 2. 将两个文件夹复制到游戏根目录

在 Steam 库中右键《007：初露锋芒》，选择 **“管理” → “浏览本地文件”**，打开游戏根目录 `007 First Light`。

先将原版 `Runtime/packagedefinition.txt` 备份到游戏目录以外的位置，方便卸载时还原。

将下图左侧的 **`licenses` 和 `Runtime` 两个文件夹** 一起复制到右侧的游戏根目录。提示替换 `packagedefinition.txt` 时，选择 **“替换目标中的文件”**。如已有其他 Mod 的 `licenses/LICENSE`，请保留原文件。

![将 licenses 和 Runtime 复制到含有 Retail 和 Runtime 的 007 First Light 游戏根目录](png/step_2.png)

启动游戏，将 **“文本语言”** 设为 **“简体中文”**，并开启 **“字幕”**。无需更改语音语言。安装生效后，主菜单中的“活动”会显示为“剧情模式”。

## Updating / 更新方法

更新 Mod 时，请先按下方步骤卸载，再重新安装。

## Uninstallation / 卸载方法

1. 退出游戏，移除本 Mod 添加的 `Runtime/chunk0patch80.rpkg` 和 `Runtime/chunk1patch80.rpkg`。
2. 恢复原版资源清单。
   - 如果安装 Mod 后游戏没有更新，将安装前备份的 `packagedefinition.txt` 放回 `Runtime` 文件夹。
   - 如果游戏已更新或没有备份，请在 Steam 中选择“属性” → “已安装文件” → “验证游戏文件的完整性”。
3. 确认 `licenses/LICENSE` 属于本 Mod 后再移除，保留其他 Mod 的文件。

## Credits / 制作信息与许可

**作者**　NoWindNoMoon / 此情无关风月

本 Mod 为非官方、非商业的玩家作品。游戏及相关资产归各自权利人所有。

在符合游戏许可协议、平台规则和[权利与使用声明](LICENSE)的前提下，可免费转载完整、未经修改的正式安装包。请保留随包声明，注明原作者、项目名称和[原始项目地址](https://github.com/intergra/007FirstLight_SimplifiedChinese)，并标明“非官方搬运”或“非官方镜像”。

## Support / 赞赏支持

如果这个项目对您有所帮助，欢迎自愿赞赏支持。下载、使用和获取更新均无需赞赏。

<table>
  <tr>
    <td align="center" width="50%">
      <img src="png/donation-alipay.jpg" alt="支付宝赞赏码" width="360"><br>
      <strong>支付宝赞赏</strong>
    </td>
    <td align="center" width="50%">
      <img src="png/donation-wechat.png" alt="微信赞赏码" width="360"><br>
      <strong>微信赞赏</strong>
    </td>
  </tr>
</table>

## Feedback / 反馈

如果您在游玩时发现错译、漏译、字幕显示异常或任务提示有误，欢迎在 [Issues](https://github.com/intergra/007FirstLight_SimplifiedChinese/issues) 中反馈。请尽量附上游戏截图，并注明所在任务、场景或菜单，方便我结合上下文核对。

感谢每一位参与测试和反馈的玩家！
