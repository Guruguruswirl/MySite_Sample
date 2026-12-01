# 《覚えたコマンドとか》
0.gh auth status
 -> Githubとの連携を確かめる

1.基本は「保存（Ctrl＋S）」->「ステージ（git add ~）」->「コミット（git commit **-m "変更内容"**）」
 ↑コミットのコメントを忘れないこと。自分のためにも！！

2.git add (.) or (ファイル名)
　-> コミット前にステージする。
　※ステージ＝保存した内容をコミットの土台に上げるようなイメージ。

3.git commit -m "Change ~"
 -> ステージした変更をコミットする

4.git branch
 -> 今あるブランチの確認

5.git branch -d (ブランチ名)
 -> 作成したブランチを削除する。
 　 マージ済みのブランチなら消してもＯＫ。


# 進捗メモ
(base) PS C:\projects\GitLesson\kadai1_website> git log --oneline --graph --all
* cb380e4 (HEAD -> main, feature/intro) 自己紹介欄を修正したよ
　→この後feature/introブランチは削除
* 1a511e7 趣味の欄を追加したよ
* 723b642 プロフィールページの基を作ったよ（完成版からsection部分を削除）
* e4d875d Add .gitignore
<br>↑ここまでコミット４回（11/24　～16:10）↑

<br>↓ここから11/29↓
* git branch -dでマージ済みのブランチを削除
* コンフリクト実験のためにfeature/skillsブランチを編集した後mainブランチに戻ったら、feature/skillsの編集が消えていた
  -> ブランチごとに表示される内容が変わるので、「今自分がどのブランチを編集しているか」に気を付けること
  <<<<<<< HEAD ←これが今いる側の内容
  <br>background: linear-gradient(transparent 60%, #FFD700 60%);
<br>=======
  <br>background: linear-gradient(transparent 60%, #FFB6C1 60%);
<br>>>>>>>> feature/skills　←これが統合しようとした側の内容

(base) PS C:\projects\GitLesson\kadai1_website> git log --oneline --graph --all
* 8406d17 (HEAD -> main, tag: v1.0) README.mdを追記
* 4ab3f4e feature/skillsブランチを統合（コンフリクト解消済）
　→この後feature/skillsブランチを削除
|\  
| * c07d0f0 マーカーの背景色をピンクに変更
| * 22134ee 資格を追加したよ
| * 1e28c65 「今学んでいること」を追加したよ
* | 48a4390 マーカーの背景色を黄色に変更
|/  
* cb380e4 自己紹介欄を修正したよ
* 1a511e7 趣味の欄を追加したよ
* 723b642 プロフィールページの基を作ったよ（完成版からsection部分を削除）
<br>↑ここまでコミット10回（11/29 ～13:00）↑