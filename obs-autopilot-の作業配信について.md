obs-autopilot はホットキーやウィンドウの開閉でOBSの操作を可能にする Windows 向け配信支援ツールです。

本記事ではその制作にあたって何を作っているのか、どのようなフローで作るのか、なぜ配信するのかを説明します。

# 制作物の概要

私は Overwatch 2 や Splatoon 3 の配信をしているのですが、

- 勝敗数の管理がめんどう
- テロップ(「休憩中！」とか)の出し分けがめんどう
- ブラウザを一時的に出して話したいときにボタンを押すのがめんどう

といった課題を感じています。
現状こうした課題は OBS 単体で解決することはできません。

そこで、

- ホットキーで勝敗数管理を行う
- ウィンドウの開閉でソースの出し分けをする

といった、OBS本体にはない入力・操作の語彙を外部アプリケーションで実現することで課題を解決することにしました。
obs-autopilot の意義はここにあります。

## 主な機能

現状は個人的な用途のみを想定して、以下のような機能を考えています。

- ホットキーで勝敗数管理を行う
- ホットキーでソースの出し分けをする
- ウィンドウの開閉でソースの出し分けをする

# 配信について

## 目的

obs-autopilot の制作中は [Twitch](https://www.twitch.tv/usagiga) で作業風景を配信しています。

この配信は以下のような人むけに配信しています。

- 作業配信がみたい人
- プログラミングってどんなかんじ？というのをわかりたい人
- C# (.NET Framework) での開発はどんなかんじ？というのをわかりたい人
- JetBrains Rider / WSL を使った Windows での開発はどんなかんじ？というのをわかりたい人
- 通りすがりのマサカリを投げてくださる人

## スケジュール

予定です。

- [x] 概要説明
- [x] PoC
    - [obsproject/obs-websocket](https://github.com/obsproject/obs-websocket) でできることや [BarRaider/obs-websocket-dotnet](https://github.com/BarRaider/obs-websocket-dotnet) の動作検証
    - ここでの成果物は [こちら](https://github.com/usagiga/obs-dotnet-websocket-playground)
- [ ] デザインカンプの作成
- [ ] アーキテクチャ設計
- [ ] CI/CD パイプラインの構築
- [ ] バックエンドの実装・テスト
    - [ ] Domain Model Layer
    - [ ] Infrastructure Layer
    - [ ] Business Logic Layer
    - [ ] Application Layer
- [ ] フロントエンド(View / View Model)の実装
    - [ ] 画面1
    - [ ] 画面2
    - ...
- [ ] つなぎこみ・エントリポイントの実装
- [ ] 自動リリース(できそうなら)
- [ ] v1.0.0 リリース

# 関連情報

## レポジトリ

- https://github.com/usagiga/obs-autopilot
- PoC https://github.com/usagiga/obs-dotnet-websocket-playground
- Figma https://www.figma.com/file/XpSZEZ8FXMk8TqDaWxTslA/obs-autopilot?type=design&node-id=0%3A1&t=sOD2eABjORo0oHbd-1

## 使うライブラリ、要素技術について

- https://github.com/obsproject/obs-websocket
    - https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md
- https://github.com/BarRaider/obs-websocket-dotnet
- https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners

## 開発環境

- Windows 11
- .NET Framework 4.8.1
- [JetBrains Rider](https://www.jetbrains.com/rider/)
- Ubuntu 22.04 on WSL
    - git の操作用
    - [usagiga/dotfiles](https://github.com/usagiga/dotfiles)
