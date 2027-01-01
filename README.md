# Infrastructure tools — Ansible training lab

Jenkins, Prometheus and Node Exporter installation playbooks from DEPI training. Existing commits include contributions by Hassan Eid; this is a shared training example, not a claim of sole original authorship.

| File | Purpose |
| --- | --- |
| `jenkins-playbook.yml` | Configure Jenkins on a DNF-based Linux host |
| `prometheus-playbook.yml` | Install monitoring services on localhost |
| `prometheus.service`, `node-exporter.service` | systemd units |

## Validate without installing

```bash
python -m pip install ansible-core
ansible-playbook -i 'localhost,' --syntax-check prometheus-playbook.yml
ansible-playbook -i 'jenkins,' --syntax-check jenkins-playbook.yml
```

## Before running

Use disposable Linux VMs. The Jenkins playbook needs a DNF-compatible host, the configured `jenkins` inventory group and administrator privileges. The monitoring playbook targets the machine running Ansible and requires Linux AMD64 and systemd. Do not run on a production host.

The install paths and archive extraction need host-level testing. Release availability, artifact integrity, GPG trust, service identities and network exposure also require review before use outside a lab. Syntax checks do not prove installation or service health.
