# 🐧 Linux Fundamentals - Notes & Commandes

> Référence personnelle sur les fondamentaux de Linux — commandes essentielles, navigation, recherche de fichiers et opérateurs shell.

---

## 📚 Table des matières

- [🌍 Qu'est-ce que Linux ?](#-quest-ce-que-linux-)
- [🖥️ Le Terminal](#️-le-terminal)
- [📁 Navigation & Système de fichiers](#-navigation--système-de-fichiers)
- [🔍 Recherche de fichiers](#-recherche-de-fichiers)
- [⚙️ Opérateurs Shell](#️-opérateurs-shell)
- [📖 Aide & Documentation](#-aide--documentation)

---

## 🌍 Qu'est-ce que Linux ?

Linux est un système d'exploitation basé sur **UNIX**, léger et open source, utilisé partout :

- 🌐 Serveurs web
- 📱 Appareils Android
- 🚗 Panneaux de bord / divertissement embarqué
- 🏪 Systèmes de point de vente (caisses, terminaux)
- 🏭 Infrastructures critiques (feux de circulation, capteurs industriels)
- 💻 Supercalculateurs

### Distributions populaires

| Distribution | Usage principal |
|---|---|
| **Ubuntu** | Serveurs web, postes de travail |
| **Debian** | Serveurs, systèmes stables |
| **Kali Linux** | Cybersécurité / pentest |

> 💡 Ubuntu Server peut fonctionner avec seulement **512 Mo de RAM** !

---

## 🖥️ Le Terminal

Linux (surtout en version serveur) ne dispose souvent **pas d'interface graphique (GUI)**. Le terminal est donc l'outil principal d'interaction.

```shell
tryhackme@linux1:~$ commande ici
```

### Commandes de base

| Commande | Description | Exemple |
|----------|-------------|---------|
| `echo` | Affiche du texte dans le terminal | `echo "Hello World"` |
| `whoami` | Affiche l'utilisateur connecté | `whoami` |
| `cat` | Affiche le contenu d'un fichier | `cat fichier.txt` |
| `wc -l` | Compte le nombre de lignes d'un fichier | `wc -l access.log` |

### Exemples

```shell
# Afficher un mot
tryhackme@linux1:~$ echo Hello
Hello

# Afficher une phrase avec espaces (guillemets obligatoires)
tryhackme@linux1:~$ echo "Hello Friend!"
Hello Friend!

# Connaître l'utilisateur actuel
tryhackme@linux1:~$ whoami
tryhackme

# Compter les lignes d'un fichier
tryhackme@linux1:~$ wc -l access.log
244 access.log
```

---

## 📁 Navigation & Système de fichiers

| Commande | Description | Exemple |
|----------|-------------|---------|
| `ls` | Lister le contenu du répertoire courant | `ls` |
| `cd` | Changer de répertoire | `cd Documents` |
| `pwd` | Afficher le chemin du répertoire courant | `pwd` |

```shell
tryhackme@linux1:~$ ls
Desktop  Documents  Pictures  folder1
```

---

## 🔍 Recherche de fichiers

### Commande `find`

Recherche des fichiers dans l'arborescence du système.

```shell
# Rechercher un fichier par son nom exact
find -name passwords.txt

# Rechercher tous les fichiers avec une extension spécifique (wildcard *)
find -name *.txt

# Rechercher dans un répertoire spécifique
find /home -name *.txt
```

**Exemple de résultat :**
```shell
tryhackme@linux1:~$ find -name *.txt
./folder1/passwords.txt
./Documents/todo.txt
```

---

### Commande `grep`

Recherche une **valeur spécifique** dans le contenu d'un ou plusieurs fichiers.

```shell
# Rechercher une chaîne dans un fichier
grep "valeur_recherchée" fichier.txt

# Rechercher une adresse IP dans un fichier log
grep "81.143.211.90" access.log

# Recherche récursive dans tous les fichiers d'un répertoire
grep -R "PRETTY_NAME" /etc/
```

**Exemple — Recherche dans un log :**
```shell
tryhackme@linux1:~$ grep "81.143.211.90" access.log
81.143.211.90 - - [25/Mar/2021:11:17+0000] "GET / HTTP/1.1" 200 417 "-" "Mozilla/5.0"
```

**Exemple — Recherche récursive :**
```shell
tryhackme@linux1:~$ grep -R "PRETTY_NAME" /etc/
/etc/os-release:PRETTY_NAME="Ubuntu"
```

### Récapitulatif `find` vs `grep`

| Outil | Sert à | Exemple |
|-------|--------|---------|
| `find` | Trouver un **fichier** par son nom | `find -name *.txt` |
| `grep` | Chercher une **valeur** dans le contenu d'un fichier | `grep "mot" fichier.txt` |
| `grep -R` | Chercher récursivement dans **tous les fichiers** d'un dossier | `grep -R "valeur" /etc/` |

---

## ⚙️ Opérateurs Shell

| Opérateur | Description |
|-----------|-------------|
| `&` | Exécute une commande **en arrière-plan** |
| `&&` | Enchaîne deux commandes — la 2e s'exécute **seulement si la 1re réussit** |
| `>` | Redirige la sortie vers un fichier (**écrase** le contenu existant) |
| `>>` | Redirige la sortie vers un fichier (**ajoute** à la fin sans écraser) |

### Opérateur `&` — Arrière-plan

```shell
# Copier un gros fichier en arrière-plan pour continuer à travailler
cp gros_fichier.iso /destination &
```

### Opérateur `&&` — Enchaîner des commandes

```shell
# La commande 2 ne s'exécute que si la commande 1 réussit
mkdir nouveau_dossier && cd nouveau_dossier
```

### Opérateur `>` — Redirection (écrase)

```shell
# Créer un fichier "welcome" contenant "hey"
echo hey > welcome

# Vérification
cat welcome
hey
```

> ⚠️ Si le fichier existe déjà, son contenu sera **écrasé** !

### Opérateur `>>` — Redirection (ajoute)

```shell
# Ajouter "hello" au fichier "welcome" sans écraser "hey"
echo hello >> welcome

# Vérification
cat welcome
hey
hello
```

### Exercices pratiques

| Question | Réponse |
|----------|---------|
| Exécuter une commande en arrière-plan | `commande &` |
| Remplacer le contenu de `passwords` par `password123` | `echo password123 > passwords` |
| Ajouter `tryhackme` au fichier `passwords` sans écraser | `echo tryhackme >> passwords` |

---

## 📖 Aide & Documentation

```shell
# Afficher la page de manuel d'une commande
man <commande>

# Exemple
man find
man grep

# Quitter une page man
q

# Recherche rapide dans les pages man
man -k <mot_clé>

# Aide rapide
<commande> --help
```

---

## 🔗 Ressources utiles

| Ressource | Lien |
|-----------|------|
| Manuel Linux en ligne | [man7.org](https://man7.org/linux/man-pages/) |
| TryHackMe Linux Fundamentals | [tryhackme.com](https://tryhackme.com) |
| Ubuntu Documentation | [ubuntu.com/server/docs](https://ubuntu.com/server/docs) |

---

*📝 Notes personnelles — Mise à jour en continu*
