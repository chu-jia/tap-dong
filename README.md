# 点一下咚

手机竖屏的互动小游戏：动漫风格的帅哥在健身房等你，点「咚」会壁咚怼脸，胸肌、腹肌、胳膊和脸都能戳、能捏。

在线玩：https://chu-jia.github.io/tap-dong/

纯静态网页，没有构建步骤。本地运行：

```
python3 -m http.server
```

然后打开 http://localhost:8000 。直接双击 index.html 打不开，浏览器会拦住图片和声音的读取。

## 文件

- `index.html`：全部代码，台词在 `L`，每句的录音时间在 `V`，表情在 `EM`
- `voice.mp3`：配音
- `e*.webp`、`faces.json`：表情和中间过渡
- `f*.webp`：脱外套的动作帧
- `kneel.json`：跪下的动作帧
- `bare.webp`、`coat.webp`、`legs.webp`：身体
- `gym.jpg`、`floor.jpg`：背景
