# Documentation — Génération et distribution de la clé SSH

Cette étape correspond au point 2 du Job 1 : "Configuration SSH : Générez
une paire de clés SSH sur le contrôleur et distribuez la clé publique sur
toutes vos machines cibles pour une connexion sans mot de passe."

Elle est cruciale : c'est ce qui permet à Ansible de piloter les 3 VMs
sans jamais te redemander de mot de passe.

---

## 1. Génération de la paire de clés sur le contrôleur

**Commande** (sur la VM `ansible`) :
```bash
ssh-keygen -t ed25519 -C "ansible-control" -f ~/.ssh/ansible_key -N ""
```

**Ce que fait cette commande :**
- `-t ed25519` : algorithme moderne, plus rapide et plus sûr que RSA
- `-C "ansible-control"` : commentaire pour identifier la clé
- `-f ~/.ssh/ansible_key` : nom du fichier (donne `ansible_key` = clé privée
  et `ansible_key.pub` = clé publique)
- `-N ""` : pas de passphrase (nécessaire pour qu'Ansible s'authentifie
  automatiquement sans interaction humaine)

📸 **Capture d'écran #1** : le terminal juste après cette commande, montrant
la sortie `ssh-keygen` (empreinte + "randomart" affiché).

**Vérification que les 2 fichiers existent :**
```bash
ls -la ~/.ssh/
```
📸 **Capture d'écran #2** : sortie de `ls -la ~/.ssh/` montrant
`ansible_key` (privée, permissions `600`) et `ansible_key.pub` (publique).

---

## 2. Distribution de la clé publique sur chaque cible

**Commande, répétée pour chaque VM :**
```bash
ssh-copy-id -i ~/.ssh/ansible_key.pub laplateforme@172.16.197.135   # webservers
ssh-copy-id -i ~/.ssh/ansible_key.pub laplateforme@172.16.197.137   # dbservers
ssh-copy-id -i ~/.ssh/ansible_key.pub laplateforme@172.16.197.136   # monitoring
```

**Ce que fait `ssh-copy-id` :**
1. Se connecte une première fois avec le mot de passe classique
2. Copie le contenu de `ansible_key.pub` dans
   `~/.ssh/authorized_keys` sur la machine distante
3. Une fois cette copie faite, la machine distante acceptera désormais
   les connexions présentant la clé privée correspondante, sans mot de passe

**La toute première fois** pour chaque nouvelle IP, SSH affiche un
avertissement d'empreinte inconnue (normal, c'est la première connexion à
cet hôte) :
```
The authenticity of host '172.16.197.135 ...' can't be established.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```
Puis il demande le mot de passe une seule fois (pour cette copie initiale).

📸 **Capture d'écran #3** : le terminal montrant le `ssh-copy-id` complet
pour `webservers`, avec la ligne finale `Number of key(s) added: 1`.

📸 **Capture d'écran #4** et **#5** : la même chose pour `dbservers` et
`monitoring`.

---

## 3. Vérification de la connexion sans mot de passe

**Commande, une par cible :**
```bash
ssh -i ~/.ssh/ansible_key laplateforme@172.16.197.135 "hostname"
ssh -i ~/.ssh/ansible_key laplateforme@172.16.197.137 "hostname"
ssh -i ~/.ssh/ansible_key laplateforme@172.16.197.136 "hostname"
```

Si la clé est bien installée, chaque commande retourne directement le
hostname de la machine (`webservers`, `dbservers`, `monitoring`) **sans
demander de mot de passe**. C'est la preuve que l'authentification par clé
fonctionne.

📸 **Capture d'écran #6** : terminal montrant les 3 commandes `ssh ... hostname`
enchaînées avec leurs résultats, sans aucune invite de mot de passe.

---

## 4. Test officiel avec Ansible

**Commande :**
```bash
cd ansible-starfleet
ansible all_servers -m ping
```

**Résultat attendu** (un bloc vert `SUCCESS` par hôte) :
```yaml
webservers | SUCCESS => {
    "ansible_facts": { "discovered_interpreter_python": "/usr/bin/python3" },
    "changed": false,
    "ping": "pong"
}
dbservers | SUCCESS => { ... "ping": "pong" }
monitoring | SUCCESS => { ... "ping": "pong" }
```

📸 **Capture d'écran #7** (la plus importante pour ton rapport) : la sortie
complète de `ansible all_servers -m ping` montrant les 3 `pong` en succès.
C'est LA preuve visuelle que ton inventaire, ta clé SSH et ta config Ansible
fonctionnent ensemble.

---

## Récapitulatif des captures pour le rapport final (section 5.3)

| # | Capture | Ce qu'elle prouve |
|---|---|---|
| 1 | Sortie `ssh-keygen` | Génération de la paire de clés |
| 2 | `ls -la ~/.ssh/` | Présence des 2 fichiers, bonnes permissions |
| 3-5 | 3× `ssh-copy-id` réussi | Distribution de la clé sur les 3 cibles |
| 6 | 3× `ssh ... hostname` sans mot de passe | Authentification par clé fonctionnelle |
| 7 | `ansible all_servers -m ping` avec 3 `pong` | Ansible opérationnel de bout en bout |

Range ces captures dans un dossier `screenshots/job1/` à la racine du dépôt
GitHub — tu pourras les réutiliser telles quelles dans le rapport et la
présentation orale.
