

### ビルドパスを修正してSQLファイルを含める  
XXX.sqlを参照できるようにする  
kin-dbのJavaビルドパスの  
src/main/resourcesの「除外:**」を削除  

### Eclipse プラグイン Doma Tools のインストール  
Eclipseを起動して`ヘルプ`-`新規ソフトウェアのインストール`を選択  
「インストール」ダイアログが表示されるので、「作業対象」に以下のURLを入力して「追加」ボタンを押下  
`http://dl.bintray.com/domaframework/eclipse/`  

kin-dbプロジェクトのプロパティで`Javaコンパイラー`-`注釈処理`を選択し、以下のように設定  

|項目名|作業手順|
|:----:|:----:|
|プロジェクト固有の設定を可能にする|チェックを入れる|
|注釈処理を使用可能にする|チェックを入れる|
|生成されるソース・ディレクトリ|.apt_generated|
|Generatedtest source directory|.apt_generated_tests|


### DaoのDIに失敗する場合  
Eclipseを起動して`kin-db`-`プロジェクト-プロパティ`-`Javaのコンパイラ`-`注釈処理`  
プロジェクト固有の設定を可能にするにチェック  