<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [GitHub Desktop の環境設定](#github-desktop-の環境設定)
		- [前提条件(おことわり)](#前提条件おことわり)
	- [GitHubアカウントの登録](#githubアカウントの登録)
	- [GitHub Desktop のインストール](#github-desktop-のインストール)
	- [GiganticMinecraft/Gigantic リポジトリのクローン作成](#giganticminecraftgigantic-リポジトリのクローン作成)

<!-- /TOC -->
# GitHub Desktop の環境設定
このページではGitHubでリポジトリ管理を行う、GitHub Desktopのインストールと、Giganticリポジトリのクローン作成について説明します。
***
### 前提条件(おことわり)
このページ内で説明しているリポジトリのクローン先ですが、【**C:\GitHub\GiganticMinecraft\Gigantic**】を想定して説明しています。ローカルPC環境でのソースコードを保存する場所になりますので、別のフォルダを指定しても問題ありません。
***
## GitHubアカウントの登録
※既にGitHubアカウントを保持している場合は、アカウントの登録は必要ありません。

1. GitHubアカウントを保持していない場合は、<u>**[こちら](https://github.co.jp/)**</u>のウェブサイトから、アカウントを登録して下さい。
***
## GitHub Desktop のインストール
1. <u>**[こちら](https://desktop.github.com/)**</u>のウェブサイトより、サイト上部に表示される、**Download for Windows (64bit)** をクリックして、インストーラーをダウンロードして下さい。  
![ダウンロードサイト](../wiki/images/GitHubDesktop_01.png)

1. ダウンロードしたファイル(**GitHubDesktopSetup.exe**)を実行し、インストーラーを起動して下さい。

1. [Sign in to GitHub] をクリックして下さい。
![Sign in to GitHub](../wiki/images/GitHubDesktop_02.png)

1. 登録したGitHubアカウントのメールアドレス(またはユーザ名)、パスワードを入力し、[Sign in] ボタンをクリックして下さい。
![ログイン](../wiki/images/GitHubDesktop_03.png)

1. 内容を確認し、[Continue] ボタンをクリックして下さい。
![Continue](../wiki/images/GitHubDesktop_04.png)

1. [Finish] ボタンをクリックして下さい。
![Finish](../wiki/images/GitHubDesktop_05.png)

1. 画面に Let's get started! と表示されていれば、GitHub Desktop のインストールは終わりです。次の説明に進んで下さい。
![Let's get started!](../wiki/images/GitHubDesktop_06.png)
***
## GiganticMinecraft/Gigantic リポジトリのクローン作成
1.  [Clone a repository from the Internet...] をクリックし、以下の内容を入力後、[Clone] ボタンをクリックして下さい。  
    * `Repository URL →【https://github.com/GiganticMinecraft/Gigantic.git】`
    * `Local path     →【C:\GitHub\GiganticMinecraft\Gigantic】`  

    ※カッコ【】は入力不要です。Local pathは上の例ではC:\GitHub\...を指定していますが、別のフォルダに変更しても構いません。
    ![Clone a repository](../wiki/images/GitHubDesktop_09.png)

1. エクスプローラを開いて、【**C:\GitHub\GiganticMinecraft\Gigantic**】にファイルが作成されている事を確認して下さい。
![Clone a repository](../wiki/images/GitHubDesktop_10.png)
