# Étape 0 — Démarrage des VMs et accès SSH sans mot de passe

## Ton environnement : VMware Workstation

Tes VMs sont nommées `ansible` (contrôleur), `webservers`, `dbservers`,
`monitoring`. VMware Workstation se pilote en CLI avec `vmrun`.

```bash
# Localiser vmrun (généralement déjà dans le PATH avec VMware Workstation)
which vmrun

# Lister les VMs enregistrées
vmrun list

# Démarrer une VM sans interface graphique (mode "nogui")
vmrun -T ws start "/home/anna/vmware/webservers/webservers.vmx" nogui
vmrun -T ws start "/home/anna/vmware/dbservers/dbservers.vmx" nogui
vmrun -T ws start "/home/anna/vmware/monitoring/monitoring.vmx" nogui
```

> Adapte les chemins `.vmx` à ceux affichés dans "Configuration file" sur
> chaque onglet VMware (visible dans ta capture : `/home/anna/vmware/monitoring/monitoring.vmx`).

**Récupérer l'IP d'une VM déjà démarrée** (nécessite VMware Tools installés,
souvent déjà présents dans un .ova préconfiguré) :
```bash
vmrun -T ws getGuestIPAddress "/home/anna/vmware/monitoring/monitoring.vmx" -wait
```

Si `getGuestIPAddress` échoue (Tools absents), le réseau étant en **NAT**
(visible dans ta capture), les VMs partagent le sous-réseau NAT de VMware —
tu peux aussi lister les baux DHCP attribués :
```bash
cat /etc/vmware/vmnet8/dhcpd/dhcpd.leases | grep -A2 "lease"
```

**Arrêter proprement une VM :**
```bash
vmrun -T ws stop "/home/anna/vmware/monitoring/monitoring.vmx" soft
```

---

## A. Si tes .ova sont déjà importées dans VirtualBox

```bash
# Lister les VMs importées
VBoxManage list vms

# Démarrer chaque VM en headless (pas de fenêtre, pur CLI)
VBoxManage startvm "poste1" --type headless
VBoxManage startvm "poste2" --type headless
VBoxManage startvm "poste3" --type headless

# Récupérer l'IP attribuée par le Guest Additions (si installées)
VBoxManage guestproperty get "poste1" "/VirtualBox/GuestInfo/Net/0/V4/IP"
```

Si `guestproperty` ne renvoie rien (Guest Additions absentes), passe les VMs en
réseau **Bridge** ou **Host-only + NAT Network**, puis repère les IP via ton
routeur DHCP ou `arp -a` depuis le contrôleur.

## B. Si tu utilises libvirt/KVM (virt-install / virsh)

```bash
# Importer un .ova (le convertir d'abord en qcow2 si besoin, ovftool ou virt-v2v)
virt-v2v -i ova poste1.ova -o local -os /var/lib/libvirt/images

# Démarrer
virsh start poste1
virsh start poste2
virsh start poste3

# Récupérer l'IP (via l'agent invité ou le bail DHCP)
virsh domifaddr poste1
```

## C. Génération de la clé SSH sur le contrôleur (une seule fois)

```bash
ssh-keygen -t ed25519 -C "ansible-control" -f ~/.ssh/ansible_key -N ""
```

## D. Distribution de la clé publique sur chaque cible

```bash
ssh-copy-id -i ~/.ssh/ansible_key.pub admin@192.168.1.100   # poste1
ssh-copy-id -i ~/.ssh/ansible_key.pub admin@192.168.1.101   # poste2
ssh-copy-id -i ~/.ssh/ansible_key.pub admin@192.168.1.102   # poste3
```

> Remplace `admin` par l'utilisateur préconfiguré dans tes .ova (souvent
> `ubuntu`, `debian`, `rocky`, `vagrant`...). Vérifie avec l'utilisateur
> qui était défini au moment du packaging de l'.ova.

## E. Installation d'Ansible sur le contrôleur

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

# Vérifier
ansible --version
```
