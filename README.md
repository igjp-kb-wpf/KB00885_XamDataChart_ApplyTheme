# XamDataChart にテーマを適用する

XamDataChart に、Infragistics Ultimate UI for WPF が提供するテーマファイル (Office2013) を適用するサンプルです。
インストール先の `Themes` フォルダから、共通のテーマファイルと XamDataChart 用のテーマファイルをプロジェクトの `Themes/Office2013` にコピーし、`App.xaml` の `MergedDictionaries` に `Office2013.xamDataChart.xaml` を登録しています。

詳しい解説は、KB 記事「[XamDataChart にテーマを適用する](https://kb.jp.infragistics.com/?p=885)」を参照してください。

## ポイント

- [App.xaml](XamDataChart_Theme/App.xaml): アプリケーションの `MergedDictionaries` に、XamDataChart 用のテーマファイルを登録しています。
- [Themes/Office2013](XamDataChart_Theme/Themes/Office2013): 共通のテーマファイル (`Office2013.WPF.xaml`、`Office2013.Styles.xaml`、`Office2013.Theme.Colors.xaml`) と、XamDataChart 用のテーマファイル (`Office2013.DataVisualization.xaml`、`Office2013.xamDataChart.xaml`) です。
- [MainWindow.xaml](XamDataChart_Theme/MainWindow.xaml): `CategoryXAxis`、`NumericYAxis`、`ColumnSeries` を持つ `XamDataChart` を宣言しています。データは `Models/SimpleDataCollection.cs` のサンプルデータです。

## 実行方法

Visual Studio でソリューション `XamDataChart_Theme.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.Controls.Charts.XamDataChart.v19.1` など) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
