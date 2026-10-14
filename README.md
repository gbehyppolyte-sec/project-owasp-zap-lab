# Lab de sécurité web avec OWASP ZAP

![ZAP](https://img.shields.io/badge/Scanner-OWASP%20ZAP-blue) ![DVWA](https://img.shields.io/badge/Cible-DVWA-orange) ![Statut](https://img.shields.io/badge/Statut-Termin%C3%A9-brightgreen)

Ce projet met en place un laboratoire de test d'intrusion web avec OWASP ZAP, utilisé en proxy d'interception puis en scanner actif contre DVWA (Damn Vulnerable Web Application). Le scan révèle plusieurs vulnérabilités, dont une exposition de répertoire qui mène à la découverte d'identifiants de base de données.

## Sommaire

1. [Objectifs](#objectifs)
2. [Qu'est-ce qu'OWASP ZAP](#quest-ce-quowasp-zap)
3. [Environnement](#environnement)
4. [Outils utilisés](#outils-utilisés)
5. [Déroulement du projet](#déroulement-du-projet)
6. [Résultats](#résultats)
7. [Recommandations](#recommandations)
8. [Compétences mises en œuvre](#compétences-mises-en-œuvre)
9. [Structure du dépôt](#structure-du-dépôt)
10. [Avertissement](#avertissement)
11. [Auteur](#auteur)

## Objectifs

- Mettre en place OWASP ZAP comme proxy d'interception face à un navigateur
- Explorer une application cible avec le Spider et le Fuzzer
- Lancer un scan actif et analyser les alertes remontées
- Illustrer l'impact concret d'une vulnérabilité de type Directory Browsing

## Qu'est-ce qu'OWASP ZAP

OWASP ZAP (Zed Attack Proxy) est un outil open source de test d'intrusion web. Il se place en proxy entre le navigateur et l'application cible, ce qui lui permet d'observer, de modifier et de rejouer les requêtes. Il propose aussi un scanner passif et actif capable de détecter automatiquement des vulnérabilités courantes.

![Architecture du proxy MITM](images/01-architecture-proxy-mitm.png)

## Environnement

| Élément | Détail |
|---|---|
| Poste d'attaque | Kali Linux, navigateur Firefox |
| Cible principale | DVWA (Damn Vulnerable Web Application) |
| Proxy | OWASP ZAP 2.11.1 |

## Outils utilisés

| Outil | Usage |
|---|---|
| OWASP ZAP | Proxy d'interception, Spider, Fuzzer, scan actif |
| Firefox | Navigation configurée pour passer par le proxy ZAP |
| DVWA | Application cible volontairement vulnérable |
| XAMPP / mysqldump | Extraction de la base de données après découverte des identifiants |

## Déroulement du projet

### 1. Installation d'OWASP ZAP

ZAP est téléchargé puis installé sur Kali Linux à partir de l'archive officielle.

![Installation de ZAP](images/02-installation-zap.png)

![Lancement de ZAP](images/03-lancement-zap.png)

![Licence d'installation](images/04-licence-installation.png)

### 2. Configuration du proxy

Firefox est configuré pour passer par le proxy local de ZAP, sur le port 8080.

![Recherche des paramètres proxy dans Firefox](images/05-recherche-parametres-proxy-firefox.png)

![Configuration manuelle du proxy](images/06-configuration-proxy-manuel-firefox.png)

![Paramètres du proxy local dans ZAP](images/07-zap-local-proxy.png)

Pour intercepter également le trafic HTTPS, le certificat dynamique généré par ZAP est importé dans Firefox.

![Certificats SSL dynamiques de ZAP](images/08-zap-certificats-ssl-dynamiques.png)

![Import du certificat dans Firefox](images/09-import-certificat-firefox.png)

Au premier lancement, ZAP propose de choisir comment la session doit être conservée.

![Choix de persistance de la session ZAP](images/10-persistance-session-zap.png)

### 3. Accès à la cible DVWA

Une fois le proxy en place, DVWA est ouvert dans le navigateur, puis une connexion est effectuée pour accéder à l'application.

![Page d'accueil de DVWA](images/11-dvwa-page-accueil.png)

![Page de connexion DVWA](images/12-dvwa-page-connexion.png)

![Interface DVWA après connexion](images/13-dvwa-interface-apres-connexion.png)

### 4. Exploration du site (Spider)

Le site est ajouté au contexte de ZAP, puis exploré avec le Spider pour recenser automatiquement les pages et les liens.

![Inclusion du site dans le contexte](images/14-inclusion-site-dans-contexte.png)

![Arborescence des sites dans ZAP](images/15-arborescence-sites-zap.png)

![Menu Attack : Spider, Active Scan, Fuzz](images/16-menu-attack-spider-active-scan-fuzz.png)

![Exploration manuelle en cours](images/17-spider-exploration-manuelle.png)

### 5. Fuzzing du formulaire de connexion

Le formulaire de connexion de DVWA est testé avec le Fuzzer de ZAP. Les champs identifiant et mot de passe sont marqués comme points d'injection, puis une liste de valeurs est utilisée comme payload.

![Points d'injection sur le formulaire de connexion](images/18-fuzzer-locations-login.png)

![Ajout d'une liste de payloads](images/19-fuzzer-ajout-payload.png)

![Choix du type de payload](images/20-fuzzer-type-payload.png)

![Points d'injection finalisés](images/21-fuzzer-locations-finalisees.png)

Le Fuzzer envoie plusieurs milliers de requêtes et permet de repérer, parmi les réponses, une combinaison identifiant / mot de passe qui se distingue des autres par sa taille de réponse.

![Résultats du Fuzzer](images/22-fuzzer-resultats.png)

![Détail de la requête et de la réponse](images/23-requete-reponse-login-trouve.png)

Les résultats sont ensuite exportés et un rapport HTML est généré depuis le menu Report.

![Menu Export et Generate Report](images/24-menu-export-generer-rapport.png)

![Génération du rapport ZAP](images/25-generation-rapport-zap.png)

![Rapport ZAP Scanning Report](images/26-rapport-zap-scanning-report.png)

### 6. Scan actif

Un scan actif est lancé sur l'application pour tester automatiquement un ensemble de vulnérabilités connues.

![Configuration du scan actif](images/27-active-scan-configuration.png)

![Scan actif en cours d'exécution](images/28-active-scan-en-cours.png)

![Scan actif terminé](images/29-active-scan-termine.png)

### 7. Analyse des alertes

Le panneau Alerts liste l'ensemble des problèmes détectés, parmi lesquels l'absence de jetons anti-CSRF, des en-têtes de sécurité manquants, une mauvaise configuration cross-domain ou une exposition de type Directory Browsing.

![Liste des alertes](images/30-liste-alertes.png)

L'alerte Directory Browsing attire particulièrement l'attention, car elle révèle un répertoire accessible publiquement.

![Détail de l'alerte Directory Browsing](images/31-alerte-directory-browsing-detail.png)

En suivant l'URL indiquée, le contenu du répertoire est visible, exposant plusieurs fichiers sensibles.

![Répertoire exposé](images/32-listing-repertoire-expose.png)

Parmi ces fichiers figure `wp-config.php`, qui contient les identifiants de connexion à la base de données WordPress hébergée sur le même serveur.

![Identifiants exposés dans wp-config.php](images/33-wp-config-identifiants-exposes.png)

À titre de démonstration, ces identifiants sont utilisés pour exporter la base de données avec `mysqldump`.

![Extraction de la base avec mysqldump](images/34-mysqldump-extraction-base.png)

Le même proxy ZAP a ensuite été utilisé pour examiner un second site accessible sur le même serveur.

![Analyse d'un second site](images/35-scan-second-site.png)

![Menu Tools, options Fuzz et scan actif](images/36-menu-tools-fuzz-active-scan.png)

## Résultats

- Treize familles d'alertes détectées par le scan actif de ZAP sur DVWA
- Vulnérabilité Directory Browsing confirmée et exploitée jusqu'à la découverte d'identifiants de base de données
- Export réussi de la base de données WordPress avec les identifiants trouvés
- Rapport HTML généré automatiquement par ZAP, reprenant l'ensemble des constats

## Recommandations

- Désactiver le listage de répertoire sur le serveur web (directory browsing)
- Retirer ou protéger tout fichier de configuration sensible accessible publiquement, comme `wp-config.php`
- Ajouter les en-têtes de sécurité manquants (CSP, anti-clickjacking, X-Content-Type-Options)
- Mettre en place des jetons anti-CSRF sur les formulaires sensibles
- Changer régulièrement les mots de passe de base de données et limiter les comptes à privilèges larges

## Compétences mises en œuvre

Utilisation d'un proxy d'interception, configuration MITM côté navigateur, Spider et Fuzzer, scan actif et passif, analyse d'alertes de sécurité, exploitation d'une exposition de fichier sensible, rédaction de rapport de sécurité.

## Structure du dépôt

```text
project-owasp-zap-lab/
├── README.md
└── images/
    └── captures d'écran numérotées dans l'ordre du déroulement
```

## Avertissement

Ce projet a été réalisé dans un environnement de laboratoire isolé, sur une application volontairement vulnérable (DVWA) et des machines virtuelles personnelles. Les techniques présentées ne doivent jamais être utilisées sur un système sans autorisation écrite préalable.

## Auteur

Hyppolyte Gbedo
Licence Informatique, Université de Rennes 1
Orienté SOC et cybersécurité
GitHub [gbehyppolyte-sec](https://github.com/gbehyppolyte-sec)
