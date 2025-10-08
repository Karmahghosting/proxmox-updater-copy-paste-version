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

Copiez simplement le script dans votre hôte **Proxmox** :

```bash
nano /root/update_all_ct.sh
```

Collez le contenu du script :

\`\`\`bash
#!/bin/bash
set -euo pipefail
echo "--------------------------------------"
echo "  Update All LXC CT - HG-Hosting"
echo "--------------------------------------"
concurrency="${1:-4}"
update_cmd='
set -e
if command -v apt-get >/dev/null 2>&1; then
  export DEBIAN_FRONTEND=noninteractive
  apt-get update -y && apt-get dist-upgrade -y && apt-get autoremove -y && apt-get clean -y
elif command -v apk >/dev/null 2>&1; then
  apk update && apk upgrade -U --available
elif command -v dnf >/dev/null 2>&1; then
  dnf -y upgrade
elif command -v yum >/dev/null 2>&1; then
  yum -y update
elif command -v pacman >/dev/null 2>&1; then
  pacman -Syu --noconfirm
elif command -v zypper >/dev/null 2>&1; then
  zypper --non-interactive refresh && zypper --non-interactive update
elif command -v xbps-install >/dev/null 2>&1; then
  xbps-install -Syu
elif command -v opkg >/dev/null 2>&1; then
  opkg update && opkg upgrade
elif command -v emerge >/dev/null 2>&1; then
  emaint sync -a && emerge -uDU --with-bdeps=y @world --ask=n
else
  echo "No supported package manager found"
fi
'
run_update() {
  ct="$1"
  echo "CT $ct: starting"
  was_running=1
  if ! pct status "$ct" | grep -q running; then
    was_running=0
    pct start "$ct" >/dev/null
  fi
  if pct exec "$ct" -- bash -lc "$update_cmd"; then
    echo "CT $ct: updated"
  else
    echo "CT $ct: update failed"
  fi
  if [ "$was_running" -eq 0 ]; then
    pct stop "$ct" >/dev/null
    echo "CT $ct: stopped"
  fi
  echo "--------------------------------------"
}
pids=()
for ct in $(pct list | awk 'NR>1 {print $1}'); do
  while [ "$(jobs -r -p | wc -l)" -ge "$concurrency" ]; do sleep 0.5; done
  run_update "$ct" &
  pids+=($!)
done
fail=0
for p in "${pids[@]:-}"; do
  wait "$p" || fail=1
done
if [ "$fail" -eq 0 ]; then
  echo "All CT updates completed - HG-Hosting"
  exit 0
else
  echo "Some CT updates failed - HG-Hosting"
  exit 1
fi
\`\`\`

Rendez le script exécutable :

\`\`\`bash
chmod +x /root/update_all_ct.sh
\`\`\`

---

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
