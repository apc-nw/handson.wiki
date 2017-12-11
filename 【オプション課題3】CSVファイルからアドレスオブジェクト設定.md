# 要件
- CSVファイル `addr.csv` に定義した `zoen,name,addresss` の情報を読み込んで、アドレスオブジェクトとして登録する。

# 事後確認
- playbook実行後、vsrx1 の `> show configuration security address-book` コマンドで アドレスオブジェクトが追加されたことを確認する

## playbookの解答例（option3.yml）
```yaml
---
- hosts: vsrx
  gather_facts: no
  connection: local
  
  tasks:
    - name: address
      junos_config:
        lines:
          - "set security address-book {{ item.split(',')[0]|trim() }} address {{ item.split(',')[1]|trim() }} {{ item.split(',')[2]|trim() }}"
        provider: "{{ cli }}"
      with_items: 
        - "{{ lookup('file', 'addr.csv').split('\n') }}"

  vars:
    cli:
      host: "{{ inventory_hostname }}"
      username: "{{ ansible_user }}"
      password: "{{ ansible_password }}"
```

## CSVファイルの例（addr.csv）
```
test-zone,host1,192.168.0.1
test-zone,host2,192.168.0.2
test-zone,host3,192.168.0.3
```

