# Ansible Roles
Reusable Ansible roles for server provisioning.

## Roles
| Role | Description |
|------|-------------|
| `nginx` | Install & configure nginx with SSL |
| `docker` | Install Docker CE + compose plugin |
| `wireguard` | WireGuard VPN server/client setup |

## Usage
```yaml
- hosts: webservers
  roles:
    - role: nginx
      vars:
        nginx_sites:
          - server_name: example.com
            root: /var/www/example
```
