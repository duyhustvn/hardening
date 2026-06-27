ssh
===

Hardens OpenSSH authentication so servers accept SSH public-key login and do
not accept password-based SSH login.

Requirements
------------

Before applying this role, verify that at least one sudo/admin user can log in
with an SSH key. Then set:

```yaml
ssh_confirm_key_based_access: true
```

This guard prevents accidentally locking yourself out of the host.

Role Variables
--------------

Default behavior:

```yaml
ssh_enable_public_key_authentication: true
ssh_disable_password_authentication: true
ssh_enforce_public_key_authentication: true
ssh_disable_root_login: true
ssh_disable_empty_passwords: true
```

Useful variables:

```yaml
ssh_install_server: true
ssh_manage_service: true
ssh_backup_config: true
ssh_server_package: openssh-server
ssh_service_name: ssh
ssh_sshd_config_path: /etc/ssh/sshd_config
ssh_sshd_binary: /usr/sbin/sshd
```

Add extra global `sshd_config` options with:

```yaml
ssh_extra_sshd_options:
  - option: AllowUsers
    value: "admin deploy"
```

Optionally install public keys before disabling password login:

```yaml
ssh_authorized_keys:
  - user: admin
    key: "ssh-ed25519 AAAA..."
```

For non-standard home directories, add `home`:

```yaml
ssh_authorized_keys:
  - user: deploy
    home: /srv/deploy
    key: "ssh-ed25519 AAAA..."
```

Dependencies
------------

None.

Example Playbook
----------------

```yaml
- hosts: servers
  become: true
  roles:
    - role: ssh
      vars:
        ssh_confirm_key_based_access: true
        ssh_authorized_keys:
          - user: admin
            key: "ssh-ed25519 AAAA..."
```

After this role runs, SSH still requires a valid local user account, but that
account must authenticate with an SSH key instead of a password.

License
-------

MIT

Author Information
------------------

Maintained as part of this hardening repository.
