# 概要
## 冪等性について
Ansibleの特徴の１つとして「冪等性」が挙げられる。  

* 何度行っても
* 何台に対しても

「結果」が同じである事が期待値である。  
しかしながら、使用するモジュールや構成（設計）によっては「結果」は同じであっても、

* 不要な処理を行う（サービスのリスタートなど）→運用的にNGな事も行ってしまう
* 見た目上、変更が行われたように見える

それらを回避し、「安全」「シンプル」なPlaybookを目指したいと思う。

# Playbookの記載方法
## 目次
1. notify
2. changed_when
3. failed_when
4. when その1
5. when その2

## 1. notify
処理が「changed」となった場合にのみ実行したい場合、「notify」と「handlers」を使用し、  
「ok」となった場合は処理しないようにする方法。  
下記の例は、「foo/barをコピーする」処理と「sample_applicationをrestart」する処理である。  

１）srcとdestに相違が無い場合 = コピーする必要が無い場合 = Playbookの実行結果が「ok」となる場合  
　→ 「foo/barをコピーする」部分で終了  
２）srcがdestに相違がある場合 = コピーが実行される場合= Playbookの実行結果が「changed」となる場合  
　→ notifyに記載された処理（ = handlers ）が実行される  

なお、notifyは何回通知されても、handlersは1回のみ処理されます。※冪等性！

**Playbook**
```
- hosts: all
  roles:
    - sample_role
```

**roles/sample_role/task/main.yml**
```
- name: sample_application config copy job
  copy:
    src: foo/bar/
    dest: /foo/bar/
  notify: sample_application_restart
```

**roles/sample_role/handlers/main.yml**
```
- name: sample_application_restart
  systemd:
    name: sample_application.service
    state: restarted
  become: yes
```


## 2.changed_when
可能な限りAnsibleのモジュールに任せた方が楽である。  
これはtipsというよりAnsibleの大原則でもある。  
実際にPlaybookを書いていれば分かるし、  
プログラミングをした事がある人であれば「必ず」分かると思うが、  
冪等性を自分で担保する方法は非常に大変である。  
厳密に言えば、それらを担保するために多くのソースコードが必要である。  
なので、Playbookを書いていると最初にする処理はモジュールを探す処理である  
といっても過言ではないほど、Ansibleのモジュールは強力かつ楽である。  
（オープンソースなのでバグも普通にあったりするが）

しかしながら、どうしてもshellやcommandを使用しないといけない場合もあるだろう。  
（shellとcommandのどちらが良いかという議論はさておき）  
その場合、処理結果に応じて（ = stdoutやrcなどによって）  
「ok」か「changed」かを変える方法である。

下の例は、「apt-getでpython-aptをインストールする」処理で、  
既にインストール済（ = 処理結果のstdoutに「is already the newest version」が含まれない場合）に  
「changed」とする = インストールした、とするというものである。  
書いてて思うのは、「ちょっと回りくどいなぁ」であるが、冪等性の有難さには代えられないためお口にチャック。  
apt-getをshellするんじゃなくて、aptモジュール使えばよいじゃん、というのは分かってて書いてておりますので。念のため。

**Playbook**
```
tasks:
  - name: install python-apt
    shell: LC_ALL=en_EN.UTF-8 sudo apt-get install -y python-apt
    register: result
    changed_when: '"is already the newest version" not in result.stdout'
  - debug: var=result
```
  
こう書こう  

**apt.yml**
```
- name: install nginx
  become: yes
  apt: pkg=nginx update_cache=yes
```


## 3.failed_when
こういう時は「failed」にしてね、という時の書き方。  
changed_whenとは毛色が違うけど、結果のハンドリング例として書いておく。  

下記は、commandの実行結果をcommand_resultにrergisterしているが、  
それのstderrに「FAILED」が含まれる場合は「failed」にするという例。

**Playbook**
```
- name: this command prints FAILED when it fails
  command: /usr/bin/example-command -x -y -z
  register: command_result
  failed_when: "'FAILED' in command_result.stderr"
```

## 4.when その1
こうなると冪等性とは違ってくるが、whenシリーズの一環として。
下記は、ansible_distributionによってシャットダウンするかリブートするか分けているという例。
（そんな例はあまりないだろうけど）

**Playbook**
```
tasks:
  - name: "shut down CentOS 6 systems"
    command: /sbin/shutdown -t now
    when: (ansible_distribution == "CentOS" and ansible_distribution_major_version == "6") 

  - name: "reboot Debian 7 systems"
    command: /sbin/shutdown -r now
    when: (ansible_distribution == "Debian" and ansible_distribution_major_version == "7")
```

## 5.when その2
処理結果（success / failed）に応じて処理を分けるという例。
これは使うかもしれない。

**Playbook**
```
tasks:
  - command: /bin/false
    register: result
    ignore_errors: True
 
  - command: /bin/something
    when: result|failed
 
  # In older versions of ansible use |success, now both are valid but succeeded uses the correct tense.
  - command: /bin/something_else
    when: result|succeeded
 
  - command: /bin/still/something_else
    when: result|skipped
```