HLSInlinePlayer.js は、iPhone Safari で動画をインラインで再生可能にするライブラリです。

iPhone の Safari には、動画をインライン再生できない(必ずフルスクリーン再生になってしまう)
という機能制限が存在します(iPad は可能です)。
この制限があるため、動画を再生しながら何かをする(チャット/通知/etc...) WebApp は実装が不可能な状態です。

HLSInlinePlayer.js はこの制限をなくし、
HLS(Http Live Streaming)を、自由な位置とサイズでオーバーレイ表示するための実装を提供します。

## Browser Support

HLSInlinePlayer.js は iPhone Safari で効果を発揮するライブラリですが、それ以外の環境でも動作します。
(iPhone Safari 以外の環境では、最初からインライン再生可能です)

HLSInlinePlayer.js は WebAudio と Canvas を使用するため、これらが機能する必要があります。

| OS      | Browser   | Support | Note         |
|---------|-----------|---------|--------------|
| Windows | IE 11     | x       | NO WebAudio  |
|         | Edge      | ?       |              |
|         | Chrome    | ?       |              |
|         | Firefox   | ?       |              |
| Mac     | Safari    | ?       |              |
|         | Chrome    | ?       |              |
|         | Firefox   | ?       |              |
| Android | Chrome    | ?       |              |
|         | Firefox   | ?       |              |
| iOS     | Safari    | ?       |              |
|         | Chrome    | ?       |              |
|         | Firefox   | ?       |              |
| iOS     | UIWebView | ?       |              |
|         | WKWebView | ?       |              |

iOS の WebView なら、もっと[簡単な解決方法](http://stackoverflow.com/questions/3699552/html5-inline-video-on-iphone-vs-ipad-browser)があります。

- `webview.allowsInlineMediaPlayback = YES;` to Obj-C / Swift
- `<preference name="AllowInlineMediaPlayback" value="true" />` to config.xml
- `<video width="320" height="480" webkit-playsinline playsinline>`

