l2d层因为nexon的奇妙逻辑, 需要针对每个角色特殊适配. 本文档阐述l2d层的适配具体角色l2d的要点.
# 适配点
## 动画可能不带有语音信息
目前l2d层通过spine event控制人物语音的执行, 但l2d spine可能并不具有语音信息, 目前的解决方案是修改l2d spine, 添加对应的语音信息. 后续可能通过添加配置项直接在通过配置添加.
## l2d spine可能不完善
有些l2d会出现人物图层错误, 目前只能在spine软件中手工修改解决.
## l2d scale可能不正确
配置项解决
## 开场动画
这是主要的适配点, 一般只需要添加fade out的时间点, 但有时会有背景特效与特殊语音的出现. 

特殊语音同样可以通过配置项解决, 但目前并没有获取到对应特殊语音文件名的方式, 可能需要手动进入游戏中录制并上传.

特效的话目前并不确定背景特效是调用了bgEffect还是独立特效, 特效的相关配置项也需要完善.
# 配置项说明
配置定义:
```ts
export type IL2dPlayQue = {
  /**
   * 动画对应spine名
   */
  name: string;
  animation: string;
  /**
   * fade white的时间点, 注意是相对于动画结束的时间点而言, 如2指动画结束2s前
   */
  fadeTime?: number;
  /**
   * 第二个fade white的时间点, 其他同上
   */
  secondFadeTime?: number;
  /**
   * 动画播放的音效信息
   */
  sounds?: {
    /**
     * 文件名(不带后缀), 注意它需要在资源服务器的audio/sound文件并且需要是wav文件
     */
    fileName: string;
    /**
     * 播放时间点, 相对于动画开始而言
     */
    time: number;
    /**
     * 声音大小, 默认为2
     */
    volume?: number;
  }[];
  /** 是否有fade特效 */
  fade?: boolean;
};
export type IL2dConfig = {
  [key: string]: {
    name: string;
    playQue: IL2dPlayQue[];
    spineSettings?: {
      [key: string]: {
        scale?: number; // 对单个 spine 文件进行设置
      };
    };
    /** 包含的其他spine文件, 实际上是请求的路径, 同时作为name在playque中使用 */
    otherSpine?: string[];
  };
};


```
一个典型的配置例子:
```ts
CH0087_home: {
    name: "CH0087_home",
    playQue: [
      {
        name: "CH0087_home",
        animation: "Start_Idle_01",
        fadeTime: 4.8,
        fade: true,
      },
      {
        name: "CH0087_home",
        animation: "Idle_01",
      },
    ],
    spineSettings: {
      CH0087_home: {
        scale: 1.3,
      },
    },
  },
```
一般只需要复制此文件, 并修改其中的`spine name`, `fadeTime`, `scale`即可.

`spine name`可通过如下步骤获取:
- 在播放器库播放l2d对应的具体剧情文件
- 在控制台输入`baStore.l2dSpineUrl`, 获取如`https://yuuka.cdn.diyigemt.com/image/ba-all-data/spine/Shiroko_home/Shiroko_home.skel
`的url, 其中Shiroko_home极为`spine name`

# l2d to do
- [ ] 特效配置项添加
- [ ] secondFadeTime to fade数组, 目前两个fade足够应付全部, 但万一呢
- [ ] 语音配置项,能不修改spine总归是更好的