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
### notifyの使用

処理が「changed」となった場合にのみ実行したい場合、「notify」と「handlers」を使用し、  
「ok」となった場合は処理しないようにする方法。  
下記の例は、「foo/barをコピーする」処理と「sample_applicationをrestart」する処理である。  

１）srcとdestに相違が無い場合 = コピーする必要が無い場合 = Playbookの実行結果が「ok」となる場合  
　→ 「foo/barをコピーする」部分で終了  
２）srcがdestに相違がある場合 = コピーが実行される場合= Playbookの実行結果が「changed」となる場合  
　→ notifyに記載された処理（ = handlers ）が実行される  

なお、notifyは何回通知されても、handlersは1回のみ処理されます。※冪等性！

Playbook
```
- hosts: all
  roles:
    - sample_role
```

roles/sample_role/task/main.yml
```
- name: sample_application config copy job
  copy:
    src: foo/bar/
    dest: /foo/bar/
  notify: sample_application_restart
```

roles/sample_role/handlers/main.yml
```
- name: sample_application_restart
  systemd:
    name: sample_application.service
    state: restarted
  become: yes
```


