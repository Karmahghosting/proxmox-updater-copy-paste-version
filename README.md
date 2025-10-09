# 🚀 HG-Hosting LXC Auto-Updater

Un script **ultra-performant** développé par **HG-Hosting** pour **Proxmox VE**, permettant de **mettre à jour automatiquement tous vos conteneurs LXC** (Ubuntu, Debian, Alpine, Fedora, Arch, CentOS, etc.) en une seule commande.  
Il détecte automatiquement le gestionnaire de paquets, lance les mises à jour en parallèle et redémarre les conteneurs si nécessaire.

---

## 🧠 Fonctionnalités

✅ Détection automatique du gestionnaire de paquets (`apt`, `apk`, `dnf`, `yum`, `pacman`, `zypper`, `xbps`, `opkg`, `emerge`)  
✅ Mises à jour complètes (`update`, `upgrade`, `autoremove`, `clean`)  
✅ Exécution parallèle (multithread configurable)  
✅ Démarrage et arrêt automatiques des CT inactifs  
✅ Résumé final avec statut global  
✅ Aucun paquet inutile, 100% bash natif  

---

## 🛠️ Installation

Copiez simplement le script dans votre hôte **Proxmox** 


## ⚡ Utilisation

Lancez simplement :

\`\`\`bash
./update_all_ct.sh
\`\`\`

Par défaut, 4 conteneurs seront mis à jour **en parallèle**.  
Vous pouvez changer ce nombre (exemple : 8 en parallèle) :

\`\`\`bash
./update_all_ct.sh 8
\`\`\`

---

## 🕒 Automatisation (CRON)

Pour planifier une mise à jour automatique chaque nuit à 3h :

\`\`\`bash
crontab -e
\`\`\`

Ajoutez la ligne suivante :

\`\`\`bash
0 3 * * * /root/update_all_ct.sh >/var/log/update_ct.log 2>&1
\`\`\`

---

## 🧩 Compatibilité

✅ Proxmox VE 7.x / 8.x  
✅ Tous les conteneurs LXC (Ubuntu, Debian, Alpine, Fedora, Arch, CentOS, Void, OpenWRT, Gentoo)  

---

## 💡 Astuce

Ajoutez une notification Discord, Telegram ou mail à la fin du script pour un suivi complet.  
Besoin d’aide ? Contactez **HG-Hosting** 💻

---

## 🏷️ Auteur

Développé avec ❤️ par **HG-Hosting**  
> “Automatisez intelligemment, administrez efficacement.”
