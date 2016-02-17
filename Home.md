HLSInlinePlayer.js は、iPhone Safari で動画をインラインで再生可能にするライブラリです。

iPhone の Safari には、動画をインライン再生できない(必ずフルスクリーン再生になってしまう)
という機能制限が存在します(iPad は可能です)。
この制限があるため、動画を再生しながら何かをする(チャット/通知/etc...) WebApp は実装が不可能な状態です。

HLSInlinePlayer.js はこの制限をなくし、
HLS(Http Live Streaming)を、自由な位置とサイズでオーバーレイ表示するための実装を提供します。
