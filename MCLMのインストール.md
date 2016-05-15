# MCLMの使い方
**2016.5.15 Update EV3RT release6-2用に変更しました。**

## EV3RTのインストール

事前にEV3RT release6-2環境が必要です。EV3RTに関してはhttp://dev.toppers.jp/trac_user/ev3pf/wiki/WhatsEV3RT
を参照し、サンプルプログラムを実行できる様にしておいてください。

## BridgePointのインストール
BridgePointは[こちら](https://xtuml.org/download)　からダウンロードできます。
MCLMが対応している現バージョンはBridgePoint Community Edition v5.1です。これより最新版は動作確認ができていません。

##MCLMのインストール

本リポジトリからMCLMを取得してください。

MCLMのレポジトリには以下のものが含まれています。

1. mc3020

 MCLMの生成ルールが入っています。ソースコードベースのモデルコンパイラを利用しています。

2. MCLMProject

 MCLMに使うベースのプロジェクトとして、色センサーを使ったサンプルです。EV3用のBridgeなどが含まれています。

- mc3020のインストールの仕方

　(BridgePointインストールディレクトリ)\eclipse\plugins\org.xtuml.bp.mc.c.source_5.1.0
 の下にmc3020をpullするか、コピーしてきてください。
 また、そのままだとバイナリ版のモデルコンパイラが使われてしまうので、
 (BridgePointインストールディレクトリ)\eclipse\plugins\org.xtuml.bp.mc.c.source_5.1.0\mc3020\bin内にある

　mcmc

　mcmc.exe

 を削除するか、別のディレクトリに退避してください。

- MCLMProjectの使い方
 
1. 作業用workspaceを作成します。推奨する場所はcygwinディレクトリの直下（と、いうよりev3rt-beta6-2-releaseと同じ階層）です。ただし、ev3rtのworkspaceから相対パスで辿れればどこでもいいです。Welcome画面が出るので、左上のcloseで閉じます。
2. Window->Open Perspective->Git Repository Exploringを選択
3. 出てきたWindowからClone a Git repositoryを選択
   repositoryにhttps://github.com/xtuml/modelsjp.gitを設定。
　　ログイン名などをいれます。現状masterのみです。ローカルリポジトリもworkspaceと同じ階層になる様おいたほうがいいです（ここが実際の作業環境となるため）
4. Git Repositoriesウィンドウにmodelsjpのファイルができるので、Working DirectoryからMCLM->MCLMProjectを選択
　　右クリックでImport Projectsを選択し、プロジェクトのimport画面が出たらImport existing projectsにチェックを入れて
　　MCLMProjectを選択し、Nextを選択。次の画面でMCLMProjectにチェックを入れてFinishすればインポートができます。

　　リポジトリへのPushは登録者でないとできません（多分）

- モデルから自動生成の仕方
　
  EclipseのWindowからOpen Perspectiveを選択し、C/C++を選びます。プロジェクトが表示されるので、右クリックしてbuild projectを選択します。Consoleが出てエラーが出ていなければ終了です。

- EV3RTでのコンパイルの仕方
　
 今のところ、EV3RTのコンパイルはBridgePointに統合されていません。EV3RTの標準のやり方で行います。ただし、workspace内にない場所のコードをコンパイルする様にMakefileを変更しています。

　以下の様な作業環境だとすると

    cygwin---ev3rt-beta6-2-release---hrp2-sdk-workspace
           |--MCLMWorkspace--MCLMProject
           |--modelsjp (gitのローカルリポジトリ）

**注意 EV3RT beta6-2そのままだとmakeが通りません。以下の点を修正してください**

hrp2/sdk/workspace/Makefileを以下のようにします。

変更前

`ifeq (,$(wildcard $(mkfile_dir)/$(MKFILENAME)))`

変更後

`ifeq (,$(wildcard $(MKFILE_DIR)/$(MKFILENAME)))`

hrp2/sdk/workspaceディレクトリに移動して

動的実行形式コンパイル

`make app="../../../modelsjp/MCLM/MCLMProject"`

静的実行形式コンパイル

`make img="../../../modelsjp/MCLM/MCLMProject"`


### 注意事項

プロジェクト名は変更しないほうが無難です。変更した場合、.projectなども合わせて変更する必要があります。
（生成時にxtuml_buildで失敗します）





　