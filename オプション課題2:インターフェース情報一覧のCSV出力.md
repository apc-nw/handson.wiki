# 要件
- インターフェース情報一覧をCSVファイルに出力する
- フォーマット（出力サンプル）
```
"InterfaceName","MacAddress","OperationStatus","Speed"
"tap","Unspecified","up","Unlimited"
"ge-0/0/2","08:00:27:36:d1:2c","up","1000mbps"
"ge-0/0/1","08:00:27:c8:f7:21","up","1000mbps"
"ge-0/0/0","08:00:27:ae:f4:51","up","1000mbps"
```

# 事後確認
- ファイル `iflist_172.16.0.1.csv` の内容を確認し、インターフェース情報が出力されたことを確認する。

# ヒント
- インターフェース情報は [junos_facts モジュール](http://docs.ansible.com/ansible/latest/junos_facts_module.html)で、収集可能。