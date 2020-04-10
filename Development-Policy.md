# 正式版のリリース手順
* DESCRIPTIONのバージョン番号を変更 & devtools::check() & commit to dev
* 関連するREADMEの編集（frasyr, frasyr_tool, main）
* frasyr23をmasterにアップ
* git tag -a "tagname" -m "memo" & git push origin tagname
* github上でtagとreleaseを関連づけ
* frasyr23の対応するバージョンをインストールし（install_github("ichimomo/frasyr23@dev")）たRでmasterが問題なく動くかどうかをテスト　（必要→READMEのスクリプトを試すなど）