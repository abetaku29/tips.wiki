# Jenkins始め方
## Jenkinsイメージ

最低でもここまでできないと的なイメージ

![jenkins](https://ics.media/wp-content/uploads/2014/08/image01.png)





## Jenkins インストール
もちLinuxよ

```
$ sudo yum -y update
$ sudo yum -y install wget
$ sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
$ sudo rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key
$ sudo yum -y install jenkins
$ sudo yum -y install java
$ sudo systemctl start jenkins
$ sudo yum -y install git
```

※OS毎の差異は大した問題ではない。

## Jenkinsを使ったゴニョゴニョ
### git clone

### git push時の自動git pull


## 今後の調査課題
### そんなに凄い？
* 何ができて何ができない？
* 万能？

### CI万能説に対する疑問からスタートする現実的着地点の発見
* 我々は時間とリソースと云々を自由に使える訳ではない。
* むしろ、短い時間で結果を出す事が重要となってきている。
* あと10年もすればAIに仕事を奪われると言われている2018年においてどこに自分を置くか、という訳ですね。

### 勉強2日目の自分の感覚
* 自動テストは、条件付き
* Web系など使えるものと、（ほぼ世の中多くがそうであると予想されるが）使えないプログラムがある
* しかしながら、使えないと思っているものでさえ、最小単位の「タスク」（呼び方は何でも良い）にすれば
　既存技術の組み合わせで構築は可能である
* 全てを１つのシェルスクリプト（またはpowershell、または（21世紀の今もいるのか不明だが）バッチスクリプト）で
　賄うのは低レベルな技術者もしくは思考停止であるだけである。