## Gitを使ってローカルの作業内容をリモートリポジトリ（GitHubPages）に反映させる方法
  
基本の流れ  

~~~
$ git add *     # *の部分は個別のファイル名でも良い（*は全てのファイルという意味。めんどくさければこれでも大丈夫）
~~~
~~~
$ git commit -m '何かメッセージを書く'
~~~

初めてpushするときだけ
~~~
$ git push -u origin main
# あるいは
$ git push --set-upstream origin main
~~~

これをすることで、2回目以降は
~~~
$ git push
~~~
だけでpushすることができます。
詳しくは「上流ブランチ」で検索してみてください。

