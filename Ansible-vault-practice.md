[root@ansible-test vault_practice]# ansible-vault encrypt pass.txt
New Vault password:
Confirm New Vault password:
Encryption successful
[root@ansible-test vault_practice]# cat add_user.yaml
---
- name: Demonstrate ansible vault usage
  hosts: localhost
  gather_facts: no
  vars_files:
   pass.txt

  tasks:
  - name: Add a user
    user:
     name: sahil
     state: present
     password: "{{ secret | password_hash('sha512') }}"
[root@ansible-test vault_practice]#
[root@ansible-test vault_practice]# ansible-playbook add_user.yaml --ask-vault-pass
Vault password:

PLAY [Demonstrate ansible vault usage] ********************************************************************************************************************

TASK [Add a user] *****************************************************************************************************************************************
changed: [localhost]

PLAY RECAP ************************************************************************************************************************************************
localhost                  : ok=1    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Alternatively type:

[root@ansible-test vault_practice]# ansible-playbook add_user.yaml --vault-id vars@prompt

In case you are using multiple vault passwords in the same playbook.

[root@ansible-test vault_practice]# ansible-vault view pass.txt
Vault password:
secret: #########
[root@ansible-test vault_practice]# ansible-vault decrypt pass.txt
Vault password:
Decryption successful
[root@ansible-test vault_practice]#
