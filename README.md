# Commandes-linux---Complet
✔ Navigation * Fichiers & dossiers * Lecture & édition* Recherche * Utilisateurs * Groupes* Sudo & Root * Permissions * Processus * Système * Réseau * Paquets (APT) * Services (systemd)  * Archivage & compression  * Astuces & raccourcis

# 🐧 Linux Command Cheat Sheet (Debian) — Guide Complet & Pratique

> 📘 Guide structuré pour débutant → intermédiaire 

---

# 📌 Table des matières

* Navigation
* Fichiers & dossiers
* Lecture & édition
* Recherche
* Utilisateurs
* Groupes
* Sudo & Root
* Permissions
* Processus
* Système
* Réseau
* Paquets (APT)
* Services (systemd)
* Archivage & compression
* Astuces & raccourcis

---

# 🧭 1. NAVIGATION

```bash
pwd                     # chemin actuel
ls                      # liste fichiers
ls -l                   # détails
ls -a                   # cachés
ls -lh                  # tailles lisibles

cd /home/user           # aller dossier
cd ..                   # remonter
cd ~                    # home
cd -                    # dossier précédent
```

---

# 📁 2. FICHIERS & DOSSIERS

```bash
touch file.txt                  # créer fichier
mkdir dossier                   # créer dossier
mkdir -p a/b/c                  # créer arborescence

cp file1 file2                  # copier fichier
cp -r dir1 dir2                 # copier dossier

mv file1 file2                  # renommer/déplacer

rm file.txt                     # supprimer fichier
rm -r dossier                   # supprimer dossier
rm -rf dossier                  # ⚠️ suppression forcée
```

### 🔹 Exemple

```bash
mkdir projet
cd projet
touch test.txt
cp test.txt copie.txt
```

---

# 📖 3. LECTURE & ÉDITION

```bash
cat fichier.txt          # afficher contenu
less fichier.txt         # lecture scroll
head -n 5 fichier.txt    # 5 premières lignes
tail -n 5 fichier.txt    # 5 dernières lignes
tail -f log.txt          # suivre logs

nano fichier.txt         # éditer simple
```

---

# 🔍 4. RECHERCHE

```bash
find / -name file.txt             # chercher fichier
find . -type f -name "*.log"      # fichiers .log

grep "error" fichier.txt          # chercher mot
grep -r "error" /var/log          # récursif
grep -i "error" fichier.txt       # ignore casse
```

---

# 👤 5. UTILISATEURS

```bash
whoami                # utilisateur actuel
id user               # infos utilisateur
groups user           # groupes

sudo adduser john     # créer utilisateur
sudo userdel john     # supprimer
sudo userdel -r john  # supprimer + home

sudo passwd john      # changer mot de passe
```

### 🔹 Exemple

```bash
sudo adduser dev1
sudo passwd dev1
id dev1
```

---

# 👥 6. GROUPES

```bash
cat /etc/group                # voir groupes
getent group sudo             # membres groupe

sudo groupadd dev             # créer groupe
sudo groupdel dev             # supprimer groupe

sudo usermod -aG dev john     # ajouter user
sudo gpasswd -d john dev      # retirer user
```

### 🔹 Exemple

```bash
sudo groupadd projet
sudo usermod -aG projet john
getent group projet
```

---

# 🛡️ 7. SUDO & ROOT

```bash
sudo commande           # exécuter en admin
sudo -i                 # shell root
su -                    # switch root

sudo -l                 # voir droits sudo
```

### 🔹 Donner sudo

```bash
sudo usermod -aG sudo john
```

### 🔹 Retirer sudo

```bash
sudo deluser john sudo
```

---

# 🔐 8. PERMISSIONS

```bash
ls -l                     # voir permissions

chmod 755 fichier         # modifier droits
chmod +x script.sh        # exécutable

chown user fichier        # changer propriétaire
chown user:grp fichier    # user + groupe
```

### 🔹 Exemple

```bash
chmod 700 secret.txt
chown john:dev fichier.txt
```

---

# 🔥 Permissions avancées

```bash
chmod u+s fichier    # SUID
chmod g+s dossier    # SGID
chmod +t dossier     # Sticky bit
```

---

# ⚙️ 9. PROCESSUS

```bash
ps aux              # voir processus
top                 # monitoring
htop                # amélioré

kill PID            # arrêter
kill -9 PID         # forcer
```

---

# 📊 10. SYSTÈME

```bash
df -h              # espace disque
du -sh *           # taille fichiers

free -h            # RAM
uptime             # temps actif

uname -a           # infos système
hostnamectl        # infos machine
```

---

# 🌐 11. RÉSEAU

```bash
ip a               # IP
ip r               # routes

ping google.com    # test connexion
curl ifconfig.me   # IP publique

ss -tuln           # ports ouverts
```

### 🔹 Exemple

```bash
ip a
ping 8.8.8.8
```

---

# ⚙️ 12. PAQUETS (APT)

```bash
sudo apt update
sudo apt upgrade

sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
```

---

# 🛠️ 13. SERVICES (systemd)

```bash
systemctl status ssh
systemctl start ssh
systemctl stop ssh
systemctl restart ssh

systemctl enable ssh
systemctl disable ssh
```

---

# 📦 14. ARCHIVAGE & COMPRESSION

```bash
tar -cvf archive.tar dossier
tar -xvf archive.tar

tar -czvf archive.tar.gz dossier
tar -xzvf archive.tar.gz

zip archive.zip file
unzip archive.zip
```

---

# ⚡ 15. ASTUCES & RACCOURCIS

```bash
history           # historique
!!                # dernière commande

clear             # nettoyer

watch -n 1 date   # exécution répétée

alias ll="ls -l"  # raccourci
```

---

# ⌨️ Raccourcis clavier

```bash
Ctrl + C   # stop
Ctrl + Z   # pause
Ctrl + L   # clear
TAB        # auto-complétion
↑ ↓        # historique
```

---

# 🚀 16. OUTILS UTILES

```bash
sudo apt install htop curl git net-tools nmap tcpdump
```
🔴 . Éteindre Debian
Commandes principales
sudo shutdown now        # arrêt immédiat
sudo poweroff            # arrêt direct
sudo systemctl poweroff  # méthode systemd
Exemple
sudo shutdown +5   # éteint dans 5 minutes



 . Redémarrer le système
sudo reboot
sudo systemctl reboot
---

# 🎯 OBJECTIF

Avec ce guide, tu peux :

* Administrer un système Linux
* Gérer utilisateurs & permissions
* Diagnostiquer réseau et services
* Travailler comme un sysadmin junior

---

# 💡 CONSEIL FINAL

👉 Maîtrise en priorité :

* `ls`, `cd`, `chmod`, `chown`
* `ip`, `ping`
* `sudo`, `apt`
* `systemctl`

---

# 📌 Auteur

Projet personnel – apprentissage Linux & administration système 🚀
