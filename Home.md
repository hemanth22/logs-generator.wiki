Welcome to the logs-generator wiki!

## Inventory

inventory.ini
```
[UAT]
uat1 ansible_host=193.16.34.10
uat2 ansible_host=193.16.34.11
uat3 ansible_host=193.16.34.12

```
## bitroidapps_setup.yml

```yaml
---
# file: bitroidapps_setup.yml
#
# Idempotent provisioning for the “bitroidapps” account:
#   • Directory tree with specific modes
#   • Git checkout (auto-update)
#   • Scripts copied to ~/bin with correct perms
#
# Tested on Rocky Linux 9 and Ubuntu 22.04.

- name: Prepare log-generator workspace for bitroidapps
  hosts: log_servers          # <-- adjust inventory group / host
  become: true                # we need root to create /home/bitroidapps
  vars:
    app_user:  bitroidapps
    home:      "/home/{{ app_user }}"
    repo_url:  "https://github.com/hemanth22/logs-generator.git"
    repo_dest: "{{ home }}/deployment"

    dir_specs:
      - { path: "{{ home }}/bin",        mode: "0700" }
      - { path: "{{ home }}/logs",       mode: "0755" }
      - { path: "{{ home }}/archived",   mode: "0755" }
      - { path: "{{ home }}/deployment", mode: "0755" }
      - { path: "{{ home }}/backup",     mode: "0755" }

  tasks:

  ####################################################################
  # 1. (Optional) Ensure the Unix account exists
  ####################################################################
  - name: Ensure user {{ app_user }} exists           # idempotent by design
    ansible.builtin.user:
      name:  "{{ app_user }}"
      shell: /bin/bash
    tags: user

  ####################################################################
  # 2. Create / correct directory tree
  ####################################################################
  - name: Create required directory structure
    ansible.builtin.file:
      path:  "{{ item.path }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode:  "{{ item.mode }}"
    loop:  "{{ dir_specs }}"
    tags: dirs

  ####################################################################
  # 3. Clone (or update) the repository
  ####################################################################
  - name: Clone / update logs-generator repo
    ansible.builtin.git:
      repo:   "{{ repo_url }}"
      dest:   "{{ repo_dest }}"
      version: HEAD          # pin tag/commit if you wish
      update: yes            # => only pulls when remote has changed
      force:  no             # keeps local edits intact
      accept_hostkey: yes
    become_user: "{{ app_user }}"
    tags: git

  ####################################################################
  # 4. Copy scripts into ~/bin
  #    • remote_src: yes  → file already exists on target host
  #    • checksum check   → changed only if content differs
  ####################################################################
  - name: Copy dummy_log_generator.py to ~/bin
    ansible.builtin.copy:
      src:  "{{ repo_dest }}/dummy_log_generator.py"
      dest: "{{ home }}/bin/dummy_log_generator.py"
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0700"
      remote_src: yes
    tags: scripts

  - name: Copy log_generator.sh to ~/bin
    ansible.builtin.copy:
      src:  "{{ repo_dest }}/log_generator.sh"
      dest: "{{ home }}/bin/log_generator.sh"
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0700"
      remote_src: yes
    tags: scripts

```

## bitroidapps_setup.yml without sudo

```yaml
---
# file: bitroidapps_setup.yml
#
# Idempotent provisioning for the “bitroidapps” account:
#   • Directory tree with specific modes
#   • Git checkout (auto-update)
#   • Scripts copied to ~/bin with correct perms
#
# Tested on Rocky Linux 9 and Ubuntu 22.04.

- name: Prepare log-generator workspace for bitroidapps
  hosts: log_servers          # <-- adjust inventory group / host
  vars:
    app_user:  bitroidapps
    home:      "/home/{{ app_user }}"
    repo_url:  "https://github.com/hemanth22/logs-generator.git"
    repo_dest: "{{ home }}/deployment"

    dir_specs:
      - { path: "{{ home }}/bin",        mode: "0700" }
      - { path: "{{ home }}/logs",       mode: "0755" }
      - { path: "{{ home }}/archived",   mode: "0755" }
      - { path: "{{ home }}/deployment", mode: "0755" }
      - { path: "{{ home }}/backup",     mode: "0755" }

  tasks:

  ####################################################################
  # 1. (Optional) Ensure the Unix account exists
  ####################################################################
  - name: Ensure user {{ app_user }} exists           # idempotent by design
    ansible.builtin.user:
      name:  "{{ app_user }}"
      shell: /bin/bash
    tags: user

  ####################################################################
  # 2. Create / correct directory tree
  ####################################################################
  - name: Create required directory structure
    ansible.builtin.file:
      path:  "{{ item.path }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode:  "{{ item.mode }}"
    loop:  "{{ dir_specs }}"
    tags: dirs

  ####################################################################
  # 3. Clone (or update) the repository
  ####################################################################
  - name: Clone / update logs-generator repo
    ansible.builtin.git:
      repo:   "{{ repo_url }}"
      dest:   "{{ repo_dest }}"
      version: HEAD          # pin tag/commit if you wish
      update: yes            # => only pulls when remote has changed
      force:  no             # keeps local edits intact
      accept_hostkey: yes
    become_user: "{{ app_user }}"
    tags: git

  ####################################################################
  # 4. Copy scripts into ~/bin
  #    • remote_src: yes  → file already exists on target host
  #    • checksum check   → changed only if content differs
  ####################################################################
  - name: Copy dummy_log_generator.py to ~/bin
    ansible.builtin.copy:
      src:  "{{ repo_dest }}/dummy_log_generator.py"
      dest: "{{ home }}/bin/dummy_log_generator.py"
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0700"
      remote_src: yes
    tags: scripts

  - name: Copy log_generator.sh to ~/bin
    ansible.builtin.copy:
      src:  "{{ repo_dest }}/log_generator.sh"
      dest: "{{ home }}/bin/log_generator.sh"
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0700"
      remote_src: yes
    tags: scripts

```


## Ansible config file

### ansible.cfg

```shell
[defaults]
verbosity = 5
log_path = /var/log/ansible.log
command_warnings = False
system_warnings = False
action_warnings = False
```


## Script

```shell
ansible-playbook -i inventory.ini bitroidapps_setup.yml
```
