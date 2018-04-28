# Git log

## command [ git log ]
`$ git log`

　そのリポジトリでのコミットを新しい順に表示する。直近のコミットが一番上に表示される

`$ git log -p -2`

　各コミットのdiffを示す。「-2」は直近の2エントリを表示する

`$ git log --graph --oneline`

　ブランチやマージの履歴をログ出力とともにアスキーグラフで表示する

`$ git log -U1 --word-diff`

　単語単位で追加／削除を表示するオプション

`$ git log --stat`

　各コミットの統計情報を表示する

`$ git log --pretty=format:"%h - %an, %ar : %s"`

　独自フォーマットでの出力が可能


## Another Option

`--since=*`

　特定の日を指定することも可能。相対日付を指定することも可能

（例）
`$ git log --since=2.weeks`


`--after="yyyy-mm-dd hh:mi:ss" --before="yyyy-mm-dd hh:mi:ss" --pretty=fuller`

　日時指定

（例）
`$ git log --after="2014-04-29 00:00:00" --before="2014-04-29 23:59:59" \
  --pretty=fuller`


## Link

[失敗した時のリカバリ](https://qiita.com/muran001/items/dea2bbbaea1260098051)

[Sample1](https://qiita.com/muran001/items/f13742b51da3a22117ee)

[git log](https://git-scm.com/book/ja/v1/Git-%E3%81%AE%E5%9F%BA%E6%9C%AC-%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E5%B1%A5%E6%AD%B4%E3%81%AE%E9%96%B2%E8%A6%A7)