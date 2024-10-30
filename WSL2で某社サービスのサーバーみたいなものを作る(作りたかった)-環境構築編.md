# 環境構築手順書
コマンドラインが多いため、以下のように表示を行う
* PS: Windows PowerShell(管理者権限)
* bash: AlmaLinuxターミナル
* Vim: bashから起動したVimエディタ

## WSL有効化
1. WSLのインストールを実行(PS)
```
wsl --install
```

## AlmaLinuxインストール & セットアップ
1. [Windows Store](https://www.microsoft.com/store/productId/9P5RWLM70SN9?ocid=pdpshare)からAlmaLinux OSをインストール
2. スタートボタンから"AlmaLinux OS 9"を起動し、ユーザーアカウントの登録を行う

## WSLにAlmaLinuxを追加
1. WSLデフォルトバージョンをWSL2にする(PS)
```
wsl --set-default-version 2
```
2. AlmaLinuxをWSL2モードで登録(設定)(PS)
```
wsl --set-version AlmaLinux-9 2
```

## Ubuntuの息の根を止める
1. ステータスを確認する(PS)
```
wsl -l -v
```
出力結果が以下のようになっていることを確認
```
PS C:\Users\user> wsl -l -v
  NAME           STATE           VERSION
  Ubuntu         Stopped         2
* AlmaLinux-9    Running         2
PS C:\Users\user>
```
2. WSLの停止を行う(PS)
```
wsl --shutdown
```
3. 再度、ステータスを確認する(PS)
```
wsl -l -v
```
全てのディストリビューションが `Stopped` となっていることを確認する
```
PS C:\Users\user> wsl -l -v
  NAME           STATE           VERSION
  Ubuntu         Stopped         2
* AlmaLinux-9    Stopped         2
PS C:\Users\user>
```
4. Ubuntuの登録を解除する
```
wsl --unregister ubuntu
```
出力結果が以下のようになっていることを確認
```
PS C:\Users\user> wsl --unregister ubuntu
登録解除。
この操作を正しく終了しました。
PS C:\Users\user>
```
5. 再々度、ステータスを確認する(PS)
```
wsl -l -v
```
出力結果にUbuntuが存在しないことを確認
```
PS C:\Users\user> wsl -l -v
  NAME           STATE           VERSION
* AlmaLinux-9    Stopped         2
PS C:\Users\user>
```
6. Ubuntuを設定やスタートメニューからアンインストールする

## Apacheインストール&構築
1. Apacheのインストールを行う(bash)
```
sudo dnf install httpd -y
```
2. Apacheを起動し、自動起動設定を行う(bash)
```
sudo systemctl start httpd
sudo systemctl enable httpd
```
3. WSL側のIPアドレスを確認する
```
ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d/ -f1
```
出力結果が以下のようになっていることを確認
```
[user@WINDOWS ~]$ ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d/ -f1
172.0.0.0
[user@WINDOWS ~]$
```
4. Windows側で利用できるようポートフォワード設定を実施する(PS)  
末尾のIPアドレスは3.で確認したIPアドレスを入力する
```
netsh interface portproxy add v4tov4 listenport=80 listenaddress=0.0.0.0 connectport=80 connectaddress=127.0.0.0
```
5. Windows側ブラウザで[localhost](http://localhost)にアクセスし、It Works!ページが開けることを確認

***

ここからはしたい人がすればいい操作。。。  
1. mod_userdirモジュールの有効化を行う(bash)
```
sudo vim /etc/httpd/conf/httpd.conf
```
2. `LoadModule userdir_module modules/mod_userdir.so`を追記 or コメントアウトする(Vim)
3. userdir.confを編集する(bash)
```
sudo vim /etc/httpd/conf.d/userdir.conf
```
4. `UserDir Disabled`をコメント(Vim)
5. `UserDir public_html`を追記 or コメントアウトする(Vim)
6. ディレクトリ設定を追加する(Vim)
```
<Directory "/home/*/public_html">
    AllowOverride FileInfo AuthConfig Limit Indexes
    Options MultiViews Indexes SymLinksIfOwnerMatch IncludesNoExec
    Require all granted
</Directory>
```
7. /home/user/public_html を作成, パーミッション設定を行う(bash)
```
sudo chown -R user:user /home/user/public_html
sudo chmod 755 /home/user
sudo chmod 755 /home/user/public_html
```
8. Apacheサービスの再起動を行う(bash)
```
sudo systemctl restart httpd
```
9. /home/user/public_html内にHTMLファイルを配置し、動作確認を実施する  
アクセスするには今回の例ではURLは以下の形  
http://localhost/~user/  
userは自分のユーザー名を置換しておく

## PHPインストール
1. PHPのインストールを実施する(bash)
```
sudo dnf -y install php
```
2. PHPのバージョンを確認する(bash)
```
php -v
```
3. Apacheのドキュメントディレクトリに適当なPHPファイルを配置する  
内容は以下
```
<?php
    phpinfo();
?>
```
4. 配置したPHPファイルへアクセスし、正常にPHPの情報が表示されることを確認する

## Node.js&npmインストール
1. Node.jsとnpmのインストールを行う(bash)
```
sudo dnf install -y epel-release
sudo dnf install -y nodejs npm
```
2. Node.jsとnpmのバージョンを確認する(bash)
```
node -v
npm -v
```

## Composerインストール
1. PHP関連パッケージのインストールを行う(bash)
```
sudo dnf install -y php-cli php-zip wget unzip
```
2. Composerのインストールを行う(bash)
```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
rm -f composer-setup.php
```
3. Composerのバージョンを確認する(bash)
```
composer -v
```

## PostgreSQLインストール&構築
1. PostgreSQLのインストールを行う(bash)
```
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf -qy module disable postgresql
sudo dnf install -y postgresql14 postgresql14-server postgresql14-contrib
```
2. DBの初期化を行う(bash)
```
sudo /usr/pgsql-14/bin/postgresql-14-setup initdb
```
3. PostgreSQLを起動し、自動起動設定を行う(bash)
```
sudo systemctl start postgresql-14
sudo systemctl enable postgresql-14
```
4. PostgreSQLにログインを行う(bash)
```
sudo -u postgres psql
```
5. postgresのパスワードを変更する(psql)
```
ALTER USER postgres PASSWORD '******';
```
6. 外部接続を許可するためpostgresql.confの編集を行う(bash)
```
sudo nano /var/lib/pgsql/14/data/postgresql.conf
```
7. 起動したVimでlisten_addressesを以下に変更する(Vim)
```
listen_addresses = '*'
```
7. 外部接続を許可するためpg_hba.confの編集を行う(bash)
```
sudo nano /var/lib/pgsql/14/data/pg_hba.conf
```
8. 起動したVimで以下をファイル末尾に追記する(Vim)
```
host    all             all             0.0.0.0/0               md5
```
9. ここまで完了したらPostgreSQLサービスを再起動する(bash)
```
sudo systemctl restart postgresql-14
```

***

ここからはしたい人がすればいい操作。。。  
1. WindowsからWSL上のPostgreSQLへアクセスを可能とするため、ポートフォワードを行う(PS)
```
netsh interface portproxy add v4tov4 listenport=5432 listenaddress=0.0.0.0 connectport=5432 connectaddress=127.0.0.0
```
IPアドレスは"Apacheインストール&構築"の4.で確認しておくこと  

2. Windowsのファイアウォール設定を行う(ブロックされた場合など)

## Sambaインストール&設定
Windowsのアプリから直接WSL内のファイル編集したいときに便利。
1. Sambaのインストールを行う(bash)
```
sudo dnf install samba samba-common samba-client -y
```
2. 設定ファイルを開く(bash)
```
sudo Vim /etc/samba/smb.conf
```
3. アカウントやディレクトリの設定を末尾に追記する(Vim)
```
[SambaUserName]
path = /home/user
read only = no
browsable = yes
guest ok = yes
```
`SambaUserName`は適当なユーザー名を指定しておく  
pathの`user`はAlmaLinuxのユーザー名となる

4. Sambaのユーザー設定を行う(bash)
```
sudo smbpasswd -a <WSLのユーザー名>
```
WSLのユーザー名を確認するにはbashで`whoami`を実行すれば参照可能

5. Windowsのエクスプローラーでネットワークドライブの割り当てを実行  
フォルダーには"\\(WSL IPアドレス)\(`SambaUserName`)"を設定する  
その後、資格情報を確認されるため、4. で設定したユーザー名とパスワードを入力すれば完了