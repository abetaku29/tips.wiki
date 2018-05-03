# Jenkins始め方
## Jenkinsイメージ

最低でもここまでできないと的なイメージ

![jenkins](https://ics.media/wp-content/uploads/2014/08/image01.png)





## Jenkins インストール
もちLinuxよ

`sudo yum -y update`

`sudo yum -y install wget`

`sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo`

`sudo rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key`

`sudo yum -y install jenkins`

`sudo yum -y install java`

`sudo systemctl start jenkins`


`sudo yum -y install git`

※OS毎の差異は大した問題ではない。

## Jenkinsを使ったゴニョゴニョ
### git clone

### git push時の自動git pull