# shinonome-synatax  

東雲構文を生成します。
東雲構文のツイート（削除済み？）にぶら下がっていたbatのリポジトリ[Kaizin0mensou/shinonome-syntax](https://github.com/Kaizin0mensou/shinonome-syntax)のフォークです。  
スクリプト記述の練習で作成しました。中身は相当単純です。  

# 使い方の要約  
このREADMEは細かいところまで丁寧に書いたつもりです。初心者には優しいですが、それなりに分かる人からは分かりづらいです。それなりにわかる方はここを読んでください。   

## UNIX系OS  
ダウンロードして実行権限を付与して実行。
install-sh.shでshino-syn(シェルスクリプト)が、install-ps1.shでshino-syn.ps1が```/usr/local/bin```に実行権限付きでコピーされます。  

## Windows  
ダウンロードしてbatを実行。PATHに追加すればどこからでも実行できるよ。（なんのために）  
なお、PowerShellはUNIX環境に最適化されているため、文字コードの問題で文字化けして、実行できなかったです。いつか直します。  