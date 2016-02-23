このエントリはライブラリ設計時のデザインノートです。

考えた事、試した事、ダメだった事などが残されています。

# WebAudio の AudioContext.currentTime を用いたイベントキュー設計

WebAudio の ScriptProcessorNode を上手く使うと、
精度が高く安定したコールバックを定期的に発生させる事ができます。

この特性を上手く利用すると、リップシンク(音声と動画の同期処理)の実現が簡単になると考えました。

リップシンクを安定させるには、精度の高いクロックを用いて、定期的に安定動作させる仕組みを構築する必要があります。
この時重要となるのは、最小分解能よりも、環境負荷に左右されず安定して無駄なく動作する方法です。

## リップシンクの実装

重要なポイントは、精度(最小分解能)と、安定性(ブラウザ状態に左右されずに定期的にコールバックを発生させる事が可能かどうか)です。

- 精度
    - 最小分解能
    - setTimeout, setInterval は 4ms〜 です
    - requestAnimationFrame は 16.666ms〜 です (iOS 9 iPhone 5 では約33ms)
    - AudioContext は バッファが 256 frame なら 5ms で、2048 frame なら 46ms です (バッファサイズで可変)

- 安定性
    - 環境負荷に対する安定性(発火タイミングの安定性)について
    - setTimeout はメインスレッドの影響を強く受けます
    - requestAnimationFrame は Vsync(リフレッシュレート)の影響を強く受けます
    - AudioContext#currentTime は別スレッドで動作するためメインスレッドの影響を受けません

| Timer API                | 最小分解能     | 安定性          |
|--------------------------|----------------|-----------------|
| setTimeout               | △ 4 ms〜      | × (負荷依存)   |
| requestAnimationFrame    | ◯ 16 ms〜     | △ (負荷依存)   |
| AudioContext#currentTime | ◎ 5 ms〜      | ◎              |

## WebAudio#currentTime の精度を検証する

WebAudio#currentTime の精度は以下のコードで検証できます。

```js
var bufferSize          = 2048; // WebAudio buffer size (frame size)
var audioContext        = new AudioContext();
var oscillatorNode      = null;
var scriptProcessorNode = audioContext.createScriptProcessor(bufferSize, 1, 1);

// processHandler から定期的に呼ばれる関数です
var tick = function(currentTime) {
    // <code>
    // 定期処理。ts ファイルを先読みして、解析のためのキューに積むなど
    // currentTime には AudioContext が生成されてからの累計時間が格納されています
    // </code>
};

scriptProcessorNode.onaudioprocess = processHandler;
scriptProcessorNode.connect(audioContext.destination);

function processHandler(event) {
    var currentTime   = audioContext.currentTime;             // AudioContext が生成されてからの累計時間です
    var inputBuffer0  = event.inputBuffer.getChannelData(0);  // Float32Array
    var outputBuffer0 = event.outputBuffer.getChannelData(0); // Float32Array

    // <code>
    // イコライザーの実装などはここでも行えます
    // </code>

    outputBuffer0.set(inputBuffer0, 0); // inputBuffer を outputBuffe にコピーします

    tick(currentTime);
}

function play() {
    if (oscillatorNode) { return; } // avoid duplicate instance
    oscillatorNode = audioContext.createOscillator();
    oscillatorNode.type = "sine";
    oscillatorNode.frequency.value = 440; // 440Hz
    oscillatorNode.connect(scriptProcessorNode);
    oscillatorNode.start();
}
```

## 設計の手戻りを避けるために明確にすべきポイント

設計の手戻りを避けるために、事前に明確にすべき点と調査結果のメモ

- performance.now() の特性を調査
    - 単位は? -> ms単位. `ms.us` (ミリ秒.マイクロ秒)
    - 分解能は十分? -> 十分にある
    - tab hidden 状態でタイマーはどうなる? -> 増加する
    - OS suspend/resume でタイマーはどうなる? -> suspendでタイマーが停止し、resumeで再開する

- AudioContext.currentTime の特性を調査
    - 単位は? -> sec単位. `sec.ms` (秒.ミリ秒)
    - 分解能は十分? -> 十分にある
    - tab hidden 状態でタイマーはどうなる? -> Chrome, Safari は増加し、iOS は停止する
    - OS suspend/resume でタイマーはどうなる -> suspendでタイマーが停止し、resumeで再開する

- WebAudio の特性を調査する
    - tab hidden でサウンドはどうなる? -> Chrome, Safari は再生し続ける, iOS は停止する

- performance.now() と AudioContext.currentTime はズレるかどうか -> ズレる
    - tab hidden, suspend/resume でズレていく
    - `performance.now > AudioContext.currentTime` の関係になる
        - audio デバイスがreadyになるまでのスキマ時間が加算されていく感じ

| 項目              | Mac Chrome | iPhone Safari |
|-------------------|------------|---------------|
| 単位              | sec, ms    | sec, ms       |
| ズレ              | ズレない   | ズレない      |
| ズレ(tab hidden)  | ズレない   | ズレる        |
| ズレ(OS suspend)  | ズレる    | ズレる         |


### テストコード


```js
<button onclick="play()">play</button><br />
<button onclick="stop()">stop</button><br />
<input id="a" type="text" value="" /><br />
<input id="b" type="text" value="" /><br />
いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br>
いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br>
いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br>
いぷさむ<br> いぷさむ<br> いぷさむ<br> いぷさむ<br>

<script>
var bufferSize = 2048;
var audioContext = new AudioContext();
var oscillatorNode = null;
var scriptProcessorNode = audioContext.createScriptProcessor(bufferSize, 1, 1);

scriptProcessorNode.onaudioprocess = processHandler;
scriptProcessorNode.connect(audioContext.destination);

function processHandler(event) {
    var currentTime   = audioContext.currentTime;
    var inputBuffer0  = event.inputBuffer.getChannelData(0); // Float32Array
    var outputBuffer0 = event.outputBuffer.getChannelData(0); // Float32Array

    outputBuffer0.set(inputBuffer0, 0); // inputBuffer を outputBuffe にコピーする

    // currentTime に応じたスケジューリング処理をここに記述する
}

function play() {
    if (oscillatorNode) { return; }
    oscillatorNode = audioContext.createOscillator();

    oscillatorNode.type = "sine";
    oscillatorNode.frequency.value = 440; // 440Hz
    oscillatorNode.connect(scriptProcessorNode);
    oscillatorNode.start();
}
</script>
```

##  processHandler のコールバック間隔

44.1kHzのデータを4096フレームで処理しようとすると、processHandler は92.8ms毎にコールバックされる。

```
44.1kHz = 44100 = 1秒に44100フレームのサンプリングレート = 1フレーム辺り 0.00002267573696 秒

0.00002267573696 * 4096フレーム = 0.09287981858816秒
                                =    92.8ms 毎にコールバックする
```

2048フレームで処理しようとすると、processHandler は46.4ms毎にコールバックされる。

```
44.1kHz = 44100 = 1秒に44100フレームのサンプリングレート = 1フレーム辺り 0.00002267573696 秒

0.00002267573696 * 2048フレーム = 0.04643990929705216秒
                                =    46.4ms 毎にコールバックする
```

これらは計算上の値で、2048フレームの実測値は以下のようになる。

- 計算上は 44.1kHz x 2048フレーム = 0.04643990929408 毎にコールバックする
- iPhone 6s の実測値だと 44.1kHzの 2048フレームで平均 0.04643990929705211 (46.4ms)
- iPhone 5  の実測値だと 44.1kHzの 2048フレームで平均 0.04643990929705211 (46.4ms)
- iPhone 5  の実測値だと 44.1kHzの 256フレームで平均  0.005804988662131527 (5.8ms)
- MBP Chrome 48 の実測値だと 44.1kHzの 2048フレームで平均 0.04643990929705211 (46.4ms)
- MBP Chrome 48 の実測値だと 44.1kHzの 16384フレームで平均 0.3715192743764173 (371.5ms)
```

