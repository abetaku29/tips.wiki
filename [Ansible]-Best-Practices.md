# Best Practices of Ansible ( Directory )

## 概要

Ansibleは、

`ansible -m ping web_server`

のように、書籍・ブログともに簡単なコマンドの紹介から説明が始まる。
次にinventory、playbook、vars、rolesと続いていくが、
仕事で使う場合はほとんどといって良いほど開発／本番環境が存在する。
一段ずつ階段を登ることも技術習得という点からは（落ちこぼれないという意味で）重要だが、
あるべき姿を（その中身を完全に理解していなくとも）先に見せておいた方が、
後々作り直しをする必要性も無くなるため、ここにWikiとして残すこととした。

## Best Practices

![Best Practices](https://github.com/abetaku29/tips/blob/master/Ansible/BestPractices.png)

### inventory
「production」（本番）と「staging」（開発）を分けている。これは尤もだ。
現在は、「host」ディレクトリに「hosts_master」「hosts_develop」と置いているが、
ファイル名に「master」「develop」と付けるのは最悪だ。今日オフィスに行ったらすぐに直そう。
ただし、playbookとinventoryが全くの同じフォルダというのは、
これまでの（短い）経験からは多少の抵抗（のようなもの）はある。
単に慣れの問題なのかもしれない。

### group_vars、host_vars
先にhost_varsから説明すると、こちらは必須だ。
これまではgroup_varsを使っていなかった。それは既存サーバに対するplaybookではなく、EC2プロビジョン・デプロイに主眼を置いた構成だったためだ。
プロビジョンが一段落した今は、group_varsをうまく活用していきたいと思う。

### library
経験と知見が無いためコメントできないが、custom moduleをここに置いておこうという話。
customを作る（使う）ほどの達人になれば使ってみようと思う。

## Link
[Ansible Official Document](http://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

***
