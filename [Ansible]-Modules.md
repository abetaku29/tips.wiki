# 概要
Ansibleは、Moduleの使い方が「肝」であると言っても過言ではない。
色んな紹介サイトがあるが、自分でまとめて自分で使えるようにする。

## **求められる（事が多い）要件**

* 運用スケジュール／ポリシーに沿っている
* 通常運用／緊急対応いずれのケースにも対応できる
* 安全である
* 冪等性が担保されている
* シンプルである（メンテナンス性が高い、可読性が高い、拡張性も高い）
* etc

エンジニアと名乗るからには、全てを満たすのだ。

# モジュール一覧（A to Z）

よく使う／使ったことがあるモジュールを列挙する。

## AWS

[Official Documents](http://docs.ansible.com/ansible/latest/modules/list_of_cloud_modules.html)

* [ec2_instance](http://docs.ansible.com/ansible/latest/modules/ec2_instance_module.html#ec2-instance-module)  
　ec2のcreate/delete/start/stopなどを管理する。

* [ec2_instance_facts](http://docs.ansible.com/ansible/latest/modules/ec2_instance_facts_module.html#ec2-instance-facts-module)  
　インスタンス情報を取得する。Tagでfilterしてinstance-idをgetしてec2_instanceで起動制御する。  
　停止したインスタンスに対する情報取得ができないec2.pyを乗り越えるのだ！
　
* [elb_target](http://docs.ansible.com/ansible/latest/modules/elb_target_module.html#elb-target-module)  
　ALB/NLBで使うターゲットグループを管理する。  
　本番リリースや運用での縮退などでは、全てELBのAttach/Detachが必須です。


## 