# shinonome-synatax  

東雲構文を生成します。
東雲構文のツイート（削除済み？）にぶら下がっていたbatのリポジトリ[Kaizin0mensou/shinonome-syntax](https://github.com/Kaizin0mensou/shinonome-syntax)のフォークです。  
スクリプト記述の練習で作成しました。中身は相当単純です。  

# 特徴  

もともとはbatのみで、Windowsでしか実行できなかったものを、シェルスクリプトとPowerShellのスクリプトも追加したことで様々な環境で実行できるようにしました。（必要性が問われる。）  
また、ファイル名をアルファベットにしたことで、できるだけ軽量な環境にしたいときなど、日本語入力が不可能な環境でも実行できるようになりました。（必要性がより問われる。）  

# 各ファイルの説明  

| ファイル名 | 説明 |  
| ---- | ---- |  
| shino-syn | シェルスクリプト(dashで動作確認済) |  
| shino-syn.bat | Windowsバッチファイル |  
| shino-syn.ps1 | PowerShell |  
| shino-syn_ps1.bat | Windowsバッチファイル(内部でPowerShellを実行) |
| install-sh.sh | シェルスクリプトのインストール用 |
| install-ps1.sh | PowerShellスクリプトのインストール用 |
| uninstall.sh | 上記2つでインストールしたもののアンインストール用 |

# 使い方の要約  
このWikiには各OSでのインストール〜実行方法を細かいところまで丁寧に書いたつもりです。初心者には優しいですが、それなりに分かる人からは分かりづらいです。それなりにわかる方はここを読んでください。   

詳細はサイドバーから該当OSのページを見てください。  

## UNIX系OS  
ダウンロードして実行権限を付与して実行。
install-sh.shでshino-syn(シェルスクリプト)が、install-ps1.shでshino-syn.ps1が```/usr/local/bin```に実行権限付きでコピーされます。  

## Windows  
ダウンロードしてbatを実行。PATHに追加すればどこからでも実行できるよ。（なんのために）  
なお、PowerShellはUNIX環境に最適化されているため、文字コードの問題で文字化けして、実行できなかったです。いつか直します。  

# その他  
## 注意事項  
Linux環境で動作確認を行いましたが、確実に動作することは保証しません。自己責任で実行してください。  
Windowsで動作確認を行った際，文字コードの違いで，PowerShellが正常に動作しませんでした．後ほど修正予定です．

もし不具合があった場合、プルリクエストやIssue登録をしていただくか、[Twitter](https://twitter.com/alpaca_honke)に記載の方法でご連絡よろしくおねがいします。  