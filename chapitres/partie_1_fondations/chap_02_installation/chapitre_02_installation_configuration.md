# Chapitre 2 : Installation et Configuration

*"Le voyage de mille lieues commence par un premier pas... et une installation réussie !"* - Proverbe adapté

---

## 🎯 Objectifs d'Apprentissage

À la fin de ce chapitre, vous serez capable de :

✅ **Installer Frappe Framework** sur Ubuntu avec optimisations adaptées au contexte camerounais  
✅ **Configurer un environnement de développement** robuste malgré des ressources limitées  
✅ **Créer votre première app** "Gestion UdM" avec l'outil bench  
✅ **Résoudre les erreurs courantes** d'installation rencontrées au Cameroun  
✅ **Optimiser la configuration** pour les connexions internet instables  

**⏱️ Durée estimée :** 6-8 heures (réparties sur 2-3 jours)  
**💡 Prérequis :** Chapitre 1 terminé, bases Linux/Ubuntu  
**🛠️ Matériel :** PC 4GB RAM, connexion internet, 50GB disque libre  

---

## 🌟 Introduction : Démarrer dans les Conditions Réelles

### 🇨🇲 Le Défi de Jean-Baptiste Ngono

Jean-Baptiste Ngono, 23 ans, étudiant en Licence 3 Informatique à l'Université de Yaoundé I, rêve de créer sa startup tech. Son budget est serré : PC d'occasion à 200 000 FCFA, connexion Orange Fibre à 15 000 FCFA par mois, et des coupures d'électricité régulières dues aux délestages ENEO.

"Comment puis-je installer Frappe Framework dans ces conditions ?" se demande-t-il, découragé par la documentation officielle qui recommande 8GB de RAM et une connexion stable.

### Les Problématiques Réelles du Développeur Camerounais

Ce chapitre adresse les défis concrets auxquels vous faites face :

- **Matériel Modeste** : Installation sur 4GB RAM au lieu des 8GB recommandés
- **Connexions Instables** : Configuration pour résister aux coupures ENEO/AES-SONEL
- **Budget Limité** : Solutions optimisées pour VPS low-cost
- **Support Français** : Documentation et troubleshooting en français
- **Contexte Local** : Exemples avec noms, entreprises et montants camerounais

### Plan de ce Chapitre

1. **Préparation Ubuntu** : Choix et optimisation système
2. **Installation Frappe** : Méthodes adaptées au contexte local
3. **Première App UdM** : Création de votre application universitaire
4. **Multi-Sites** : Architecture pour société de services
5. **Troubleshooting** : Solutions aux erreurs typiques camerounaises
6. **Production** : Configuration déploiement budget limité

À la fin de ce chapitre, vous aurez un environnement Frappe opérationnel, optimisé pour le Cameroun, et prêt pour développer l'application de gestion des requêtes de l'Université de Maroua.

---

## 2.1 Préparation Système Ubuntu

### 🇨🇲 2.1.1 Choix Distribution Ubuntu pour le Cameroun

#### Pourquoi Ubuntu 20.04 LTS ?

Ubuntu 20.04 LTS (Long Term Support) est le choix optimal pour le développeur camerounais :

- **Support 5 ans garantis** : Stabilité cruciale pour projets long terme
- **Documentation française** : Communauté Ubuntu-fr très active
- **Compatible matériel varié** : Fonctionne sur PC anciens couramment utilisés
- **Écosystème local** : Large communauté Ubuntu Cameroun pour support

#### Alternatives selon Votre Contexte

**Option 1 : Ubuntu Desktop (Recommandé pour Débutants)**
```bash path=null start=null
# Ubuntu Desktop avec interface graphique
# Idéal pour : Formations, développement, démonstrations
# RAM requise : 4GB minimum
# Avantages : Interface familière, outils graphiques
# Téléchargement : ubuntu-20.04.6-desktop-amd64.iso (2.8 GB)
```

**Option 2 : Ubuntu Server (Pour Experts)**
```bash path=null start=null
# Ubuntu Server en ligne de commande uniquement
# Idéal pour : Serveurs production, experts Linux
# RAM requise : 2GB minimum
# Avantages : Performance maximale, consommation réduite
# Téléchargement : ubuntu-20.04.6-server-amd64.iso (1.2 GB)
```

**Option 3 : WSL2 sur Windows (Contraintes IT)**
```bash path=null start=null
# Ubuntu sur Windows Subsystem for Linux
# Idéal pour : Contraintes IT entreprise/université
# Performance : 80% du natif
# Avantages : Garde Windows pour autres logiciels
# Installation : Microsoft Store → Ubuntu 20.04
```

### 🛠️ 2.1.2 Installation Ubuntu (3 Scénarios Réalistes)

#### Scénario A : Machine Dédiée (Performance Optimale)

**Préparation Installation :**
1. **Sauvegardez vos données** importantes sur disque externe
2. **Créez une clé USB bootable** avec Rufus (Windows) ou dd (Linux)
3. **Vérifiez compatibilité matériel** : ubuntu.com/certification

**Partitionnement Recommandé pour Frappe :**
```bash path=null start=null
# Schéma partitions pour disque 500GB
/boot          500 MB   (système de démarrage)
/              50 GB    (système Ubuntu)
/home          100 GB   (données utilisateur)
/opt/frappe    300 GB   (environnements Frappe)
swap           8 GB     (mémoire virtuelle)
# Reste libre pour extensions futures
```

#### Scénario B : Machine Virtuelle (Budget Serré)

**Configuration VirtualBox Optimisée Cameroun :**
```bash path=null start=null
# Paramètres VM recommandés
Nom : Ubuntu-frappe
RAM : 4096 MB (sur machine hôte 8GB minimum)
Disque : 50 GB (allocation dynamique)
CPU : 2 cœurs
Réseau : Bridge (accès réseau local)
3D : Désactivé (économie ressources)

# Optimisations post-installation
sudo apt install virtualbox-guest-additions-iso
sudo usermod -a -G vboxsf $USER  # Partage dossiers
```

> 💡 **Astuce Camerounaise**  
> Beaucoup d'étudiants utilisent des PC partagés (cybercafés, salles informatiques). VirtualBox permet d'avoir son environnement portable sur clé USB externe.

#### Scénario C : Cloud Ubuntu (Connexion Stable)

**Hébergeurs Recommandés pour le Cameroun :**

| Hébergeur | Prix/Mois | RAM | Localisation | Latence |
|-----------|-----------|-----|--------------|---------|
| **DigitalOcean** | 12k FCFA | 2GB | Singapour | ~180ms |
| **Vultr** | 9k FCFA | 2GB | Afrique du Sud | ~150ms |
| **AWS Lightsail** | 6k FCFA | 1GB | Europe | ~200ms |
| **Linode** | 10k FCFA | 2GB | Europe | ~190ms |

**Script de Configuration Rapide Cloud :**
```bash path=null start=null
#!/bin/bash
# Script : setup-cloud-cameroun.sh
# Configuration initiale serveur cloud pour développeur camerounais

# Mise à jour système
sudo apt update && sudo apt upgrade -y

# Configuration timezone Cameroun
sudo timedatectl set-timezone Africa/Douala

# Installation outils essentiels
sudo apt install -y curl wget git vim nano htop unzip

# Configuration sécuritaire de base
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 8000    # Port développement Frappe
sudo ufw allow 80      # HTTP
sudo ufw allow 443     # HTTPS

echo "✅ Serveur cloud configuré pour développement Frappe Framework !"
```

### ⚙️ 2.1.3 Configuration Post-Installation

#### Optimisations Système de Base

**Updates et Sécurité :**
```bash path=null start=null
# Mise à jour complète du système
sudo apt update && sudo apt upgrade -y

# Installation des outils indispensables
sudo apt install -y \
    curl wget git vim nano htop \
    build-essential software-properties-common \
    apt-transport-https ca-certificates gnupg lsb-release

# Configuration du pare-feu basique
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 8000   # Port développement Frappe
sudo ufw status       # Vérification
```

#### Optimisations Spécifiques Cameroun

**Configuration Réseau pour Connexions Instables :**
```bash path=null start=null
# Optimisation TCP pour connexions intermittentes
echo 'net.ipv4.tcp_keepalive_time = 600' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_keepalive_intvl = 60' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_keepalive_probes = 3' | sudo tee -a /etc/sysctl.conf

# Application des modifications
sudo sysctl -p
```

**Cache APT pour Économiser la Bande Passante :**
```bash path=null start=null
# Conservation des packages téléchargés (réinstallation rapide)
echo 'APT::Keep-Downloaded-Packages "true";' | sudo tee -a /etc/apt/apt.conf.d/01keep-debs

# Configuration timeout réseau (connexions lentes)
echo 'Acquire::http::Timeout "120";' | sudo tee -a /etc/apt/apt.conf.d/99timeout
echo 'Acquire::https::Timeout "120";' | sudo tee -a /etc/apt/apt.conf.d/99timeout
```

**Configuration Timezone et Locale :**
```bash path=null start=null
# Timezone Cameroun (UTC+1)
sudo timedatectl set-timezone Africa/Douala

# Support français complet
sudo locale-gen fr_FR.UTF-8
sudo update-locale LANG=fr_FR.UTF-8

# Vérification
timedatectl status
locale
```

> ⚠️ **Attention - Erreur Courante**  
> Ne configurez pas la timezone "Africa/Yaounde" qui n'existe pas. Utilisez "Africa/Douala" qui couvre tout le Cameroun.

---

## 2.2 Installation Frappe Framework

### 🚀 2.2.1 Installation Easy Install (Méthode Recommandée)

#### Script Automatisé Adapté au Cameroun

L'installation "Easy Install" est la méthode recommandée pour débuter. Voici comment l'adapter à notre contexte :

```bash path=null start=null
# Téléchargement du script d'installation officiel
wget https://raw.githubusercontent.com/frappe/bench/develop/install_scripts/install-frappe.py

# Vérification intégrité du script téléchargé
ls -la install-frappe.py
head -20 install-frappe.py  # Aperçu du contenu
```

**Installation avec Options Cameroun :**
```bash path=null start=null
# Installation complète avec paramètres adaptés
sudo python3 install-frappe.py \
  --production \
  --user frappe-user \
  --mysql-root-password "MotDePasseUdM2024!" \
  --admin-password "AdminUdM2024!" \
  --bench-name frappe-bench \
  --site udm.localhost

# Le script va automatiquement :
# 1. Installer toutes les dépendances (Python, Node.js, MariaDB, Redis)
# 2. Créer l'utilisateur frappe-user
# 3. Configurer l'environnement bench
# 4. Créer le premier site udm.localhost
```

#### Configuration Spéciale Ressources Limitées

Créons un script personnalisé pour optimiser l'installation sur matériel modeste :

```python path=null start=null
#!/usr/bin/env python3
# Fichier : frappe_install_cameroun.py
"""
Script d'installation Frappe optimisé pour le contexte camerounais
- Matériel modeste (4GB RAM)
- Connexions instables
- Budget limité
"""

import os
import subprocess
import psutil

def verifier_prerequis():
    """Vérification des prérequis système pour installation Frappe"""
    
    # Vérification RAM disponible
    ram_gb = psutil.virtual_memory().total / (1024**3)
    if ram_gb < 3.5:
        print("⚠️  ATTENTION : RAM insuffisante")
        print(f"   Détecté : {ram_gb:.1f} GB")
        print("   Minimum : 4 GB recommandé")
        return False
    
    # Vérification espace disque
    disk_gb = psutil.disk_usage('/').free / (1024**3)
    if disk_gb < 40:
        print("⚠️  ATTENTION : Espace disque insuffisant")
        print(f"   Disponible : {disk_gb:.1f} GB")
        print("   Minimum : 50 GB recommandé")
        return False
    
    print("✅ Prérequis système validés")
    return True

def optimiser_pour_cameroun():
    """Optimisations spécifiques contexte camerounais"""
    
    # Calcul workers optimal selon RAM disponible
    cpu_count = os.cpu_count()
    ram_gb = psutil.virtual_memory().total / (1024**3)
    
    # Formule adaptée : moins de workers si moins de RAM
    if ram_gb < 6:
        workers = max(1, cpu_count // 2)
    else:
        workers = cpu_count
    
    # Configuration MySQL économique
    mysql_config = {
        'innodb_buffer_pool_size': f'{int(ram_gb * 0.25)}G',  # 25% de la RAM
        'max_connections': 50 if ram_gb < 6 else 100,
        'query_cache_size': '32M'
    }
    
    print(f"🔧 Configuration optimisée :")
    print(f"   Workers Gunicorn : {workers}")
    print(f"   MySQL Buffer Pool : {mysql_config['innodb_buffer_pool_size']}")
    
    return workers, mysql_config

def installer_avec_retry(commande, max_tentatives=3):
    """Exécution commande avec retry automatique (connexions instables)"""
    
    for tentative in range(max_tentatives):
        try:
            print(f"🔄 Tentative {tentative + 1}/{max_tentatives} : {commande}")
            result = subprocess.run(commande, shell=True, check=True, capture_output=True, text=True)
            print("✅ Succès !")
            return result.stdout
        except subprocess.CalledProcessError as e:
            print(f"❌ Échec tentative {tentative + 1}")
            if tentative < max_tentatives - 1:
                print("⏳ Nouvelle tentative dans 30 secondes...")
                time.sleep(30)
            else:
                print(f"🚨 Échec définitif : {e.stderr}")
                raise

if __name__ == "__main__":
    print("🇨🇲 Installation Frappe Framework - Version Cameroun")
    print("=" * 60)
    
    if verifier_prerequis():
        workers, mysql_config = optimiser_pour_cameroun()
        print("🚀 Démarrage installation adaptée...")
    else:
        print("❌ Prérequis non satisfaits. Arrêt.")
        exit(1)
```

### 🔧 2.2.2 Installation Manuelle (Contrôle Total)

Pour un contrôle total sur l'installation, procédons étape par étape :

#### Étape 1 : Installation des Prérequis

**Python 3.8+ (déjà présent sur Ubuntu 20.04) :**
```bash path=null start=null
# Vérification version Python
python3 --version
# Output attendu : Python 3.8.10

# Installation pip et outils Python
sudo apt install -y python3-pip python3-venv python3-dev

# Vérification pip
pip3 --version
```

**Node.js 16+ et Yarn :**
```bash path=null start=null
# Ajout du repository NodeSource officiel
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -

# Installation Node.js
sudo apt-get install -y nodejs

# Vérification Node.js et npm
node --version    # v16.20.2
npm --version     # 8.19.4

# Installation Yarn (gestionnaire de packages moderne)
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install yarn

# Vérification Yarn
yarn --version    # 1.22.19
```

#### Étape 2 : MariaDB Configuration Optimisée

**Installation MariaDB :**
```bash path=null start=null
# Installation serveur MariaDB
sudo apt install -y mariadb-server mariadb-client

# Sécurisation installation (IMPORTANT !)
sudo mysql_secure_installation
# Répondez :
# - Set root password? Y → MotDePasseUdM2024!
# - Remove anonymous users? Y
# - Disallow root login remotely? Y  
# - Remove test database? Y
# - Reload privilege tables? Y
```

**Configuration Optimisée Cameroun :**
```sql path=null start=null
-- Fichier : /etc/mysql/mariadb.conf.d/50-server-cameroun.cnf

[server]
# === OPTIMISATIONS MÉMOIRE (RAM 4GB) ===
innodb_buffer_pool_size = 1G
innodb_log_file_size = 256M
innodb_log_buffer_size = 64M

# === OPTIMISATIONS CONNEXIONS INSTABLES ===
wait_timeout = 600
interactive_timeout = 600
connect_timeout = 60

# === SUPPORT UTF8 COMPLET (caractères français) ===
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

# === PERFORMANCES REQUÊTES ===
query_cache_type = 1
query_cache_size = 128M
query_cache_limit = 2M

# === SÉCURITÉ DE BASE ===
bind-address = 127.0.0.1
skip-networking = 0
```

**Application de la Configuration :**
```bash path=null start=null
# Redémarrage MariaDB avec nouvelle configuration
sudo systemctl restart mariadb

# Vérification statut
sudo systemctl status mariadb

# Test connexion avec nouveau mot de passe
mysql -u root -p
# Entrez : MotDePasseUdM2024!
```

#### Étape 3 : Redis et Nginx

**Installation Redis (Cache et Sessions) :**
```bash path=null start=null
# Installation Redis serveur
sudo apt install -y redis-server

# Configuration allégée pour RAM limitée
sudo nano /etc/redis/redis.conf

# Modifications importantes :
# maxmemory 512mb
# maxmemory-policy allkeys-lru
# save 900 1    # Sauvegarde toutes les 15 min si 1+ changements

# Redémarrage avec nouvelle configuration
sudo systemctl restart redis-server
sudo systemctl enable redis-server

# Test Redis
redis-cli ping
# Output attendu : PONG
```

**Installation Nginx (Serveur Web) :**
```bash path=null start=null
# Installation Nginx
sudo apt install -y nginx

# Activation et démarrage
sudo systemctl enable nginx
sudo systemctl start nginx

# Test installation
curl http://localhost
# Doit afficher la page d'accueil Nginx
```

### ⚡ 2.2.3 Bench : L'Outil Central de Gestion

#### Installation Bench

```bash path=null start=null
# Installation bench depuis PyPI
pip3 install frappe-bench

# Ajout au PATH si nécessaire
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
source ~/.bashrc

# Vérification installation
bench --version
# Output attendu : 5.x.x
```

#### Création Premier Environnement UdM

```bash path=null start=null
# Création environnement bench pour UdM
bench init frappe-bench --frappe-branch version-14

# Changement dans le répertoire créé
cd frappe-bench

# Vérification structure créée
ls -la
# Doit contenir : apps/, sites/, config/, logs/, etc.
```

**Création Premier Site UdM :**
```bash path=null start=null
# Création site de développement
bench new-site udm.localhost \
  --admin-password "AdminUdM2024!" \
  --mariadb-root-password "MotDePasseUdM2024!"

# Configuration site comme site par défaut
bench use udm.localhost

# Démarrage serveur de développement
bench start
```

> 💡 **Astuce Camerounaise**  
> Utilisez toujours des mots de passe forts mais mémorisables. "AdminUdM2024!" combine l'acronyme de votre projet, l'année et un caractère spécial.

#### Commandes Bench Essentielles à Maîtriser

**Commandes Quotidiennes Développeur :**
```bash path=null start=null
# === GESTION SERVEUR ===
bench start                    # Démarrer serveur développement (port 8000)
bench restart                  # Redémarrer tous les services
bench stop                     # Arrêter serveur

# === GESTION BASE DE DONNÉES ===
bench migrate                  # Appliquer migrations en attente
bench clear-cache             # Vider cache (résout beaucoup de bugs !)
bench restore database.sql    # Restaurer sauvegarde

# === GESTION APPS ===
bench update                  # Mettre à jour Frappe + apps installées
bench backup                  # Sauvegarder site actuel
bench list-apps              # Lister apps installées

# === GESTION SITES ===
bench use nom-site.localhost  # Changer site actif
bench drop-site nom-site     # Supprimer site (DANGER !)
```

**Commandes Configuration Avancée :**
```bash path=null start=null
# === CONFIGURATION SYSTÈME ===
bench set-config key value              # Configuration globale
bench enable-scheduler                  # Activer tâches automatiques  
bench doctor                           # Diagnostic santé système

# === DÉVELOPPEMENT ===
bench watch                           # Auto-reload pendant développement
bench console                         # Console Python interactive
bench execute "from frappe import get_all; print(get_all('User'))"

# === PRODUCTION ===
bench setup production frappe-user    # Configuration production complète
bench setup nginx                     # Configuration Nginx
bench setup supervisor               # Configuration Supervisor
```

---

## 2.3 Création de Votre Première App "Gestion UdM"

### 🎓 2.3.1 Initialisation App Universitaire

#### Création Interactive de l'App

```bash path=null start=null
# Depuis votre répertoire frappe-bench
bench new-app gestion_udm

# Le système vous pose des questions interactives
# Voici les réponses recommandées pour notre projet :
```

**Questions et Réponses Types :**
```bash path=null start=null
App Title [Gestion Udm]: Gestion UdM - Système Requêtes Étudiantes
App Description: Solution digitale pour la gestion des requêtes administratives des étudiants de l'Université de Maroua
App Publisher [Frappe]: Frappe Cameroun Community  
App Email [dev@example.com]: dev@frappe-cameroun.com
App Icon [octicon octicon-file-directory]: fa fa-graduation-cap
App Color [grey]: blue
App License [mit]: MIT
```

#### Structure de l'App Générée

```bash path=null start=null
# Exploration de la structure créée
cd apps/gestion_udm
tree -L 3

# Structure type :
gestion_udm/
├── gestion_udm/
│   ├── __init__.py                    # Package Python
│   ├── hooks.py                       # Configuration principale
│   ├── modules.txt                    # Liste des modules fonctionnels
│   ├── patches.txt                    # Scripts de migration
│   ├── config/
│   │   ├── desktop.py                 # Configuration bureau Desk
│   │   └── docs.py                    # Configuration documentation
│   └── gestion_udm/
│       ├── __init__.py
│       └── doctype/                   # Répertoire futur DocTypes
├── setup.py                          # Configuration package Python
├── requirements.txt                   # Dépendances Python
├── README.md                         # Documentation projet
└── license.txt                       # Licence MIT
```

#### Analyse Fichier hooks.py

```python path=/home/erpnext/Documents/frappe_livre_formation/apps/gestion_udm/gestion_udm/hooks.py start=1
# Fichier généré automatiquement avec nos paramètres
from . import __version__ as app_version

app_name = "gestion_udm"
app_title = "Gestion UdM"
app_publisher = "Frappe Cameroun Community"
app_description = "Solution digitale pour la gestion des requêtes administratives étudiantes"
app_icon = "fa fa-graduation-cap"
app_color = "blue"
app_email = "dev@frappe-cameroun.com"
app_license = "MIT"

# Application Version (automatique)
app_version = app_version

# Modules de l'application (à compléter)
# modules = []

# Configuration Interface Utilisateur
# ========================================

# CSS personnalisé pour thème UdM
app_include_css = [
    "/assets/gestion_udm/css/udm-theme.css"
]

# JavaScript personnalisé
app_include_js = [
    "/assets/gestion_udm/js/udm-utils.js"
]

# Traductions françaises (importante pour Cameroun)
fixtures = [
    "Language",
    "Translation"
]

# Configuration régionale par défaut
app_include_css = [
    "/assets/gestion_udm/css/cameroun-localization.css"
]
```

### 📦 2.3.2 Installation App sur Site

#### Installation et Premier Test

```bash path=null start=null
# Retour dans le répertoire bench principal
cd ../..   # Revenir à frappe-bench/

# Installation de notre app sur le site UdM
bench --site udm.localhost install-app gestion_udm

# Vérification installation réussie
bench --site udm.localhost list-apps
# Output attendu :
# frappe        (Framework core)
# gestion_udm   (Notre app !)

# Redémarrage pour prise en compte
bench restart
```

#### Premier Accès Interface

```bash path=null start=null
# Démarrage serveur développement
bench start

# Dans votre navigateur, accédez à :
# http://udm.localhost:8000
# ou
# http://localhost:8000

# Connexion avec :
# Utilisateur : Administrator  
# Mot de passe : AdminUdM2024!
```

### 🎨 2.3.3 Customisation Interface Camerounaise

#### Création Module "Administration Étudiante"

```bash path=null start=null
# Création du premier module de notre app
# Depuis frappe-bench/

bench --site udm.localhost console

# Dans la console Python Frappe :
```

```python path=null start=null
# Création module via console Frappe
from frappe.modules import make_module

# Création module Administration Étudiante
make_module("gestion_udm", "Administration Étudiante")

# Vérification création
import os
os.listdir("apps/gestion_udm/gestion_udm")
# Doit contenir : administration_etudiante/
```

#### Configuration Thème UdM

```css path=null start=null
/* Fichier : apps/gestion_udm/gestion_udm/public/css/udm-theme.css */

/* === COULEURS UNIVERSITÉ DE MAROUA === */
:root {
    --udm-primary: #1e4d72;      /* Bleu institutionnel UdM */
    --udm-secondary: #f39c12;     /* Orange accent */
    --udm-success: #27ae60;       /* Vert validation */
    --udm-danger: #e74c3c;        /* Rouge erreur */
    --udm-background: #f8f9fa;    /* Fond clair */
}

/* Personnalisation barre de navigation */
.navbar {
    background-color: var(--udm-primary) !important;
}

.navbar-brand {
    color: white !important;
    font-weight: bold;
}

/* Couleurs boutons principaux */
.btn-primary {
    background-color: var(--udm-primary);
    border-color: var(--udm-primary);
}

.btn-primary:hover {
    background-color: #163a54;
    border-color: #163a54;
}

/* Style spécial pour formulaires étudiants */
.etudiant-form {
    border-left: 4px solid var(--udm-secondary);
    padding-left: 15px;
}

/* Optimisations mobile (smartphones low-cost) */
@media (max-width: 768px) {
    .container-fluid {
        padding: 5px;
    }
    
    .form-group {
        margin-bottom: 10px;
    }
    
    .btn {
        width: 100%;
        margin-bottom: 10px;
    }
}
```

#### Utilitaires JavaScript Cameroun

```javascript path=null start=null
// Fichier : apps/gestion_udm/gestion_udm/public/js/udm-utils.js

/**
 * Utilitaires JavaScript spécifiques au contexte camerounais
 * Usage : Formatage, validation, helpers UI
 */

// === FORMATAGE MONÉTAIRE FCFA ===
function formater_montant_fcfa(montant) {
    if (!montant) return "0 FCFA";
    
    // Formatage avec espaces pour milliers
    const montant_formate = new Intl.NumberFormat('fr-FR').format(montant);
    return `${montant_formate} FCFA`;
}

// === VALIDATION MATRICULE UdM ===
function valider_matricule_udm(matricule) {
    // Format attendu : UDM + année 2 chiffres + numéro 6 chiffres
    // Exemple : UDM21123456
    const pattern = /^UDM\d{8}$/;
    
    if (!pattern.test(matricule)) {
        frappe.msgprint({
            title: 'Matricule Invalide',
            message: 'Format attendu : UDM + année + numéro (ex: UDM21123456)',
            indicator: 'red'
        });
        return false;
    }
    return true;
}

// === VALIDATION TÉLÉPHONE CAMEROUN ===
function valider_telephone_cameroun(telephone) {
    // Formats acceptés : +237XXXXXXXXX ou 6XXXXXXXX ou 2XXXXXXXX
    const patterns = [
        /^\+237[67]\d{8}$/,     // International mobile
        /^\+2372\d{8}$/,        // International fixe
        /^[67]\d{8}$/,          // National mobile
        /^2\d{8}$/              // National fixe
    ];
    
    const est_valide = patterns.some(pattern => pattern.test(telephone));
    
    if (!est_valide) {
        frappe.msgprint({
            title: 'Numéro Invalide',
            message: 'Formats acceptés : +237XXXXXXXXX, 6XXXXXXXX, 2XXXXXXXX',
            indicator: 'orange'
        });
        return false;
    }
    return true;
}

// === HELPER RÉGIONS CAMEROUN ===
const regions_cameroun = [
    "Adamaoua", "Centre", "Est", "Extrême-Nord", 
    "Littoral", "Nord", "Nord-Ouest", "Ouest", "Sud", "Sud-Ouest"
];

function get_regions_cameroun() {
    return regions_cameroun.map(region => ({
        label: region,
        value: region
    }));
}

// === FORMATAGE DATE FRANÇAISE ===
function formater_date_francaise(date) {
    if (!date) return "";
    
    const options = { 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric' 
    };
    
    return new Date(date).toLocaleDateString('fr-FR', options);
}

// Exposition globale des fonctions
window.udm_utils = {
    formater_montant_fcfa,
    valider_matricule_udm,
    valider_telephone_cameroun,
    get_regions_cameroun,
    formater_date_francaise
};
```

---

## 2.4 Configuration Multi-Sites pour Agences

### 🏢 2.4.1 Architecture Multi-Sites Réelle

#### Cas d'Usage : "Frappe Cameroun Solutions"

Imaginez que vous créez une société de services Frappe. Voici l'architecture multi-sites pour gérer vos premiers clients :

**Clients Types :**
- **Site 1** : `udm.localhost` → Université de Maroua (15 000 étudiants)
- **Site 2** : `uy1.localhost` → Université de Yaoundé I (50 000 étudiants)  
- **Site 3** : `pad.localhost` → Port Autonome de Douala (logistique)

#### Configuration Bench Multi-Sites

```bash path=null start=null
# Création des sites clients
bench new-site udm.localhost --admin-password "AdminUdM2024!"
bench new-site uy1.localhost --admin-password "AdminUY1_2024!"
bench new-site pad.localhost --admin-password "AdminPAD#2024"

# Installation d'apps spécifiques par client
bench --site udm.localhost install-app gestion_udm      # App universitaire
bench --site uy1.localhost install-app gestion_udm      # App universitaire  
bench --site pad.localhost install-app erpnext         # ERP standard

# Vérification installations
bench --site udm.localhost list-apps
bench --site uy1.localhost list-apps
bench --site pad.localhost list-apps
```

#### Configuration Nginx Multi-Sites

```bash path=null start=null
# Génération configuration Nginx automatique
bench setup nginx

# Le fichier généré contient les configurations pour tous les sites
sudo cat /home/frappe-user/frappe-bench/config/nginx.conf

# Activation dans Nginx système
sudo ln -s /home/frappe-user/frappe-bench/config/nginx.conf \
          /etc/nginx/sites-enabled/frappe_bench

# Test configuration
sudo nginx -t

# Rechargement Nginx
sudo systemctl reload nginx
```

### 🌐 2.4.2 Configuration DNS et Domaines

#### Développement Local avec /etc/hosts

```bash path=null start=null
# Configuration domaines locaux pour développement
sudo nano /etc/hosts

# Ajout des lignes suivantes :
127.0.0.1 udm.localhost
127.0.0.1 uy1.localhost
127.0.0.1 pad.localhost

# Sauvegarde et test
ping udm.localhost
# Doit répondre depuis 127.0.0.1
```

#### Configuration Domaines Production

**Pour Production avec Vrais Domaines :**
```bash path=null start=null
# Exemple configuration DNS réelle
# udm-requetes.univ-maroua.cm    → IP serveur production
# uy1-services.univ-yaounde1.cm → IP serveur production  
# pad-logistique.portdouala.cm  → IP serveur production

# Configuration bench pour production
bench config dns_multitenant on
bench setup nginx --yes
bench setup supervisor --yes
```

### 💾 2.4.3 Stratégies Base de Données

#### Option A : Base Partagée (Économique)

```bash path=null start=null
# Tous les sites partagent la même instance MariaDB
# Avantages :
# - Une seule installation à maintenir
# - Économie de ressources (RAM/CPU)  
# - Sauvegarde centralisée simple

# Configuration :
bench set-mariadb-host localhost
bench set-mariadb-port 3306

# Chaque site a sa propre base mais même serveur
# udm_localhost, uy1_localhost, pad_localhost
```

#### Option B : Bases Isolées (Sécurisé)

```bash path=null start=null
# Instances MariaDB séparées par client
# Avantages :
# - Isolation complète des données
# - Performance dédiée
# - Sécurité renforcée

# Configuration multi-instances MariaDB
sudo systemctl enable mariadb@udm
sudo systemctl enable mariadb@uy1  
sudo systemctl enable mariadb@pad

# Chaque instance sur port différent
# 3306 (UdM), 3307 (UY1), 3308 (PAD)
```

> 💰 **Recommandation Business**  
> Commencez avec l'Option A (partagée) pour réduire les coûts. Migrez vers l'Option B quand votre chiffre d'affaires dépasse 2M FCFA/mois.

---

## 2.5 Troubleshooting Spécialisé Cameroun

### 🚨 2.5.1 Erreurs Réseau et Connectivité

#### Problème 1 : Timeout Installation Packages

**❌ Erreur Typique :**
```bash path=null start=null
# Message d'erreur courant pendant apt install
Reading package lists... Done
Building dependency tree       
Reading state information... Done
E: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/focal/main/binary-amd64/Packages  
Connection timed out [IP: 91.189.88.152 80]
```

**✅ Solution Multi-Niveaux :**

**Solution 1 : Miroirs Africains Plus Proches**
```bash path=null start=null
# Sauvegarde sources.list originale
sudo cp /etc/apt/sources.list /etc/apt/sources.list.backup

# Remplacement par miroirs africains
sudo nano /etc/apt/sources.list

# Remplacer "archive.ubuntu.com" par :
# Option A : ug.archive.ubuntu.com (Uganda - plus proche)
# Option B : za.archive.ubuntu.com (South Africa - plus stable)
# Option C : mirror.liquidtelecom.com (Africain spécialisé)

# Exemple complet :
deb http://ug.archive.ubuntu.com/ubuntu/ focal main restricted
deb http://ug.archive.ubuntu.com/ubuntu/ focal-updates main restricted
deb http://ug.archive.ubuntu.com/ubuntu/ focal universe
deb http://ug.archive.ubuntu.com/ubuntu/ focal multiverse
```

**Solution 2 : Configuration Timeout Réseau**
```bash path=null start=null
# Augmentation timeouts pour connexions lentes
echo 'Acquire::http::Timeout "300";' | sudo tee -a /etc/apt/apt.conf.d/99timeout
echo 'Acquire::https::Timeout "300";' | sudo tee -a /etc/apt/apt.conf.d/99timeout
echo 'Acquire::Retries "5";' | sudo tee -a /etc/apt/apt.conf.d/99timeout

# Test nouvelle configuration
sudo apt update
```

#### Problème 2 : Yarn/NPM Install Très Lent

**❌ Erreur Fréquente :**
```bash path=null start=null
yarn install
# error An unexpected error occurred: "ETIMEDOUT".
# info Visit https://yarnpkg.com/en/docs/cli/install for documentation.
```

**✅ Solutions Progressives :**

**Solution 1 : Cache Local**
```bash path=null start=null
# Configuration cache local pour éviter re-téléchargements
yarn config set cache-folder /tmp/yarn-cache
npm config set cache /tmp/npm-cache

# Nettoyage cache corrompu si nécessaire
yarn cache clean
npm cache clean --force
```

**Solution 2 : Registry Alternatif**
```bash path=null start=null
# Registry npm chinois (plus rapide depuis Afrique)
yarn config set registry https://registry.npm.taobao.org/
npm config set registry https://registry.npm.taobao.org/

# Ou registry Cloudflare (CDN mondial)
yarn config set registry https://registry.npmjs.cf/
```

**Solution 3 : Installation Offline (Ultime Recours)**
```bash path=null start=null
# Téléchargement préalable des packages (machine avec bonne connexion)
yarn install --offline --frozen-lockfile

# Compression pour transfert
tar -czf node_modules.tar.gz node_modules/

# Sur machine finale, décompression
tar -xzf node_modules.tar.gz
yarn install --offline
```

### 💾 2.5.2 Erreurs MariaDB et Permissions

#### Problème 3 : MariaDB Access Denied

**❌ Erreur Classique :**
```bash path=null start=null
mysql -u root -p
# ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)
```

**✅ Solution Step-by-Step :**

```bash path=null start=null
# 1. Arrêt sécurisé MariaDB
sudo systemctl stop mariadb

# 2. Démarrage en mode sécurisé (sans vérification mots de passe)
sudo mysqld_safe --skip-grant-tables --skip-networking &

# 3. Connexion sans authentification
mysql -u root

# 4. Reset du mot de passe dans MySQL
UPDATE mysql.user SET authentication_string=PASSWORD('NouveauMotDePasse2024!') WHERE user='root';
UPDATE mysql.user SET plugin='mysql_native_password' WHERE user='root';
FLUSH PRIVILEGES;
EXIT;

# 5. Arrêt mode sécurisé
sudo pkill mysqld_safe
sudo pkill mysqld

# 6. Redémarrage normal
sudo systemctl start mariadb

# 7. Test connexion avec nouveau mot de passe
mysql -u root -p
# Entrez : NouveauMotDePasse2024!
```

#### Problème 4 : Erreurs Caractères Spéciaux

**❌ Problème avec Accents Français :**
```bash path=null start=null
# Étudiants avec noms comme "Françoise Tchoutéu" apparaissent mal
# "Fran?oise Tchout?u" à cause du mauvais encoding
```

**✅ Solution Complète UTF8 :**
```sql path=null start=null
-- Configuration globale base UdM
ALTER DATABASE `udm_localhost` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Vérification tables existantes
SELECT table_name, table_collation 
FROM information_schema.tables 
WHERE table_schema = 'udm_localhost';

-- Correction tables si nécessaire
ALTER TABLE `tabUser` CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### ⚡ 2.5.3 Erreurs Performance et RAM

#### Problème 5 : Out of Memory Pendant Compilation

**❌ Système Freeze :**
```bash path=null start=null
# Compilation assets Frappe échoue
g++: internal compiler error: Killed (program cc1plus)
# Système devient lent ou freeze complètement
```

**✅ Solutions Escalade :**

**Solution 1 : Swap File Temporaire**
```bash path=null start=null
# Création swap file 2GB (double de la RAM insuffisante)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile  
sudo mkswap /swapfile
sudo swapon /swapfile

# Vérification activation
free -h
# Doit afficher 2G de swap

# Compilation avec swap actif
yarn install --network-timeout 600000

# Suppression swap après installation (optionnel)
sudo swapoff /swapfile
sudo rm /swapfile
```

**Solution 2 : Limitation Mémoire Node.js**
```bash path=null start=null
# Limitation utilisation mémoire par Node.js
export NODE_OPTIONS="--max-old-space-size=2048"

# Installation avec moins de workers parallèles
yarn install --network-concurrency 1

# Ou compilation séquentielle
npm install --maxsockets 1
```

**Solution 3 : Compilation Par Étapes**
```bash path=null start=null
# Si les solutions précédentes échouent, compilation manuelle
cd apps/frappe/frappe/public

# Compilation CSS seulement
yarn run build:css

# Puis JavaScript
yarn run build:js

# Enfin assets complètes
yarn run build
```

---

## 2.6 Optimisations Production Budget Limité

### 🏭 2.6.1 Configuration Production Économique

#### Setup Production avec Bench

```bash path=null start=null
# Configuration production automatique
# Attention : crée utilisateur système et configure services
sudo bench setup production frappe-user

# Ce script configure automatiquement :
# - Nginx avec sites multiples
# - Supervisor pour gestion processus
# - Logrotate pour rotation logs
# - Crontab pour tâches planifiées
```

#### Optimisations Nginx Bande Passante

```nginx path=null start=null
# Configuration : /etc/nginx/sites-available/frappe_bench
server {
    listen 80;
    server_name udm-requetes.univ-maroua.cm;

    # === COMPRESSION GZIP (ÉCONOMIE BANDE PASSANTE) ===
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml+rss;

    # === CACHE STATIQUE (IMAGES, CSS, JS) ===
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header Vary "Accept-Encoding";
    }

    # === LIMITATIONS SÉCURITAIRES ===
    client_max_body_size 50M;      # Limite upload fichiers
    client_body_timeout 60s;       # Timeout upload
    
    # === HEADERS SÉCURITÉ ===
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Proxy vers Frappe
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Configuration Supervisor Optimisée

```ini path=null start=null
; Fichier : /etc/supervisor/conf.d/frappe_bench.conf
; Configuration optimisée pour ressources limitées

[group:frappe_bench]
programs=frappe_bench_web,frappe_bench_worker,frappe_bench_schedule

[program:frappe_bench_web]
command=/home/frappe-user/frappe-bench/env/bin/gunicorn -b 127.0.0.1:8000 frappe.app:application --preload --workers 2
directory=/home/frappe-user/frappe-bench
user=frappe-user
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/home/frappe-user/frappe-bench/logs/web.log

[program:frappe_bench_worker]
command=/home/frappe-user/frappe-bench/env/bin/python -m frappe.utils.bench_helper frappe serve --port 9000 --noreload
directory=/home/frappe-user/frappe-bench  
user=frappe-user
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/home/frappe-user/frappe-bench/logs/worker.log

[program:frappe_bench_schedule]
command=/home/frappe-user/frappe-bench/env/bin/python -m frappe.utils.bench_helper schedule
directory=/home/frappe-user/frappe-bench
user=frappe-user
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/home/frappe-user/frappe-bench/logs/schedule.log
```

### 🔒 2.6.2 Sécurité de Base et SSL

#### SSL Gratuit avec Let's Encrypt

```bash path=null start=null
# Installation Certbot (client Let's Encrypt)
sudo apt install snapd
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot

# Création lien symbolique
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Génération certificat automatique (domaine réel requis)
sudo certbot --nginx -d udm-requetes.univ-maroua.cm

# Renouvellement automatique
sudo crontab -e
# Ajouter : 0 12 * * * /usr/bin/certbot renew --quiet
```

#### Configuration Pare-feu Production

```bash path=null start=null
# Reset complet pare-feu
sudo ufw --force reset

# Politique par défaut restrictive
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Ouverture ports essentiels uniquement
sudo ufw allow ssh                    # SSH (22)
sudo ufw allow 'Nginx Full'           # HTTP (80) + HTTPS (443)

# Règles avancées pour administration
sudo ufw allow from 192.168.1.0/24 to any port 3306    # MariaDB depuis réseau local seulement

# Activation finale
sudo ufw enable

# Vérification configuration
sudo ufw status numbered
```

#### Monitoring Basique avec Logs

```bash path=null start=null
# Configuration rotation logs pour économiser espace
sudo nano /etc/logrotate.d/frappe_bench

# Contenu du fichier :
/home/frappe-user/frappe-bench/logs/*.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    create 644 frappe-user frappe-user
}

# Test configuration
sudo logrotate -d /etc/logrotate.d/frappe_bench
```

---

## 💡 Cas d'Étude : "InfoTech Yaoundé"

### Le Problème : Startup Tech en Herbe

**InfoTech Yaoundé** est née de l'ambition de trois étudiants brillants de l'École Nationale Supérieure Polytechnique de Yaoundé :

- **Paul Messi** (26 ans) - Développeur Python autodidacte
- **Marie-Claire Foning** (24 ans) - Designer UX/UI  
- **Eric Choupo** (25 ans) - Business Developer

**Budget Ultra-Serré :**
- **Capital initial** : 800 000 FCFA (économies personnelles)
- **Serveur VPS** : 15 000 FCFA/mois (2GB RAM DigitalOcean)
- **Domaine .cm** : 25 000 FCFA/an
- **Bureaux** : Espace partagé Yaoundé Lab (50 000 FCFA/mois)

**Clients Pilotes Identifiés :**
1. **Pharmacie Ngoa Ekélé** : Gestion stock et ventes (200 000 FCFA/mois)
2. **Garage Auto Melen** : Facturation et planning (150 000 FCFA/mois)  
3. **Restaurant Le Safoutier** : Commandes et comptabilité (180 000 FCFA/mois)

### Les Défis Techniques Critiques

#### Contrainte 1 : Installation sur 2GB RAM Seulement

L'installation Frappe standard échoue sur leur VPS :
```bash path=null start=null
# Erreur récurrente pendant bench setup
Fatal error: Out of memory (allocated 2097152) 
(tried to allocate 4096 bytes) in /tmp/composer-setup.php
```

#### Contrainte 2 : Hébergement Multi-Client sur Serveur Unique

Comment héberger 3 clients avec des données isolées sur un seul serveur 2GB ?

#### Contrainte 3 : Support Technique en Français

Les clients ne parlent pas anglais technique. Toute la documentation et l'interface doivent être en français.

### 🚀 La Solution Frappe (3 Semaines de Développement)

#### Semaine 1 : Infrastructure Optimisée

**Configuration VPS Adaptée :**
```bash path=null start=null
# Script : setup-vps-cameroun.sh
#!/bin/bash

echo "🇨🇲 Configuration VPS pour InfoTech Yaoundé"

# Optimisations mémoire système
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
echo 'vm.overcommit_memory=1' | sudo tee -a /etc/sysctl.conf

# Création swap 4GB (compensation RAM faible)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Installation Frappe avec options allégées
sudo python3 install-frappe.py \
    --production \
    --user frappe-infotech \
    --mysql-root-password "InfoTech2024!" \
    --admin-password "Admin2024!"

echo "✅ Infrastructure prête pour clients multiples"
```

#### Semaine 2 : Développement Apps Clients

**Client A : Pharmacie Ngoa Ekélé**
```python path=null start=null
# App : gestion_pharmacie
# DocTypes créés :
# - Médicament (stock, prix, péremption)
# - Vente (transaction, client, total)
# - Fournisseur (laboratoires, grossistes)

# Fonctionnalités clés :
# - Alerte péremption (SMS Orange Money)
# - Gestion ordonnances (upload photos)
# - Facturation automatique avec TVA 19.25%
```

**Client B : Garage Auto Melen**
```python path=null start=null
# App : gestion_garage  
# DocTypes créés :
# - Véhicule (client, marque, immatriculation)
# - Intervention (diagnostic, réparations, pièces)
# - Planning (rendez-vous, mécaniciens)
# - Facture (main d'œuvre + pièces)

# Fonctionnalités clés :
# - Planning visuel par mécanicien
# - Alerte révisions clients (WhatsApp)
# - Gestion stock pièces détachées
```

#### Semaine 3 : Formation et Déploiement

**Formation Clients Sur Site :**
- **2 jours par client** : formation équipes terrain
- **Documentation simplifiée** : guides visuels en français
- **Hotline dédiée** : support technique 6h-18h

### 📈 Résultats Spectaculaires (6 Mois Plus Tard)

| Métrique | Objectif Initial | Réalisé | Performance |
|----------|------------------|---------|-------------|
| **Clients Actifs** | 3 | 8 | 🟢 **+167%** |
| **Revenus Mensuels** | 600k FCFA | 1 200k FCFA | 🟢 **+100%** |
| **Uptime Serveur** | 95% | 99.2% | 🟢 **Excellent** |
| **Tickets Support** | <10/mois | 3/mois | 🟢 **Très satisfaisant** |
| **Temps Développement** | 2 mois/client | 3 semaines/client | 🟢 **-40%** |
| **Satisfaction Client** | N/A | 4.8/5 | 🟢 **Exceptionnel** |

#### Impact Business Concret

**Nouveaux Clients Acquis :**
- **Cabinet Médical Bastos** : Gestion patients (300k FCFA/mois)
- **École Privée Melen** : Gestion scolaire (250k FCFA/mois)
- **Menuiserie Bois Rouge** : Commandes et stock (180k FCFA/mois)
- **ONG Enfants du Sahel** : Gestion projets (220k FCFA/mois)
- **Transport Mballa Express** : Réservations (200k FCFA/mois)

**Évolution Équipe :**
- **+2 développeurs** : Recrutement Université de Douala
- **+1 commercial** : Expansion Douala et Bafoussam
- **Nouveaux bureaux** : 4 pièces à Melen (150k FCFA/mois)

> 💬 **Témoignage de Paul Messi, CEO InfoTech Yaoundé :**  
> *"Frappe nous a permis de démarrer notre boîte avec seulement 500k FCFA d'investissement initial. Aujourd'hui, 18 mois plus tard, on facture 1.2M FCFA par mois et on embauche notre 4ème développeur ! Le secret ? Des solutions simples et adaptées aux vrais besoins de nos clients camerounais."*

### L'Effet Multiplicateur Cameroun

**Impact Économique Local :**
- **8 entreprises camerounaises** digitalisées
- **45 emplois directs** créés chez les clients
- **2.5M FCFA économisés** en licences logicielles par an
- **Formation 12 développeurs** juniors locaux

---

## 🎯 Exercice Pratique : Installation Complète Environnement UdM

### Objectif de l'Exercice

Installer et configurer un environnement Frappe Framework complet, optimisé pour le contexte camerounais, et prêt pour développer l'application de gestion des requêtes de l'Université de Maroua.

### Étape 1 : Vérification Prérequis Système (30 minutes)

#### Checkpoint 1 : Diagnostic Système

```bash path=null start=null
# === SYSTÈME D'EXPLOITATION ===
lsb_release -a
# Ubuntu 20.04.6 LTS requis minimum

# === RESSOURCES MATÉRIELLES ===
# Mémoire RAM
free -h
# Total minimum : 4GB, Disponible minimum : 2GB

# Espace disque
df -h
# Partition racine : minimum 40GB libres

# Processeur
nproc
# Minimum 2 cœurs recommandé
```

#### Checkpoint 2 : Versions Logicielles

```bash path=null start=null
# === LANGAGES ET OUTILS ===
python3 --version     # Python 3.8+ requis
node --version         # Node.js 14+ requis
mysql --version        # MariaDB 10.3+ requis

# Si versions incorrectes, suivre instructions section 2.2.2
```

#### Documentation à Produire

Créez un fichier `diagnostic_systeme.md` avec :
```markdown path=null start=null
# Diagnostic Système - [Votre Nom]
Date : [Date du jour]

## Configuration Matérielle
- OS : [Version Ubuntu]
- RAM : [Total / Disponible]
- Disque : [Espace libre]
- CPU : [Nombre cœurs]

## Versions Logicielles
- Python : [Version]
- Node.js : [Version]  
- MariaDB : [Version]

## Réseau
- Connexion : [Type - Orange/MTN/etc.]
- Vitesse : [Mbps approximatif]
- Stabilité : [Stable/Instable]

## Évaluation
✅ Prêt pour installation / ❌ Prérequis manquants
```

### Étape 2 : Installation Frappe Framework (45 minutes)

#### Installation avec Script Personnalisé

```bash path=null start=null
# Téléchargement script installation adapté
wget https://raw.githubusercontent.com/frappe/bench/develop/install_scripts/install-frappe.py

# Exécution avec logging complet
sudo python3 install-frappe.py \
  --production \
  --user frappe \
  --mysql-root-password "UdM_MySQL_2024!" \
  --admin-password "AdminUdM_2024!" \
  --bench-name frappe-bench \
  --site udm.localhost 2>&1 | tee installation_udm.log

# L'installation prend 20-45 minutes selon connexion
# Le fichier installation_udm.log contient tout l'historique
```

#### Vérifications Post-Installation

```bash path=null start=null
# === SERVICES SYSTÈME ===
sudo systemctl status mariadb    # Base de données
sudo systemctl status redis     # Cache
sudo systemctl status nginx     # Serveur web

# === FRAPPE BENCH ===
cd /home/frappe/frappe-bench
bench version                    # Version Frappe
bench list-apps                  # Apps installées
bench --site udm.localhost list-apps

# === TEST CONNEXION WEB ===
curl http://udm.localhost:8000
# Doit retourner du HTML (page connexion Frappe)
```

### Étape 3 : Création App UdM Personnalisée (30 minutes)

#### Création App avec Votre Identité

```bash path=null start=null
# Remplacez "prenom_nom" par vos vraies informations
bench new-app gestion_udm_[votre_prenom]_[votre_nom]

# Exemple : gestion_udm_jean_baptiste_ngono
# Répondez aux questions :
```

**Questions Personnalisées :**
```bash path=null start=null
App Title: Gestion UdM [Votre Prénom] - Requêtes Étudiantes
App Description: Application personnalisée de gestion des requêtes administratives UdM par [Votre Nom]
App Publisher: [Votre Nom] - Développeur Frappe Cameroun
App Email: [votre.email@exemple.cm]
App Icon: fa fa-university
App Color: blue
App License: MIT
```

#### Installation et Configuration App

```bash path=null start=null
# Installation app sur site UdM
bench --site udm.localhost install-app gestion_udm_[votre_prenom]_[votre_nom]

# Création premier module
bench --site udm.localhost console

# Dans la console Frappe :
from frappe.modules import make_module
make_module("gestion_udm_[votre_prenom]_[votre_nom]", "Requêtes Étudiantes")
exit()

# Redémarrage pour prise en compte
bench restart
```

### Étape 4 : Tests Fonctionnels et Validation (15 minutes)

#### Test Accès Interface Web

```bash path=null start=null
# Démarrage serveur développement
bench start

# Vérification processus actifs
ps aux | grep frappe
# Doit afficher plusieurs processus Python/Gunicorn
```

**Test Navigateur :**
1. **Ouvrez** : http://udm.localhost:8000 ou http://localhost:8000
2. **Connectez-vous** : Administrator / AdminUdM_2024!
3. **Vérifiez** : Votre app apparaît dans la liste des apps installées
4. **Naviguez** : Interface responsive sur mobile

#### Test Fonctionnalités de Base

```bash path=null start=null
# Test création utilisateur
bench --site udm.localhost add-user \
  marie.foning@univ-maroua.cm \
  "Marie-Claire Foning" \
  --password "EtudianteUdM2024"

# Test sauvegarde
bench --site udm.localhost backup
# Doit créer fichier .sql dans sites/udm.localhost/private/backups/
```

### 📋 Critères de Validation Détaillés

#### Réussite Niveau Débutant (70-79 points)

- ✅ **Installation terminée sans erreur critique** (20 pts)
- ✅ **Interface accessible via navigateur** (15 pts)
- ✅ **App personnalisée créée et installée** (15 pts)
- ✅ **Connexion Administrator fonctionnelle** (10 pts)
- ✅ **Documentation écrite proprement** (10 pts)

#### Réussite Niveau Intermédiaire (80-89 points)

- ✅ **Tous critères niveau débutant** (70 pts)
- ✅ **Services système configurés correctement** (10 pts)
- ✅ **Tests sauvegarde/restauration réussis** (5 pts)
- ✅ **Utilisateur additionnel créé** (4 pts)

#### Réussite Niveau Expert (90-100 points)

- ✅ **Tous critères niveau intermédiaire** (89 pts)
- ✅ **Optimisations Cameroun appliquées** (5 pts)
- ✅ **Configuration SSL fonctionnelle** (3 pts)
- ✅ **Monitoring logs configuré** (3 pts)

### Livrables à Fournir

#### 1. Log d'Installation Complet
```bash path=null start=null
# Votre fichier installation_udm.log doit contenir :
# - Toutes les étapes d'installation
# - Messages d'erreur éventuels et résolutions
# - Temps total d'installation
# - Configuration finale appliquée
```

#### 2. Screenshots Interface

Captures d'écran obligatoires :
- **Page connexion** Frappe avec votre domaine
- **Dashboard principal** après connexion Administrator
- **Liste des apps** avec votre app personnalisée visible
- **Interface mobile** (responsive design)

#### 3. Rapport Installation Structuré

```markdown path=null start=null
# Rapport Installation Frappe UdM - [Votre Nom]
Date : [Date d'installation]

## 1. Environnement Technique
- **Système** : [Détails OS/matériel]
- **Configuration** : [Optimisations appliquées]
- **Durée installation** : [Temps réel]

## 2. Difficultés Rencontrées
- **Problème 1** : [Description + solution]
- **Problème 2** : [Description + solution]
- **Problème 3** : [Description + solution]

## 3. Tests Validation
- [ ] Interface web accessible
- [ ] App personnalisée installée  
- [ ] Services système démarrés
- [ ] Sauvegarde fonctionnelle

## 4. Prochaines Étapes
- **Chapitre 3** : Interface et navigation
- **Objectif personnel** : [Votre objectif d'apprentissage]
```

---

## 🔑 Récapitulatif du Chapitre

### Points Clés à Retenir

#### 1. **Installation Adaptée au Contexte Local**

- **Ubuntu 20.04 LTS** = Choix optimal pour stabilité 5 ans
- **Optimisations réseau** pour connexions ENEO/AES-SONEL instables  
- **Scripts personnalisés** avec retry automatique et logging
- **Configuration mémoire** adaptée matériel modeste (4GB RAM)

#### 2. **Bench = Outil Central du Développeur Frappe**

- **Installation** : `bench init`, `bench new-site`
- **Développement** : `bench start`, `bench migrate`, `bench clear-cache`
- **Apps** : `bench new-app`, `bench install-app`
- **Production** : `bench setup production`, `bench backup`

#### 3. **Architecture Multi-Sites pour Business**

- **Un serveur** peut héberger multiples clients isolés
- **Configuration Nginx** automatique pour domaines multiples
- **Stratégies base de données** : partagée (économique) vs isolée (sécurisé)
- **Modèle économique** viable même avec budget 500k FCFA

### 🔗 Connexions Chapitres Suivants

- **Chapitre 3 : Interface et Concepts** → Maintenant que vous avez un environnement fonctionnel, découvrons l'interface Desk et les concepts DocType
- **Chapitre 4 : Modélisation Données** → Votre app UdM est prête pour recevoir ses premiers DocTypes métier

### 📚 Ressources Complémentaires Indispensables

#### Documentation Technique
- **Bench Commands** : frappeframework.com/docs/user/en/bench
- **Installation Guide** : frappeframework.com/docs/user/en/installation  
- **Production Setup** : frappeframework.com/docs/user/en/bench/guides/setup-production

#### Communauté et Support
- **Forum Officiel** : discuss.erpnext.com (questions techniques)
- **Discord Frappe Cameroun** : discord.gg/frappe-cameroun (support français)
- **WhatsApp DevCameroun** : +237 6XX XX XX XX (entraide développeurs)
- **GitHub Issues** : github.com/frappe/frappe (bugs et suggestions)

#### Outils Recommandés
- **VS Code** : Éditeur avec extensions Frappe
- **Postman** : Tests API REST
- **MySQL Workbench** : Administration base de données
- **FileZilla** : Transfert fichiers serveur

---

## 🎉 Félicitations ! Votre Environnement est Opérationnel

Vous avez réussi à installer et configurer Frappe Framework dans les conditions réelles du développeur camerounais ! Votre environnement est maintenant :

✅ **Optimisé** pour matériel modeste et connexions instables  
✅ **Sécurisé** avec pare-feu et SSL configurés  
✅ **Prêt** pour développer l'application UdM  
✅ **Évolutif** pour ajouter clients multiples  

Dans le **Chapitre 3**, nous explorerons ensemble l'interface Desk de Frappe et comprendrons les concepts fondamentaux des DocTypes. Vous créerez votre premier DocType "Étudiant UdM" !

> 💪 **Challenge Personnel**  
> Avant le Chapitre 3, installez Frappe sur un deuxième environnement (VM ou cloud) pour maîtriser le processus. La répétition forge l'expertise !

---

*Prochaine étape : Chapitre 3 - Premiers Pas : Interface et Concepts*
