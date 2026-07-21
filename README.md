# Projet Ansible (Starfleet)

## Pré-requis

```bash
# Collections nécessaires (community.general pour ufw, community.crypto pour le TLS)
ansible-galaxy collection install community.general community.crypto ansible.posix
```

## 0. Démarrage des VMs et accès SSH
Voir `00_setup_vms.md`.

## 1. Adapter les fichiers à ton environnement
- `inventory/inventory.ini` : IP réelles des 3 VMs, utilisateur SSH préconfiguré dans l'.ova
- `group_vars/all.yml` : port SSH cible, utilisateur admin
- `roles/hardening_base/tasks/users.yml` : remplacer `ansible_admin_password_hash`
  par un vrai hash généré avec `mkpasswd --method=sha-512 'TonMotDePasse'`

## 2. Ordre d'exécution recommandé

```bash
# Job 1
ansible all_servers -m ping
ansible-playbook playbooks/01_service_check.yml
ansible-playbook playbooks/02_copy_file.yml
ansible-playbook playbooks/03_update_packages.yml

# Job 2
ansible-playbook playbooks/04_remove_default_users.yml
ansible-playbook playbooks/05_create_admin_user.yml
ansible-playbook playbooks/07_firewall.yml
ansible-playbook playbooks/06_harden_ssh.yml
# -> décommenter ansible_port=2002 dans inventory.ini ici
ansible-playbook playbooks/08_disable_services.yml

# Job 3
ansible-playbook playbooks/09_filebeat.yml
ansible-playbook playbooks/10_compliance_audit.yml
ansible-playbook playbooks/11_kernel_and_password_policy.yml
# Version "rôle" qui regroupe Job2+Job3 en une fois (idempotent, peut être relancée) :
ansible-playbook playbooks/12_hardening_role.yml

# Job 4
ansible-playbook playbooks/13_ids_suricata.yml
ansible-playbook playbooks/14_incident_response.yml
cp vault/secrets.yml.example vault/secrets.yml && ansible-vault encrypt vault/secrets.yml
ansible-playbook playbooks/15_vault_demo.yml --ask-vault-pass
ansible-playbook playbooks/16_facts.yml

# Job 5 - déploiement complet final
ansible-playbook site.yml --ask-vault-pass
```

## 3. Vérification finale

```bash
curl -k https://192.168.1.100
```

## 4. Rendu
Pousser ce dossier sur GitHub :
```bash
git init
git add .
git commit -m "Projet Ansible - Starfleet"
git remote add origin https://github.com/<prenom-nom>/<bidule>.git
git push -u origin main
```
⚠️ Vérifier que `vault/secrets.yml` (chiffré) est le seul fichier de secrets
versionné — jamais le fichier en clair. Ajoute au `.gitignore` :
```
*.retry
.vault_pass
```
