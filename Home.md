Welcome to the Ched wiki!

## はじめに
Chedは、某スライドしてヘドバンする音ゲーの譜面エディタです。  
最終的には[Seaurchin](https://seaurchin.kb10uy.org)のようなプレイ可能な環境に対応したデータエクスポートが必要になります。  

不明な点や不具合などについては[Issues](https://github.com/paralleltree/Ched/issues)または[@paralleltree](https://twitter.com/paralleltree)までお願いします。  

## 目次
  * [[使い方|HowToUse]]
  * [[組み込みプラグイン|BuiltInPlugins]]
  * [[プラグイン|Plugin]]
  * [[FAQ|FAQ]]

## 言語パック
Chedでは開発環境で作成したリソースファイルからサテライトアセンブリ(`Ched.resources.dll`)をビルドすることで多言語対応が可能です。  
言語リソースは`Ched\Localization`内の`*.<ロケール名>.resx`ファイルで定義されます。

ビルド後、サテライトアセンブリは出力先ディレクトリ内のロケール名のディレクトリに生成され、起動時の言語設定に応じて適用されます。

### 公開されている言語パック

  * [中国語](https://github.com/kami-poi/Ched/releases/tag/v3.1.0.0t)

## エラーに遭遇したら
エラーが発生し、アプリケーションが終了した場合、実行フォルダにある`exception.json`に詳細情報が記録されます。  
エラーが発生した時刻にこのファイルが作成されていた場合、原因調査のためにこれをファイル共有サービスやDiscordなどで送ってもらえると助かります。  

Also available in: [[English|Home-EN]]
