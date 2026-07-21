# Rapport — Automatisation  avec Ansible (Starfleet)

## 1. Introduction

L'automatisation est aujourd'hui centrale en cybersécurité : elle permet de
déployer des configurations sécurisées de manière rapide, reproductible et
sans erreur humaine, tout en assurant une conformité constante sur
l'ensemble d'un parc de machines. Ce projet met en œuvre Ansible, un outil
d'automatisation sans agent, pour durcir, surveiller et réagir aux incidents
sur une infrastructure Linux hétérogène.

## 2. Environnement de TP

- 1 contrôleur Ansible (poste de travail / VM dédiée)
- 3 machines cibles importées depuis des images `.ova` :
  - `poste1` (webservers) — Debian/Ubuntu
  - `poste2` (dbservers) — Debian/Ubuntu 
  - `poste3` (monitoring) — Debian/Ubuntu
- Connexion en SSH par clé (`~/.ssh/ansible_key`), sans mot de passe
- Ansible installé en CLI sur le contrôleur, aucune interface graphique

## 3. Architecture Ansible

```
ansible-starfleet/
├── ansible.cfg
├── site.yml                     # playbook maître (Job 5)
├── inventory/inventory.ini      # inventaire par groupes
├── group_vars/all.yml           # variables globales
├── playbooks/                   # playbooks unitaires Job 1 à 4
├── roles/
│   ├── hardening_base/          # utilisateurs, SSH, firewall, services, PAM/sysctl
│   ├── filebeat_role/           # collecte de logs
│   ├── webapp/                  # Nginx + HTTPS
│   └── ids/                     # Suricata
└── vault/secrets.yml            # secrets chiffrés (Ansible Vault)
```

## 4. Mesures de sécurité mises en place et justification

| Mesure | Justification |
|---|---|
| Suppression des comptes système inutiles | Réduit la surface d'attaque (comptes non supervisés) |
| Compte admin dédié + clé SSH | Traçabilité, évite l'usage direct de root |
| SSH : pas de root, pas de mot de passe, port non standard | Limite le bruteforce et les scans automatisés |
| Firewall par défaut "deny" entrant | Principe de moindre privilège réseau |
| Désactivation de cups/avahi/bluetooth | Services inutiles sur un serveur = risques inutiles |
| sysctl durci (anti-spoofing, syncookies) | Renforce la pile réseau contre les attaques courantes |
| Politique de mots de passe PAM | Complexité et rotation imposées |
| Filebeat | Centralisation des logs pour la détection |
| Audit de conformité | Détection proactive de dérives de configuration |
| Ansible Vault | Aucun secret en clair dans le dépôt Git |
| Suricata | Détection d'intrusion réseau |
| HTTPS auto-signé sur Nginx | Chiffrement du trafic web même en environnement de test |

## 5. Défis rencontrés et solutions apportées

- **Risque de coupure d'accès SSH lors du changement de port** : résolu en
  ouvrant systématiquement la règle firewall du nouveau port *avant* le
  redémarrage du service SSH.
- **Hétérogénéité des distributions** (apt vs yum, nom du service `ssh` vs
  `sshd`) : gérée avec des conditions `when: ansible_facts['os_family']`.
- **Idempotence des playbooks** : usage systématique des modules natifs
  (`user`, `ufw`, `systemd`, `template`) plutôt que de commandes shell brutes,
  pour ne modifier l'état que si nécessaire.
- **Secrets versionnés par erreur** : mise en place d'Ansible Vault et d'un
  `.gitignore` excluant `vault/secrets.yml` en clair.

## 6. Conclusion sur l'efficacité d'Ansible pour la cybersécurité

Ansible s'est révélé particulièrement adapté à des missions de sécurité
opérationnelle : son caractère sans agent réduit la surface d'attaque des
cibles elles-mêmes, son idempotence garantit un état de sécurité stable et
vérifiable dans le temps, et sa syntaxe YAML facilite la relecture et l'audit
des mesures appliquées — un point clé en conformité. Sa principale limite
reste la nécessité d'une connectivité SSH fiable et une performance qui peut
se dégrader sur de très larges parcs, largement compensée ici par la
simplicité de mise en œuvre.
