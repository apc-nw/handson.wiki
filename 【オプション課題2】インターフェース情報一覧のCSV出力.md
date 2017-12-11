# 要件
- インターフェース情報一覧をCSVファイルに出力する
- [junos_facts モジュール](http://docs.ansible.com/ansible/latest/junos_facts_module.html)を利用する
- 出力ファイル名は `iflist_172.16.0.1.csv`
- フォーマット（出力サンプル）
```
"InterfaceName","MacAddress","OperationStatus","Speed"
"tap","Unspecified","up","Unlimited"
"ge-0/0/2","08:00:27:36:XX:XX","up","1000mbps"
"ge-0/0/1","08:00:27:c8:XX:XX","up","1000mbps"
"ge-0/0/0","08:00:27:ae:XX:XX","up","1000mbps"
```

## 補足
- `junos_facts` モジュールは、シリアルナンバーやインターフェース情報などの基本情報を、個別の値として取得できる。

# 事後確認
- playbook実行後、ファイル `iflist_172.16.0.1.csv` の内容を確認し、インターフェース情報が出力されたことを確認する。

# ヒント
## playbook
- `junos_facts` モジュールでの認証情報の指定方法は `junos_command` モジュールなどと同じ。
- `junos_facts` モジュールでは以下のような構造で、情報を取得できる。
```javascript
"ansible_facts": {
    （～略～）
    "ansible_net_interfaces": {
        "ge-0/0/0": {
            "admin-status": "up",
            "macaddress": "08:00:27:ae:f4:51",
            "mtu": "1514",
            "oper-status": "up",
            "speed": "1000mbps",
            "type": null
        },
        "ge-0/0/1": {
            "admin-status": "up",
            "macaddress": "08:00:27:c8:f7:21",
            "mtu": "1514",
            "oper-status": "up",
            "speed": "1000mbps",
            "type": null
        }
    },
    （～略～）
}
```
- 上記にある `ansible_facts` 配下はファクトと呼ばれる特殊な変数で、`"{{ ansible_net_interfaces }}"` のように指定することで、playbookやテンプレートファイルから値を呼び出すことができる。
- csv ファイルのフォーマットは jinja2 のテンプレートで作成し、[template モジュール](http://docs.ansible.com/ansible/latest/template_module.html)の `src` オプションでで指定する。
- `template` モジュールでは `dst` オプションで出力先ファイル名を指定する。

## テンプレートファイル
- 以下のような内容で定義する
  - `**********` の箇所は要修正
```csv
"InterfaceName","MacAddress","OperationStatus","Speed"
{% for k, v in ansible_net_interfaces.items() %}
"{{ k }}","{{ v["macaddress"] }}","{{ v["oper-status"] }}",**********
{% endfor %}
```


***
***
# 答えは下へスクロール
↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

↓

## playbookの解答例（option2.yml）
```yaml
---
- hosts: vsrx
  gather_facts: no
  connection: local
  
  tasks:
    - name: get facts
      junos_facts:
        provider: "{{ cli }}"

    - name: template
      template:
        src: "./template_option2.txt"
        dest: "./iflist_{{ inventory_hostname }}.csv"

  vars:
    cli:
      host: "{{ inventory_hostname }}"
      username: "{{ ansible_user }}"
      password: "{{ ansible_password }}"
```

## テンプレートファイルの解答例（template_option2.txt）
```
"InterfaceName","MacAddress","OperationStatus","Speed"
{% for k,v in ansible_net_interfaces.items() %}
"{{ k }}","{{ v["macaddress"] }}","{{ v["oper-status"] }}","{{ v["speed"] }}"
{% endfor %}
```