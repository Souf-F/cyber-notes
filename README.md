# 🛡️ Cybersecurity - Notes & Ressources

> Référence personnelle regroupant les outils, techniques et concepts essentiels en cybersécurité offensive et défensive.

---

## 📚 Table des matières

- [🔍 Recherche OSINT & Opérateurs Google](#-recherche-osint--opérateurs-google)
- [🧰 Outils essentiels](#-outils-essentiels)
  - [VirusTotal](#-virustotal)
  - [Shodan](#-shodan)
  - [Censys](#-censys)
  - [Have I Been Pwned](#-have-i-been-pwned-hibp)
  - [CVE & NVD](#-cve--nvd)
  - [Exploit Database](#-exploit-database)
- [📖 Documentation & Commandes Linux](#-documentation--commandes-linux)
- [⚔️ Sécurité Offensive vs Défensive](#️-sécurité-offensive-vs-défensive)

---

## 🔍 Recherche OSINT & Opérateurs Google

Les moteurs de recherche comme **Google**, **Bing** et **DuckDuckGo** supportent des opérateurs avancés très utiles en reconnaissance passive.

### Opérateurs Google

| Opérateur | Syntaxe | Description | Exemple |
|-----------|---------|-------------|---------|
| Phrase exacte | `"expression"` | Recherche une expression mot pour mot | `"passive reconnaissance"` |
| Limiter au domaine | `site:` | Restreint la recherche à un domaine spécifique | `site:tryhackme.com success stories` |
| Exclure un mot | `-mot` | Exclut les résultats contenant ce mot | `pyramids -tourism` |
| Recherche par type de fichier | `filetype:` | Trouve des fichiers d'un format spécifique | `filetype:ppt cyber security` |

### Types de fichiers courants avec `filetype:`

- `pdf` — Documents PDF
- `doc` — Documents Word
- `xls` — Feuilles Excel
- `ppt` — Présentations PowerPoint

### Exemple d'utilisation combinée

```
site:gouvernement.fr filetype:pdf "politique de sécurité"
```

---

## 🧰 Outils essentiels

### 🦠 VirusTotal

> **URL :** [https://www.virustotal.com](https://www.virustotal.com)

Service d'analyse antivirus en ligne qui utilise **67+ moteurs antivirus** simultanément.

**Fonctionnalités :**
- Analyser un **fichier** en le téléchargeant
- Analyser une **URL** suspecte
- Vérifier un fichier via son **empreinte numérique (hash)** sans le re-télécharger
- Consulter les **commentaires de la communauté** pour contextualiser les faux positifs

> ⚠️ Un fichier peut être signalé à tort comme virus/cheval de Troie. Toujours croiser avec les commentaires communautaires.

---

### 🔭 Shodan

> **URL :** [https://www.shodan.io](https://www.shodan.io)

Moteur de recherche spécialisé dans les **appareils connectés à Internet**.

**Cibles :** serveurs, routeurs, webcams, équipements réseau, systèmes industriels (SCADA), IoT.

**Exemple de recherche :**
```
apache 2.4.1
```
Retourne tous les serveurs dont l'en-tête contient `apache 2.4.1`, avec leur localisation géographique.

**Cas d'usage :**
- Identifier des versions obsolètes de services exposés
- Cartographier la surface d'attaque d'une infrastructure

---

### 🌐 Censys

> **URL :** [https://search.censys.io](https://search.censys.io)

Similaire à Shodan mais orienté **hôtes, sites web, certificats et ressources Internet**.

| | Shodan | Censys |
|---|--------|--------|
| Focus | Appareils connectés (IoT, routeurs) | Hôtes, certificats, domaines |
| Usage | Identifier des devices exposés | Audit de ports, détection de ressources non autorisées |

**Cas d'usage Censys :**
- Énumération des domaines actifs
- Audit des ports et services ouverts
- Détection de ressources non autorisées dans un réseau

---

### 🔑 Have I Been Pwned (HIBP)

> **URL :** [https://haveibeenpwned.com](https://haveibeenpwned.com)

Service qui vérifie si une **adresse e-mail a été compromise** lors d'une fuite de données.

**Pourquoi c'est important :**
- Une adresse compromise = mots de passe potentiellement exposés
- La réutilisation de mots de passe sur plusieurs plateformes amplifie le risque
- Les mots de passe chiffrés peuvent être récupérés via des techniques d'attaque (brute force, rainbow tables, etc.)

> 💡 Toujours utiliser des mots de passe **uniques** par plateforme + un gestionnaire de mots de passe.

---

### 🐛 CVE & NVD

> **CVE :** [https://www.cve.org](https://www.cve.org)
> **NVD :** [https://nvd.nist.gov](https://nvd.nist.gov)

**CVE (Common Vulnerabilities and Exposures)** : répertoire standardisé des vulnérabilités logicielles et matérielles.

**Format d'un identifiant CVE :**
```
CVE-ANNÉE-IDENTIFIANT
Exemple : CVE-2024-29988
```

**Gestion :** La **MITRE Corporation** maintient le système CVE.

**Exemple célèbre :**
- `CVE-2014-0160` — **Heartbleed** (vulnérabilité OpenSSL critique)

**Utilisation :**
- Rechercher une vulnérabilité spécifique par son ID
- Vérifier si un logiciel/matériel est affecté par une faille connue
- Suivre les correctifs disponibles

---

### 💣 Exploit Database

> **URL :** [https://www.exploit-db.com](https://www.exploit-db.com)

Base de données répertoriant des **codes d'exploitation (exploits)** de vulnérabilités connues.

**Points clés :**
- Certains exploits sont **testés et validés**
- Utilisé dans le cadre de **tests d'intrusion (pentest) légaux et autorisés**
- Nécessite un **accord juridiquement contraignant** avant toute utilisation sur un système tiers

> ⚠️ **Rappel légal :** Ne jamais tenter d'exploiter un système sans autorisation explicite et écrite.

---

## 📖 Documentation & Commandes Linux

### Pages de manuel (`man`)

Chaque commande Linux possède une page de manuel officielle accessible via :

```bash
man <commande>

# Exemple
man ip
```

**Quitter une page man :** appuyer sur `q`

**Accès via navigateur :**
Il est également possible de rechercher la page man dans un moteur de recherche :
```
man ip
```
La documentation officielle apparaît généralement en tête des résultats.

### Commandes utiles

| Commande | Description |
|----------|-------------|
| `man <cmd>` | Affiche la page de manuel d'une commande |
| `man -k <mot>` | Recherche dans toutes les pages man |
| `<cmd> --help` | Affiche l'aide rapide d'une commande |

---

## ⚔️ Sécurité Offensive vs Défensive

### 🗡️ Sécurité Offensive

> Penser comme un attaquant pour **trouver les failles avant les vrais pirates**.

- Simulation d'attaques dans un environnement contrôlé et légal
- Techniques : pentest, exploitation de vulnérabilités, ingénierie sociale
- Objectif : identifier et corriger les failles **avant** qu'elles soient exploitées malicieusement

### 🛡️ Sécurité Défensive

> **Détecter, analyser et répondre** aux attaques avant qu'elles causent des dommages.

- Surveillance continue des systèmes et réseaux
- Analyse des incidents et forensics
- Objectif : protéger les systèmes, **sans les attaquer**

| | Offensive | Défensive |
|---|-----------|-----------|
| Approche | Attaque contrôlée | Surveillance & protection |
| Outils | Exploit DB, Shodan, Metasploit | SIEM, IDS/IPS, pare-feu |
| Rôle | Red Team | Blue Team |

---

## 🔗 Ressources rapides

| Ressource | Lien | Usage |
|-----------|------|-------|
| VirusTotal | [virustotal.com](https://www.virustotal.com) | Analyse de fichiers/URLs |
| Shodan | [shodan.io](https://www.shodan.io) | Recherche d'appareils connectés |
| Censys | [search.censys.io](https://search.censys.io) | Audit réseau & certificats |
| Have I Been Pwned | [haveibeenpwned.com](https://haveibeenpwned.com) | Vérification de fuites de données |
| CVE | [cve.org](https://www.cve.org) | Base de vulnérabilités |
| NVD | [nvd.nist.gov](https://nvd.nist.gov) | Base nationale des vulnérabilités |
| Exploit DB | [exploit-db.com](https://www.exploit-db.com) | Base d'exploits |

---

*📝 Notes personnelles — Mise à jour en continu*
