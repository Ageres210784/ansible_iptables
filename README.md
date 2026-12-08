sbog/iptables
=============

Role to install and configure iptables

#### Requirements

Ansible 2.4

#### Role Variables

```yaml
iptables:
  # Enable whole role
  enabled: yes
  # Flush all rules before adding role ones
  flush_all: yes
  # Allow NTP
  ntp_allowed: yes
  # List of allowed TCP ports
  default_allowed_tcp_ports: [22, 80, 443]
  group_allowed_tcp_ports: []
  host_allowed_tcp_ports: []
  # List of allowed UDP ports
  default_allowed_udp_ports: []
  group_allowed_udp_ports: []
  host_allowed_udp_ports: []
  # Any raw rules can be added
  default_raw_rules: []
  raw_rules: []
  # Deny all which were not explicitly allowed
  deny_all_unallowed: yes
  # Allow ICMP
  icmp_allowed: yes
```

Always restart docker if it exists
Other way you definitely will suck when access to your machine is done via
docker container (e.g. you have VPN in container and access machine itself
via that container). In this case docker rules already overridden at this
moment and all you can done is to restart docker service
```
iptables_script_after_rules: "systemctl restart docker || true"
```
Or restart the docker container with wireguard if exists
```
iptables_script_after_rules: "/usr/bin/docker restart wireguard || true"
```

#### Dependencies

None

#### Example Playbook

```yaml
- name: Run and configure Iptables
  hosts: all
  remote_user: root

  roles:
    - iptables
```

#### License

Apache 2.0

#### Author Information

Stanislaw Bogatkin (https://sbog.ru)
