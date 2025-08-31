# 🎯 Exercice Chapitre 2 : Installation Complète Environnement UdM

## 📋 Mission : Devenir un Expert Installation Frappe

### Contexte de la Mission

Vous êtes **[Votre Nom]**, développeur fraîchement diplômé qui vient d'être embauché par **Digital Solutions Cameroun**, une startup spécialisée dans la digitalisation des institutions publiques. Votre première mission : installer et configurer un environnement Frappe pour développer le système de gestion des requêtes de l'Université de Maroua.

**Contraintes Réalistes :**
- **Budget IT** : 300 000 FCFA pour matériel/hébergement
- **Délai** : 3 jours maximum
- **Expertise initiale** : Débutant Frappe, bases Linux
- **Connexion** : Orange Fibre 5 Mbps avec coupures occasionnelles

---

## 🎯 Partie A : Diagnostic et Préparation (45 minutes)

### Mission A1 : Audit Système Complet

#### Étape 1 : Inventaire Matériel
```bash path=null start=null
# Collectez et documentez ces informations système
echo "=== DIAGNOSTIC SYSTÈME UdM ==="
echo "Date : $(date)"
echo "Utilisateur : $USER"
echo ""

echo "=== SYSTÈME D'EXPLOITATION ==="
lsb_release -a

echo "=== RESSOURCES MATÉRIELLES ==="
echo "RAM Totale :"
free -h | grep "Mem:"

echo "Espace Disque :"
df -h | grep "/$"

echo "Processeur :"
nproc
cat /proc/cpuinfo | grep "model name" | head -1

echo "=== RÉSEAU ==="
ping -c 3 google.com | tail -3
```

#### Étape 2 : Vérification Versions Logicielles
```bash path=null start=null
echo "=== VERSIONS LOGICIELLES ==="

# Python (requis : 3.8+)
echo "Python :"
python3 --version 2>/dev/null || echo "❌ Python3 non installé"

# Node.js (requis : 14+)
echo "Node.js :"
node --version 2>/dev/null || echo "❌ Node.js non installé"

# Git (requis pour télécharger apps)
echo "Git :"
git --version 2>/dev/null || echo "❌ Git non installé"

# MariaDB/MySQL (requis : 10.3+)
echo "Base de données :"
mysql --version 2>/dev/null || echo "❌ MariaDB/MySQL non installé"
```

#### Documentation Attendue
Créez le fichier `diagnostic_udm_[votre_nom].md` avec tous les résultats et votre évaluation de "Prêt" ou "Prérequis manquants".

### Mission A2 : Plan d'Installation Personnalisé

Choisissez et justifiez votre stratégie d'installation :

**Option 1 : Machine Dédiée**
- ✅ Performance maximale
- ❌ Risque de conflits avec OS existant

**Option 2 : Machine Virtuelle**  
- ✅ Isolation complète
- ❌ Performance réduite (80%)

**Option 3 : Serveur Cloud**
- ✅ Accès distant, scalabilité
- ❌ Coût mensuel récurrent

**Documentez votre choix** avec justifications techniques et budgétaires.

---

## 🚀 Partie B : Installation Frappe Core (90 minutes)

### Mission B1 : Installation Méthode Easy Install

#### Script d'Installation Adapté Cameroun
```bash path=null start=null
#!/bin/bash
# Fichier : install_frappe_udm.sh
# Installation Frappe optimisée pour contexte camerounais

echo "🇨🇲 Installation Frappe Framework - Université de Maroua"
echo "Développé par : [Votre Nom]"
echo "Date : $(date)"
echo "================================================================"

# Fonction retry pour connexions instables
retry_command() {
    local max_attempts=3
    local delay=30
    local command="$1"
    
    for i in $(seq 1 $max_attempts); do
        echo "🔄 Tentative $i/$max_attempts : $command"
        if eval "$command"; then
            echo "✅ Succès !"
            return 0
        else
            if [ $i -lt $max_attempts ]; then
                echo "❌ Échec - Nouvelle tentative dans ${delay}s..."
                sleep $delay
            fi
        fi
    done
    
    echo "🚨 Échec définitif après $max_attempts tentatives"
    return 1
}

# Téléchargement script avec retry
echo "📥 Téléchargement script d'installation..."
retry_command "wget -O install-frappe.py https://raw.githubusercontent.com/frappe/bench/develop/install_scripts/install-frappe.py"

# Installation avec paramètres UdM
echo "🚀 Démarrage installation Frappe Framework..."
sudo python3 install-frappe.py \
  --production \
  --user frappe \
  --mysql-root-password "UdM_MySQL_2024!" \
  --admin-password "AdminUdM_2024!" \
  --bench-name frappe-bench \
  --site udm.localhost

echo "✅ Installation terminée ! Vérifiez les logs ci-dessus."
```

#### Exécution Installation avec Logging
```bash path=null start=null
# Création et exécution du script
chmod +x install_frappe_udm.sh
./install_frappe_udm.sh 2>&1 | tee installation_complete_udm.log

# Le fichier installation_complete_udm.log contient tout l'historique
# Temps estimé : 20-60 minutes selon connexion internet
```

### Mission B2 : Vérifications Post-Installation

#### Tests Services Système
```bash path=null start=null
# === VÉRIFICATION SERVICES ===
echo "=== STATUT SERVICES SYSTÈME ==="

# MariaDB (base de données)
sudo systemctl is-active mariadb && echo "✅ MariaDB : Actif" || echo "❌ MariaDB : Problème"

# Redis (cache)
sudo systemctl is-active redis && echo "✅ Redis : Actif" || echo "❌ Redis : Problème"

# Nginx (serveur web)
sudo systemctl is-active nginx && echo "✅ Nginx : Actif" || echo "❌ Nginx : Problème"

# Test connexion base de données
echo "=== TEST CONNEXION BASE ==="
mysql -u root -p"UdM_MySQL_2024!" -e "SHOW DATABASES;" | grep udm_localhost && echo "✅ Base UdM créée" || echo "❌ Base UdM manquante"
```

#### Tests Frappe Bench
```bash path=null start=null
# Changement vers répertoire bench
cd /home/frappe/frappe-bench

echo "=== VÉRIFICATION FRAPPE BENCH ==="

# Version Frappe installée
bench version

# Apps installées
echo "Apps disponibles :"
bench list-apps

# Sites créés
echo "Sites configurés :"
bench list-sites

# Test démarrage rapide
timeout 30s bench start || echo "Serveur démarre (normal en première fois)"
```

### Mission B3 : Résolution Problèmes Courants

Si vous rencontrez des erreurs, voici les solutions étape par étape :

#### Erreur : "Permission Denied" Bench
```bash path=null start=null
# Solution : Correction propriétaire fichiers
sudo chown -R frappe:frappe /home/frappe/frappe-bench
sudo chmod -R 755 /home/frappe/frappe-bench

# Ajout utilisateur au groupe approprié
sudo usermod -a -G frappe $USER
newgrp frappe
```

#### Erreur : "Port 8000 Already in Use"
```bash path=null start=null
# Identification processus utilisant le port
sudo netstat -tulpn | grep :8000

# Arrêt processus Frappe existant
pkill -f "frappe"

# Ou changement de port
bench set-config http_port 8001
```

---

## 🎓 Partie C : Création App UdM Personnalisée (60 minutes)

### Mission C1 : Création App avec Identité

#### Personnalisation Complète
```bash path=null start=null
# Création app avec votre identité
bench new-app gestion_udm_[votre_prenom]_[votre_nom]

# Questions interactives - Adaptez ces réponses :
App Title: Gestion UdM [Votre Prénom] - Système Requêtes Universitaires
App Description: Application de gestion digitale des requêtes administratives développée par [Votre Nom] pour l'Université de Maroua dans le cadre de la formation Frappe Framework Cameroun
App Publisher: [Votre Nom] - Développeur Frappe Certifié Cameroun
App Email: [votre.email@gmail.com]
App Icon: fa fa-university
App Color: #1e4d72
App License: MIT
```

#### Structure App et Configuration
```bash path=null start=null
# Exploration structure générée
cd apps/gestion_udm_[votre_prenom]_[votre_nom]
tree -L 3

# Édition fichier hooks.py pour personnalisation
nano gestion_udm_[votre_prenom]_[votre_nom]/hooks.py
```

#### Ajouts Configuration Cameroun
```python path=null start=null
# Ajouts spécifiques dans hooks.py

# Configuration timezone par défaut
boot_session = """
import frappe
frappe.defaults.set_global_default('time_zone', 'Africa/Douala')
frappe.defaults.set_global_default('date_format', 'dd/mm/yyyy')
frappe.defaults.set_global_default('currency', 'XAF')
"""

# Fixtures pour données de base Cameroun
fixtures = [
    "Country",
    "Currency", 
    "Language",
    {
        "dt": "Custom Field",
        "filters": [["name", "in", ["User-region_origine", "User-telephone_cameroun"]]]
    }
]

# Traductions françaises automatiques
auto_translate = {
    "User": "Utilisateur",
    "Email": "Email", 
    "Phone": "Téléphone",
    "Address": "Adresse"
}
```

### Mission C2 : Installation et Test App

#### Installation sur Site UdM
```bash path=null start=null
# Retour répertoire bench principal
cd ../../

# Installation app sur site UdM
bench --site udm.localhost install-app gestion_udm_[votre_prenom]_[votre_nom]

# Vérification succès installation
bench --site udm.localhost list-apps | grep gestion_udm

# Migration base de données si nécessaire
bench --site udm.localhost migrate

# Redémarrage complet
bench restart
```

#### Premier Module "Requêtes Étudiantes"
```bash path=null start=null
# Création module via console
bench --site udm.localhost console

# Dans console Python :
from frappe.modules import make_module
make_module("gestion_udm_[votre_prenom]_[votre_nom]", "Requêtes Étudiantes")

# Vérification création
import os
modules_path = "apps/gestion_udm_[votre_prenom]_[votre_nom]/gestion_udm_[votre_prenom]_[votre_nom]"
print("Modules créés :", os.listdir(modules_path))
exit()
```

### Mission C3 : Interface Web et Validation

#### Test Accès Complet
```bash path=null start=null
# Démarrage serveur développement
bench start

# Tests depuis terminal parallèle :
# Test page accueil
curl -I http://udm.localhost:8000
# Doit retourner : HTTP/1.1 200 OK

# Test API
curl http://udm.localhost:8000/api/method/frappe.auth.get_logged_user
# Doit retourner JSON avec informations utilisateur
```

**Tests Navigateur Obligatoires :**
1. **Accès** : http://udm.localhost:8000
2. **Connexion** : Administrator / AdminUdM_2024!
3. **Apps** : Vérifier votre app dans App Launcher
4. **Mobile** : Tester responsive (F12 → Device simulation)
5. **Déconnexion/Reconnexion** : Tester cycle complet

---

## 📊 Partie D : Challenges Avancés (Optionnel - 45 minutes)

### Challenge D1 : Multi-Sites pour Agence

#### Configuration 3 Sites Clients
```bash path=null start=null
# Simulation société "Frappe Solutions [Votre Nom]"
# Créez 3 sites pour clients différents :

# Site 1 : École Primaire Melen
bench new-site ecole-melen.localhost --admin-password "EcoleMelen2024!"

# Site 2 : Clinique Ngoa Ekélé  
bench new-site clinique-ngoa.localhost --admin-password "CliniqueNgoa2024!"

# Site 3 : Garage Auto Bastos
bench new-site garage-bastos.localhost --admin-password "GarageBastos2024!"

# Installation apps appropriées
bench --site ecole-melen.localhost install-app erpnext        # ERP éducation
bench --site clinique-ngoa.localhost install-app erpnext     # ERP santé
bench --site garage-bastos.localhost install-app erpnext     # ERP automobile
```

#### Configuration DNS Local
```bash path=null start=null
# Configuration /etc/hosts pour tests
sudo tee -a /etc/hosts << EOF
127.0.0.1 ecole-melen.localhost
127.0.0.1 clinique-ngoa.localhost  
127.0.0.1 garage-bastos.localhost
EOF

# Test résolution DNS
ping -c 1 ecole-melen.localhost
ping -c 1 clinique-ngoa.localhost
ping -c 1 garage-bastos.localhost
```

### Challenge D2 : Optimisation Performance

#### Monitoring Ressources
```bash path=null start=null
# Installation outils monitoring
sudo apt install -y htop iotop nethogs

# Monitoring pendant démarrage Frappe
htop &                    # CPU/RAM en temps réel
iotop &                   # Activité disque
nethogs &                 # Activité réseau

# Démarrage Frappe avec monitoring
bench start

# Documentez :
# - Consommation RAM au démarrage
# - Temps de démarrage complet
# - Processus les plus gourmands
```

#### Optimisation Configuration
```bash path=null start=null
# Configuration allégée pour votre configuration
bench set-config http_timeout 120
bench set-config socketio_port 9000

# Optimisation base de données
bench --site udm.localhost mariadb
# Dans MariaDB, exécutez :
OPTIMIZE TABLE `tabDocType`;
ANALYZE TABLE `tabUser`;
```

### Challenge D3 : Sécurité Avancée

#### Configuration SSL Développement
```bash path=null start=null
# Génération certificat auto-signé pour tests
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout udm.localhost.key \
  -out udm.localhost.crt \
  -subj "/C=CM/ST=Extreme-Nord/L=Maroua/O=Universite de Maroua/CN=udm.localhost"

# Configuration Nginx HTTPS
sudo nano /etc/nginx/sites-available/udm-ssl
```

```nginx path=null start=null
# Configuration SSL pour développement
server {
    listen 443 ssl;
    server_name udm.localhost;
    
    ssl_certificate /path/to/udm.localhost.crt;
    ssl_certificate_key /path/to/udm.localhost.key;
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

---

## 📝 Grille d'Évaluation Détaillée

### 🥉 Niveau Débutant (70-79 points)

#### Installation de Base (50 points)
- [ ] **Diagnostic système complet** (10 pts)
- [ ] **Installation Frappe réussie** (25 pts) 
- [ ] **Interface web accessible** (15 pts)

#### Documentation (20 points)
- [ ] **Rapport installation structuré** (10 pts)
- [ ] **Screenshots étapes clés** (10 pts)

**Feedback Débutant :**
- ✅ Vous maîtrisez l'installation basique Frappe
- 🎯 **Focus Chapitre 3** : Interface et concepts DocType
- 📚 **Recommandation** : Répétez l'installation sur VM pour consolider

### 🥈 Niveau Intermédiaire (80-89 points)

#### Tout Niveau Débutant + (70 points)

#### Configuration Avancée (15 points)
- [ ] **App personnalisée créée et installée** (8 pts)
- [ ] **Services système configurés** (4 pts)  
- [ ] **Tests sauvegarde/restauration** (3 pts)

**Feedback Intermédiaire :**
- ✅ Vous maîtrisez l'écosystème Frappe complet
- 🎯 **Prêt pour** : Développement DocTypes avancés
- 📚 **Recommandation** : Explorez la documentation API

### 🥇 Niveau Expert (90-100 points)

#### Tout Niveau Intermédiaire + (85 points)

#### Maîtrise Complète (15 points)
- [ ] **Challenge multi-sites réussi** (5 pts)
- [ ] **Optimisations performance appliquées** (5 pts)
- [ ] **Configuration SSL fonctionnelle** (3 pts)
- [ ] **Troubleshooting autonome documenté** (2 pts)

**Feedback Expert :**
- ✅ Vous êtes prêt pour des projets professionnels
- 🎯 **Capable de** : Conseiller d'autres développeurs
- 📚 **Prochaine étape** : Contribution open source Frappe

---

## 🛠️ Livrables Obligatoires

### 1. Documentation Technique

#### Fichier : `rapport_installation_udm_[votre_nom].md`
```markdown path=null start=null
# Rapport Installation Frappe UdM - [Votre Nom]
Date : [Date installation]
Durée totale : [XX] heures

## 1. Configuration Système
- **OS** : [Ubuntu version]
- **RAM** : [Total/Utilisée]
- **Disque** : [Espace utilisé Frappe]
- **CPU** : [Nombre cœurs]

## 2. Méthode Installation Choisie
- **Approche** : [Easy Install / Manuelle / Hybride]
- **Justification** : [Pourquoi ce choix]
- **Adaptations** : [Modifications pour contexte camerounais]

## 3. Problèmes Rencontrés et Solutions
### Problème 1 : [Titre]
- **Description** : [Détail erreur]
- **Solution appliquée** : [Commandes utilisées]
- **Temps résolution** : [Minutes]

### Problème 2 : [Titre]
[Même structure...]

## 4. Configuration Finale
- **Sites créés** : [Liste avec mots de passe]
- **Apps installées** : [frappe, gestion_udm_xxx]
- **Services actifs** : [nginx, mariadb, redis]

## 5. Tests Validation
- [ ] Interface web accessible http://udm.localhost:8000
- [ ] Connexion Administrator fonctionnelle
- [ ] App personnalisée visible dans App Launcher
- [ ] Responsive mobile testé
- [ ] Sauvegarde/restauration testée

## 6. Performance Observée
- **Temps démarrage** : [Secondes]
- **RAM utilisée** : [GB]
- **Temps réponse interface** : [Millisecondes]

## 7. Prochaines Étapes
- **Objectif Chapitre 3** : [Votre objectif personnel]
- **Questions en suspens** : [Points à clarifier]
```

### 2. Logs et Scripts

#### Fichiers à Conserver :
- `installation_complete_udm.log` : Log complet installation
- `install_frappe_udm.sh` : Votre script personnalisé
- `diagnostic_udm_[votre_nom].md` : Audit système initial

### 3. Screenshots Interface

#### Captures Obligatoires :
1. **Diagnostic système** : Commande `free -h` et `df -h`
2. **Installation en cours** : Terminal pendant téléchargements
3. **Page connexion Frappe** : Interface login udm.localhost
4. **Dashboard Admin** : Interface après connexion réussie
5. **App Launcher** : Votre app visible dans la liste
6. **Version mobile** : Interface responsive sur smartphone

---

## 🏆 Bonus : Défis pour Futurs Entrepreneurs

### Défi Business 1 : Chiffrage Client Réel

**Scénario :** L'**École Supérieure de Commerce de Douala** (2 500 étudiants) vous contacte pour digitaliser leur gestion administrative.

**Mission :** Chiffrez le projet complet :
- Analyse besoins (nombre jours consultant)
- Développement (nombre DocTypes estimés)  
- Formation (nombre utilisateurs)
- Hébergement (configuration serveur)
- Maintenance (support 12 mois)

**Livrable :** Devis détaillé avec prix en FCFA.

### Défi Technique 2 : Installation Serveur Production

**Mission :** Installez Frappe sur VPS réel (DigitalOcean/Vultr) avec :
- Domaine .cm acheté
- SSL Let's Encrypt configuré
- Backup automatique quotidien
- Monitoring avec alertes email

**Budget :** Maximum 50 000 FCFA pour 3 mois

### Défi Innovation 3 : Script Installation "One-Click"

**Mission :** Créez un script bash qui :
- Détecte automatiquement l'OS (Ubuntu/Debian/CentOS)
- Adapte l'installation selon RAM disponible
- Configure optimisations Cameroun automatiquement
- Génère rapport post-installation

**Nom :** `frappe_install_cameroun_[votre_nom].sh`

---

## ✅ Validation et Certification

### Auto-Évaluation Finale

Cochez tous les éléments que vous avez accomplis :

#### ✅ Compétences Techniques Acquises
- [ ] Installation Frappe sur Ubuntu réussie
- [ ] Configuration optimisée pour ressources limitées
- [ ] App personnalisée créée et fonctionnelle
- [ ] Bench commands maîtrisés (start, migrate, backup)
- [ ] Troubleshooting autonome des erreurs courantes

#### ✅ Compétences Business Développées  
- [ ] Compréhension architecture multi-sites
- [ ] Estimation coûts hébergement/maintenance
- [ ] Vision opportunités marché camerounais
- [ ] Documentation client professionnelle

#### ✅ Préparation Chapitre 3
- [ ] Environnement stable et opérationnel
- [ ] App UdM prête pour premiers DocTypes
- [ ] Motivation au maximum pour continuer ! 🚀

### Score Final

**90-100 points** : 🏆 **Expert Installation** - Prêt pour consultance clients  
**80-89 points** : ⭐ **Développeur Confirmé** - Prêt projets complexes  
**70-79 points** : 👍 **Bases Solides** - Prêt Chapitre 3  
**< 70 points** : 🔄 **À Reprendre** - Recommencez avec support communauté  

---

## 🎉 Ressources Support et Communauté

### 🆘 En Cas de Blocage

#### Support Technique Immédiat
- **Discord Frappe Cameroun** : discord.gg/frappe-cameroun
- **WhatsApp DevCameroun** : +237 6XX XX XX XX
- **Email Support** : support@frappe-cameroun.com
- **Forum Officiel** : discuss.erpnext.com

#### Documentation Complémentaire
- **Bench Guide** : frappeframework.com/docs/user/en/bench
- **Ubuntu Troubleshooting** : doc.ubuntu-fr.org
- **MariaDB Config** : mariadb.com/kb/en/server-system-variables

### 🤝 Entraide Communautaire

#### Partage d'Expérience
- **GitHub** : Partagez vos scripts d'installation optimisés
- **Blog Personnel** : Documentez vos solutions aux erreurs rencontrées
- **Mentoring** : Aidez les développeurs qui suivent après vous

> 💪 **Message d'Encouragement**  
> Félicitations ! Vous venez de franchir l'étape la plus technique du livre. L'installation Frappe est réputée complexe, mais vous l'avez maîtrisée dans le contexte camerounais. Cette compétence vous distingue déjà de 90% des développeurs locaux !

---

*Prêt pour le Chapitre 3 : Premiers Pas - Interface et Concepts* 🚀
