実際に行った構築(etrobo)、説明会で聞いた方法(raspai)や資料について共有しておきます。<br>
以下書くのはetroboの環境構築方法です。あくまでエントリークラス対象なので、プライマリーは必ず構築する必要はないとのこと。

# WSL + Ubuntuのインストール
1. PowerShell、またはターミナル(どちらも管理者権限)で以下のコマンドを実行する。<br>
`wsl --update`<br>
実行が終わったら、閉じる。
2. もう一度PowerShell、またはターミナル(どちらも管理者権限)で以下のコマンドを実行する。<br>
`wsl --install`<br>
個人的ですが、ターミナルの方が変な挙動は起こりにくいです。
3. インストールが終わったら再起動する。

# Ubuntuの設定
1. 再起動後、自動的にUbuntuアプリが起動するので待機する。
2. User名の設定、パスワードの設定を行う。<br>
※User名は大文字等使うとエラーが吐かれるので注意
3. password: password updated successfullyが表示されると、Ubuntuの設定は完了<br>
参考記事：https://qiita.com/ayatokura/items/b9fd333dd1f19eca1ed6

# VscodeにWSL連携
1. Vscodeを立ち上げ、拡張機能で「WSL」をインストールする。<br>
※「Remote WSL」は上記の名称に変えているので注意
2. インストール後、左下の「Connect to WSL」、または緑の部分をクリックし、WSLを起動させる。
3. WSLのフォルダは、ネットワークにて「\\wsl$」 で検索しないと出てこないため注意<br><br><br>

# Raspai環境の構築方法について(プライマリークラス必須)
Raspaiの構築方法は以下のリンクと画像参考に<br>
https://github.com/ETrobocon/RasPike/wiki<br>
![Ras1](https://github.com/AK000000000000000000000000/Rob-src/assets/133215169/808c3614-332d-4f03-94fd-8939654e9559)
![Ras2](https://github.com/AK000000000000000000000000/Rob-src/assets/133215169/110aca68-26f0-441d-9353-ac0dc0280c0d)


