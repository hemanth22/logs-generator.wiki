## Fine tune of deployment ansible

```yaml
[bitroidapps@uat1 ~]$ cat bitroidapps_setup.yml
---
# file: bitroidapps_setup.yml
- name: Prepare log-generator workspace for bitroidapps
  hosts: log_servers
  vars:
    app_user: bitroidapps
    home: "/home/{{ app_user }}"
    repo_url: "https://github.com/hemanth22/logs-generator.git"
    repo_dest: "{{ home }}/deployment/release-githubtag"
    bin_dir: "{{ home }}/bin"
    logs_dir: "{{ home }}/logs"
    archived_dir: "{{ home }}/archived"
    deployment_dir: "{{ home }}/deployment"
    backup_dir: "{{ home }}/backup"
    release_info: "{{ bin_dir }}/release.info"

  tasks:
    - name: Ensure user {{ app_user }} exists
      ansible.builtin.user:
        name: "{{ app_user }}"
        shell: /bin/bash
      tags: user

  - name: Create binary directory structure
    ansible.builtin.file:
      path: "{{ bin_dir }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0755"
    tags: dirs

  - name: Create logs directory structure
    ansible.builtin.file:
      path: "{{ logs_dir }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0755"
    tags: dirs

  - name: Create archived directory structure
    ansible.builtin.file:
      path: "{{ archived_dir }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0755"
    tags: dirs

  - name: Create deployment directory structure
    ansible.builtin.file:
      path: "{{ deployment_dir }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0755"
    tags: dirs

  - name: Create backup directory structure
    ansible.builtin.file:
      path: "{{ backup_dir }}"
      state: directory
      owner: "{{ app_user }}"
      group: "{{ app_user }}"
      mode: "0755"
    tags: dirs

  - name: Clone / update logs-generator repo
    ansible.builtin.git:
      repo: "{{ repo_url }}"
      dest: "{{ repo_dest }}"
      version: HEAD
      update: true
      force: no
      accept_hostkey: true
    become_user: "{{ app_user }}"
    tags: git


```