krawl_banner
=========

Ban Ips detected from [krawl](https://github.com/BlessedRebuS/Krawl) instances

Requirements
------------

None

Role Variables
--------------

Check the `defaults/main.yml` file for a list of variables that can be set for this role. Some variables worth noticing are:

```yaml
---
krawl_banner_categories: # krawl categories to target for ban defaults to attacker and bad_crawler
krawl_banner_urls: # list of krawl instances to query to get attackers to ban defaults to demo instance
```

To use the role export `krawl_banner_firewall_type` to specify which filrewall type to use for banning ips. Supported types are:

- `iptables`

Each firewall type expose its default variables, check `defaults/main.yml` for reference

Example Playbook
----------------

- ban all attackers and bad_crawlers detected from demo instance and my selfhosted instance my.krawl.com

```yaml
- hosts: servers
  become: true
  roles:
    - carnivuth.krawl_banner
  vars:
    krawl_banner_firewall_type: iptables
    krawl_banner_categories:
      - attacker
      - bad_crawler
    krawl_banner_urls:
      - "https://demo.krawlme.com/das_dashboard"
      - "https://my.krawl.com/my_dashboard"
```

- ban all attackers detected from demo instance

```yaml
- hosts: servers
  become: true
  roles:
    - carnivuth.krawl_banner
  vars:
    krawl_banner_firewall_type: iptables
    krawl_banner_categories:
      - attacker
```

- ban all attackers detected from demo instance and get a telegram message

```yaml
- hosts: servers
  become: true
  roles:
    - carnivuth.krawl_banner
  vars:
    krawl_banner_firewall_type: iptables
    krawl_banner_telegram_token: my-token
    krawl_banner_telegram_chat_id: my-chat-id
    krawl_banner_categories:
      - attacker
```

License
-------

MIT

Author Information
------------------

Carnivuth
