# はじめに

ここではチームメンバーへ、Android Studioの解説とプロジェクトの進め方を説明していきます。AVDの作成までは各々できているのでその続きから書いていきます。

### ブランチの作成
クローンしたら**必ず**自分のローカルリポジトリで新しいブランチを作成し、そこで作業してください。作業した後はリモートリポジトリへ反映すること。
> git branch new_branch_name

> git push origin new_branch_name

### プロジェクトのクローン後に開くファイル
プロジェクトを開いた時に自動で以下の二つのファイルが開く

app/java/res/layout/activity_main.xml
![image](https://user-images.githubusercontent.com/26346940/98756007-0612c400-240d-11eb-8fc3-86dde2582dd5.png)
app/java/com.xample.partyprrots/MainActivity
![image](https://user-images.githubusercontent.com/26346940/98756014-090db480-240d-11eb-8f57-94e954be4557.png)

## アプリの起動
![image](https://user-images.githubusercontent.com/26346940/98755729-808f1400-240c-11eb-9b97-5e84265b68b3.png)
画像ではPixel4 XLのAVDが選択されている。ここはAVDならなんでもいい。appの左にある金槌のボタンがビルド、AVD名の右にある再生ボタンがビルドして実行するボタン。

## Androidアプリ開発の基本手順
### (1)よく編集するファイルは以下の三つ
1. app/java/res/layoutフォルダのレイアウトXMLファイル
2. javaフォルダの拡張子が.ktのファイル
3. res/valuesのstring.xmlファイル

開発においては、画面構成をXMLに、処理をKotlinクラス(.ktファイル)或いはJavaクラスに記述する。この1.と2.のXMLファイルとKotlinクラスのペアで一つの画面が作られる。この時、XMLファイルをレイアウトファイル、Kotlinクラスのことをアクティビティと呼び、Activityクラスを継承して作る。

アプリを開発していき様々な文字列を表示させる必要が出てくる。アプリ中で使われるこれらの文字列は、XMLファイルやKotilinのソースに直接記述せず、3.のstring.xmlに記述していく。これは別の言語に対応させたい場合に、別言語で記述されたstring.xmlを作成し、所定のフォルダ(日本語ならvalues-ja)に入れておくだけで、Android OSの言語設定に従ってOS側で自動的にstring.xmlを切り替えてくれる仕組みがあるからである。
<img width="1426" alt="スクリーンショット 2020-11-11 11 29 52" src="https://user-images.githubusercontent.com/26346940/98758077-3c524280-2411-11eb-8084-c5401b02e472.png">
プロジェクト作成直後はapp_name、つまりアプリ名しか記述されていない。

### (2)アプリ開発手順のパターン

(1)を踏まえると、Androidアプリの開発手順はある程度パターンができる
1. プロジェクトを作成する。
2. string.xmlに表示文字列を記述する。
3. レイアウトXMLに画面構成を記述する。
4. アクティビティなどの.ktファイルに処理を記述する。
5. アプリを起動して動作確認をする

この手順に従い、2.~5.を繰り返しながらアプリを完成させていく。

# ビューとアクティビティ
## 1,ビューの基礎知識
画面部品を並べてこれらの使い方を解説していく。

![image](https://user-images.githubusercontent.com/26346940/98773685-c52aa780-242c-11eb-84ff-44126db571b8.png)

(参照:Androidアプリ開発の教科書Kotlin対応　著作：斎藤新三)

1-1,ラベルを画面に配置する

(1)画面サンプル用のブランチを作成する。

masterの作業内容に干渉しないように、新しいブランチを作成してください。
> git branch ViewSample

> git checkout ViewSample

(2)strings.xmlに文字列情報を追加する
まず、res/vakues/strings.xmlを以下のように書き換える。
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">画面部品サンプル</string>
    <string name="tv_msg">お名前を入力してください</string>
</resources>
```

(3)レイアウトを編集する

次に、res/layout/activity_main.xmlを編集する。

<img width="230" alt="スクリーンショット 2020-11-18 6 45 23" src="https://user-images.githubusercontent.com/26346940/99454436-c2b6d900-2969-11eb-8851-d7149135665f.png">

activity_main.xmlはxmlファイルなのでテキストでも編集することができる。画面右上の三つのボタンでテキストモード、スプリットモード(テキストモードとデザインモードの半々)、デザインモードを切り替えることができる。

まずテキストモードに切り替えて、以下のように編集する。
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#A1A9BA"
    android:orientation="vertical">

    <TextView
        android:id="@+id/tvLabelInput"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="10dp"
        android:layout_marginTop="5dp"
        android:background="#ffffff"
        android:text="@string/tv_msg"
        android:textSize="25sp" />

</LinearLayout>
```

