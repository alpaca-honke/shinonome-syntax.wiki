Linux、macOS、UNIX、BSDなどPOSIX準拠OSでの使い方です。  
# インストール  

従来の方法でダウンロードやCloneをしてください。↓

- gitがインストールされている端末  
ターミナルなどコマンドを実行できる環境で、任意の場所で```git clone https://github.com/alpaca-honke/shinonome-syntax.git```を実行してください。  
- その他の端末  
[https://github.com/alpaca-honke/shinonome-syntax(トップページ)](https://github.com/alpaca-honke/shinonome-syntax)の左上、緑の"<>Code"ボタンを押して、"Download ZIP"をDL、任意の場所に展開してください。  


**インストール用シェルスクリプトを実行すると、PATHの通った場所にコピーされ、端末内のどこからでも実行できるようになります。（なんのために）↓**  
- Linux/MacOS/その他UNIX互換OS  
POSIX準拠シェルがインストールされていることを確認して、  
```ash:
sudo chmod 755 install-sh.sh #755の値は、実行権限が付与されればなんでもOK
./install-sh.sh
```
を、ダウンロード/cloneしたディレクトリ内で実行してください。  
※```/usr/local/bin```が存在しない場合、インストールされません。  
アンインストールは```uninstall.sh```の実行または```/usr/local/bin```内の該当スクリプトを削除で可能です。  

# 実行 
## shino-syn（シェルスクリプト）  
1. ファイル```shino-syn```に実行権限を付与する。（一回目のみ）（install-sh.shを実行してインストールした場合は不要）  
ここでは例として755で実行権限を付与します。  
```sh:
sudo chmod 755 shino-syn
```
2. ```./shino-syn [文字列]```(PATHが通っていない場合)もしくは```shino-syn [文字列]```(PATHが通っている場合)で実行する。  

## shino-syn.ps1(PowerShell)  
※PowerShell未インストールの場合、[ここ](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell?view=powershell-7.3)などを参考にインストールしてから```pwsh```コマンドでPowerShellを開いてから実行してください。  
### PowerShellから実行する場合
1. shino-syn.ps1が存在するディレクトリで```.\shino-syn.ps1 [文字列]```で実行する。  

### その他のシェル(PowerShellでも可)から実行する場合  
1. ファイル```shino-syn.ps1```に実行権限を付与する。（一回目のみ）（install-ps1.shを実行してインストールした場合は不要）  
ここでは例として755で実行権限を付与します。  
```sh:
sudo chmod 755 shino-syn.ps1
```
2. ```./shino-syn.ps1 [文字列]```(PATHが通っていない場合)もしくは```shino-syn.ps1 [文字列]```(PATHが通っている場合)で実行する。  
