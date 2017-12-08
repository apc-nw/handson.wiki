# 要件
- インターフェース情報一覧をCSVファイルに出力する
- [junos_facts モジュール](http://docs.ansible.com/ansible/latest/junos_facts_module.html)を利用する
- 出力ファイル名は `iflist_172.16.0.1.csv`
- フォーマット（出力サンプル）
```
"InterfaceName","MacAddress","OperationStatus","Speed"
"tap","Unspecified","up","Unlimited"
"ge-0/0/2","08:00:27:36:d1:2c","up","1000mbps"
"ge-0/0/1","08:00:27:c8:f7:21","up","1000mbps"
"ge-0/0/0","08:00:27:ae:f4:51","up","1000mbps"
```

# 事後確認
- playbook実行後、ファイル `iflist_172.16.0.1.csv` の内容を確認し、インターフェース情報が出力されたことを確認する。

# ヒント
## playbook
- `junos_facts` モジュールでの認証情報の指定方法は `junos_command` モジュールなどと同じ。
- `junos_facts` モジュールでは以下のような構造で、情報を取得できる。
```json
    "ansible_facts": {
        "ansible_net_filesystems": [
            "/dev/ad0s1a",
            "devfs",
            "/dev/md0",
            "/cf",
            "devfs",
            "procfs",
            "/dev/bo0s1e",
            "/dev/md1",
            "/cf/var/jail",
            "/cf/var/log",
            "devfs",
            "/dev/md2"
        ],
        "ansible_net_gather_subset": [
            "hardware",
            "default",
            "interfaces"
        ],
        "ansible_net_hostname": "vsrx1",
        "ansible_net_interfaces": {
            ".local.": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "Loopback"
            },
            "dsc": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unspecified",
                "type": "Software-Pseudo"
            },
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
            },
            "ge-0/0/2": {
                "admin-status": "up",
                "macaddress": "08:00:27:36:d1:2c",
                "mtu": "1514",
                "oper-status": "up",
                "speed": "1000mbps",
                "type": null
            },
            "gr-0/0/0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "GRE"
            },
            "gre": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "GRE"
            },
            "ip-0/0/0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "IPIP"
            },
            "ipip": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "IPIP"
            },
            "irb": {
                "admin-status": "up",
                "macaddress": "4c:96:14:10:01:30",
                "mtu": "1514",
                "oper-status": "up",
                "speed": "Unspecified",
                "type": "Ethernet"
            },
            "lo0": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unspecified",
                "type": "Loopback"
            },
            "lsi": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "1496",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "Software-Pseudo"
            },
            "lsq-0/0/0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "1504",
                "oper-status": "up",
                "speed": null,
                "type": null
            },
            "lt-0/0/0": {
                "admin-status": "up",
                "macaddress": "02:96:14:10:01:33",
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "Logical-tunnel"
            },
            "mt-0/0/0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "Multicast-GRE"
            },
            "mtun": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "Multicast-GRE"
            },
            "pimd": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "PIMD"
            },
            "pime": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "PIME"
            },
            "pp0": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "1532",
                "oper-status": "up",
                "speed": "Unspecified",
                "type": "PPPoE"
            },
            "ppd0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "PIMD"
            },
            "ppe0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "PIME"
            },
            "sp-0/0/0": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "9192",
                "oper-status": "up",
                "speed": "800mbps",
                "type": "Adaptive-Services"
            },
            "st0": {
                "admin-status": "up",
                "macaddress": null,
                "mtu": "9192",
                "oper-status": "up",
                "speed": "Unspecified",
                "type": "Secure-Tunnel"
            },
            "tap": {
                "admin-status": "up",
                "macaddress": "Unspecified",
                "mtu": "Unlimited",
                "oper-status": "up",
                "speed": "Unlimited",
                "type": "Software-Pseudo"
            },
            "vlan": {
                "admin-status": "up",
                "macaddress": "00:00:00:00:00:00",
                "mtu": "1518",
                "oper-status": "down",
                "speed": "1000mbps",
                "type": "VLAN"
            }
        },
        "ansible_net_memfree_mb": 68920,
        "ansible_net_memtotal_mb": 1031572,
        "ansible_net_model": "firefly-perimeter",
        "ansible_net_serialnum": "90e29a973c49",
        "ansible_net_version": null
    },
```
- csv ファイルのフォーマットは jinja2 のテンプレートで作成し、[template モジュール](http://docs.ansible.com/ansible/latest/template_module.html)の `src` オプションでテンプレートファイル名を指定する。
- `template` モジュールでは `src` オプションでテンプレートファイル名を、 `dst` オプションで出力先ファイル名を指定する。

## テンプレートファイル
- 以下のような内容で定義する
  - `**********` の箇所は要修正
```csv
"InterfaceName","MacAddress","OperationStatus","Speed"
{% for k, v in ansible_net_interfaces.items() %}
"{{ k }}","{{ v["macaddress"] }}",**********,**********
{% endfor %}
```