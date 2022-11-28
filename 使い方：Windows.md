MS-DOS、FreeDOS、Windows9x、WindowsNTなどDOSコマンドを使用できるOSでの使い方です。  
# インストール  

従来の方法でダウンロードやCloneをしてください。↓

- gitがインストールされている端末  
コマンドプロンプトやターミナルなどで、任意の場所で```git clone https://github.com/alpaca-honke/shinonome-syntax.git```を実行してください。  
- その他の端末  
[https://github.com/alpaca-honke/shinonome-syntax(トップページ)](https://github.com/alpaca-honke/shinonome-syntax)の左上、緑の"<>Code"ボタンを押して、"Download ZIP"をDL、任意の場所に展開してください。  

Windows用のインストール用のbatファイルはありません。自分で環境変数Pathに```shino-syn.bat```が存在するフォルダを追加してください。  

**参考：Windowsでの環境変数（ユーザー環境変数）の追加方法**  
コントロールパネル＞システムの詳細設定＞環境変数  
の画面にて、画面上半分「ユーザー環境変数」にPathがあればそれを開く。  なければ「新規(N)」から追加し開く。その後、  
Windows10以降：右側の「新規(N)」をクリックし、該当フォルダのパスを入力。  
Windows8以前：「値」の下に書かれている文字列の末尾に、半角セミコロン(;)で区切って該当パスを追加。 

# 実行  
## shino-syn.bat  
コマンドプロンプトを開き、shino-syn.batが存在するフォルダで、```shino-syn [文字列]```を実行する。  
PATHが通っていればどのフォルダにいても実行可能。  

## shino-syn.ps1  
※PowwerShellはデフォルトではWindows7以降に搭載  
**Windowsで動作確認を行った際，文字コードの違いで，PowerShellが正常に動作しませんでした．後ほど修正予定です**．  
### Powershellから実行する場合  
1. PowerShellを管理者権限で実行  
2. ```Set-Location [パス]```でshino-syn.ps1があるフォルダに移動  
3. ```Set-ExecutionPolicy RemoteSigned```を実行、確認画面が出たらyes  
4. ```.\shino-syn.ps1 [文字列]```で実行  
5. **```Set-ExecutionPolicy Restricted```の実行を忘れない**  
### バッチファイルから実行する場合  
1. コマンドプロンプトを開く  
2. shino-syn.batがあるフォルダで```shino-syn_ps1 [文字列]```を実行  
PATH通っていればどこで実行しても可  
（これやるんならふつうにbatの方実行したほうがいいと思います。）  