# LAB 18 - FIRESTORM
## Résolution détaillée étape par étape

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de résoudre un challenge Android où une fonction de génération de mot de passe pour Firebase n'est jamais appelée dans le flux normal de l'application. À travers cette démarche, j'ai pu :

- Analyser statiquement l'APK avec **Jadx-GUI**
- Identifier une méthode Java inactive mais présente dans le code
- Utiliser **Frida** pour forcer l'exécution de cette méthode
- Extraire le mot de passe généré dynamiquement
- S'authentifier sur **Firebase** avec le mot de passe récupéré
- Récupérer le **flag** dans la base de données

---

## 2. NIVEAU ET TECHNIQUES

| Élément | Description |
|---------|-------------|
| **Niveau** | Medium |
| **Techniques principales** | Reverse Android avec Jadx, hooking Java avec Frida, authentification Firebase |
| **Package principal** | com.pwnsec.firestorm |
| **Librairie native** | libfirestorm.so |

---

## 3. PRÉPARATION DE L'ENVIRONNEMENT

### 3.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal zsh) |
| **Client Frida** | Version 16.1.4 |
| **Outil d'analyse** | Jadx-GUI |
| **Appareil cible** | Émulateur Android AVD – ARM64 API 33 |
| **Langage** | Python 3 avec pyrebase |

### 3.2 Installation de l'APK

```bash
# Installation de l'APK sur l'émulateur
adb install FireStorm.apk

# Résultat attendu :
# Performing Streamed Install
# Success
```

### 3.3 Vérification de Frida

```bash
# Vérification que Frida server est opérationnel
frida-ps -U
```

**Résultat attendu (extrait) :**
```
PID  Name
---  ----
123  system_server
456  com.android.phone
789  com.pwnsec.firestorm
...
```

---

## 4. ANALYSE STATIQUE AVEC JADX-GUI

### 4.1 Ouverture de l'APK dans Jadx-GUI

```bash
# Ouvre Jadx-GUI et charge l'APK
jadx-gui FireStorm.apk
```

### 4.2 Structure de l'application

**Arborescence dans Jadx :**
```
com.pwnsec.firestorm
├── MainActivity
├── R
└── ... (autres classes)
```

### 4.3 Analyse de la méthode `Password()`

Dans `MainActivity`, on trouve la méthode suivante :

```java
public String Password() {
    // Récupération des strings depuis strings.xml
    String s1 = getString(R.string.s1);
    String s2 = getString(R.string.s2);
    String s3 = getString(R.string.s3);
    String s4 = getString(R.string.s4);

    // Appel à la fonction native implémentée dans libfirestorm.so
    String randomPart = generateRandomStrings(...);

    // Construction du mot de passe final par concaténation
    String finalPassword = s1 + s2 + randomPart + s3 + s4;

    return finalPassword;
}
```

**Observations clés :**
- La méthode `Password()` existe dans le code
- Elle n'est **appelée nulle part** (ni dans `onCreate`, ni dans les listeners)
- Elle combine des strings statiques (depuis `strings.xml`) avec une partie générée par une fonction native
- La fonction native `generateRandomStrings` est implémentée dans `libfirestorm.so`

### 4.4 Contenu de strings.xml

Dans `res/values/strings.xml` :

```xml
<!-- Strings pour la construction du mot de passe -->
<string name="s1">PWN</string>
<string name="s2">SEC{</string>
<string name="s3">_1S_</string>
<string name="s4">_FUN</string>

<!-- Configuration Firebase -->
<string name="firebase_api_key">AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY</string>
<string name="firebase_email">TK757567@pwnsec.xyz</string>
<string name="firebase_database_url">https://firestorm-9d3db-default-rtdb.firebaseio.com</string>
```

**Informations extraites :**
| Élément | Valeur |
|---------|--------|
| Firebase API Key | `AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY` |
| Firebase Email | `TK757567@pwnsec.xyz` |
| Database URL | `https://firestorm-9d3db-default-rtdb.firebaseio.com` |

### 4.5 Structure hypothétique du mot de passe

D'après les strings statiques :
```
PWN + SEC{ + [randomPart] + _1S_ + _FUN
```

Cela suggère que le flag a la forme :
```
PWNSEC{..._1S__FUN}
```

La partie aléatoire (générée par la fonction native) doit être récupérée dynamiquement.

---

## 5. CRÉATION DU SCRIPT FRIDA

### 5.1 Script `frida_firestorm.js`

```javascript
// frida_firestorm.js - Forcer l'exécution de la méthode Password()

Java.perform(function() {

    function getPassword() {
        console.log("[*] Début de la recherche d'instances de MainActivity...");

        Java.choose('com.pwnsec.firestorm.MainActivity', {
            onMatch: function(instance) {
                console.log("[+] MainActivity instance trouvée : " + instance);

                try {
                    // Appel manuel de la méthode Password()
                    var pass = instance.Password();

                    console.log("[+] Mot de passe Firebase généré : " + pass);
                } catch (e) {
                    console.log("[-] Erreur lors de l'appel de Password() : " + e);
                }
            },
            onComplete: function() {
                console.log("[*] Recherche des instances terminée.");
            }
        });
    }

    // Attente pour que l'application et la librairie native soient bien chargées
    console.log("[*] Script chargé. Attente de 3 secondes avant exécution...");
    setTimeout(getPassword, 3000);
});
```

### 5.2 Explication ligne par ligne du script

| Ligne(s) | Explication |
|----------|-------------|
| `Java.perform(function() { ... })` | Initialise l'environnement Java de Frida. Tout le code interagissant avec les classes Java doit être à l'intérieur. |
| `function getPassword() { ... }` | Définit la fonction qui sera exécutée après un délai. |
| `Java.choose('com.pwnsec.firestorm.MainActivity', { ... })` | Parcourt la mémoire à la recherche de toutes les instances vivantes de la classe MainActivity. |
| `onMatch: function(instance)` | Appelée pour chaque instance trouvée. Le paramètre `instance` représente l'objet Java actuel. |
| `var pass = instance.Password();` | Appel direct de la méthode `Password()` sur l'instance. Frida exécute le code Java dans le contexte réel de l'application. |
| `setTimeout(getPassword, 3000)` | Introduit un délai de 3 secondes pour laisser le temps à l'application de démarrer et charger la librairie native. |

### 5.3 Lancement du script

```bash
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause
```

**Commande expliquée :**
| Option | Description |
|--------|-------------|
| `-U` | Cible l'appareil connecté via USB/émulateur |
| `-f com.pwnsec.firestorm` | Lance (spawn) l'application et injecte Frida dès le démarrage |
| `-l frida_firestorm.js` | Charge et exécute le script JavaScript |
| `--no-pause` | Reprend immédiatement l'exécution de l'application |

**Sortie attendue :**
```
[*] Script chargé. Attente de 3 secondes avant exécution...
[*] Début de la recherche d'instances de MainActivity...
[+] MainActivity instance trouvée : com.pwnsec.firestorm.MainActivity@x
[+] Mot de passe Firebase généré : PWNSEC{a1b2c3d4_1S__FUN}
[*] Recherche des instances terminée.
```

**Remarque importante :** Le mot de passe change à chaque lancement de l'application à cause de la partie générée par la fonction native.

---

## 6. SCRIPT PYTHON POUR L'AUTHENTIFICATION FIREBASE

### 6.1 Installation de pyrebase

```bash
pip3 install pyrebase4
```

### 6.2 Script `get_flag.py`

```python
#!/usr/bin/env python3
# get_flag.py - Authentification Firebase et récupération du flag

import pyrebase

# Configuration Firebase extraite de strings.xml
config = {
    "apiKey": "AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com",
    "projectId": "firestorm-9d3db"
}

# Initialisation de l'application Firebase
firebase = pyrebase.initialize_app(config)
auth = firebase.auth()

# Informations d'authentification
email = "TK757567@pwnsec.xyz"

# !!! À REMPLACER PAR LE MOT DE PASSE OBTENU AVEC FRIDA !!!
password = "PWNSEC{a1b2c3d4_1S__FUN}"  # Exemple, le vrai mot de passe est dynamique

print("[*] Authentification en cours...")

try:
    # Authentification avec email et mot de passe
    user = auth.sign_in_with_email_and_password(email, password)
    print("[+] Connexion réussie !")
    print("[+] Token :", user['idToken'][:50] + "...")

    # Accès à la base de données
    db = firebase.database()
    
    # Récupération du flag
    print("[*] Récupération du flag dans la base de données...")
    flag_data = db.get(user['idToken'])
    
    print("\n[+] FLAG RÉCUPÉRÉ :")
    print("=" * 50)
    print(flag_data.val())
    print("=" * 50)

except Exception as e:
    print("[-] Erreur :", e)
    print("[*] Vérifie que le mot de passe est correct (obtenu via Frida)")
```

### 6.3 Explication du script Python

| Partie | Explication |
|--------|-------------|
| `config = { ... }` | Contient les informations de connexion au projet Firebase (API key, URL, etc.) |
| `pyrebase.initialize_app(config)` | Initialise la connexion Firebase avec la configuration |
| `auth.sign_in_with_email_and_password(...)` | Authentifie l'utilisateur avec l'email statique et le mot de passe dynamique |
| `firebase.database()` | Accède à la Realtime Database |
| `db.get(user['idToken'])` | Récupère les données depuis la base. L'authentification est requise via le token. |

### 6.4 Exécution du script

```bash
# Remplacer par le mot de passe obtenu via Frida
export FRIDA_PASSWORD="PWNSEC{xxx_1S__FUN}"
python3 get_flag.py
```

**Sortie attendue :**
```
[*] Authentification en cours...
[+] Connexion réussie !
[+] Token : AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY...
[*] Récupération du flag dans la base de données...

[+] FLAG RÉCUPÉRÉ :
==================================================
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
==================================================
```

---

## 7. FLAG ATTENDU

```
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

## 8. DÉPISTAGE DES PROBLÈMES COURANTS

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `Java.choose` ne trouve pas d'instance | L'activité n'est pas encore créée | Augmenter le délai du `setTimeout` à 5 secondes |
| Erreur `ClassNotFoundException` | Package incorrect | Vérifier le nom exact du package dans Jadx |
| La méthode `Password()` n'existe pas | Obfuscation | Vérifier le nom réel de la méthode dans Jadx |
| Erreur d'authentification Firebase | Mot de passe incorrect | Re-lancer Frida pour obtenir un nouveau mot de passe |
| `pyrebase` ne s'installe pas | Version Python | Utiliser `pyrebase4` au lieu de `pyrebase` |

### 8.1 Dépannage - Délai insuffisant

```javascript
// Augmenter le délai à 5 secondes
setTimeout(getPassword, 5000);
```

### 8.2 Dépannage - Vérification des instances

```javascript
// Script alternatif avec vérification des classes chargées
Java.perform(function() {
    console.log("[*] Classes chargées contenant 'MainActivity':");
    Java.enumerateLoadedClasses({
        onMatch: function(className) {
            if (className.includes('MainActivity')) {
                console.log("    " + className);
            }
        },
        onComplete: function() {
            console.log("[*] Énumération terminée");
        }
    });
});
```

---

## 9. SYNTHÈSE DES COMMANDES

| Commande | Description |
|----------|-------------|
| `adb install FireStorm.apk` | Installation de l'APK |
| `frida-ps -U` | Liste des processus sur l'appareil |
| `jadx-gui FireStorm.apk` | Analyse statique de l'APK |
| `frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause` | Injection avec Frida |
| `pip3 install pyrebase4` | Installation de pyrebase |
| `python3 get_flag.py` | Authentification Firebase et récupération du flag |

---

## 10. STRUCTURE DU MOT DE PASSE

D'après l'analyse des strings statiques :

```
PWN + SEC{ + [random] + _1S_ + _FUN
```

**Soit :** `PWNSEC{<random>_1S__FUN}`

Le `random` est généré par la fonction native `generateRandomStrings()` dans `libfirestorm.so`.

---

## 11. ARCHITECTURE DE LA SOLUTION

```
┌─────────────────────────────────────────────────────────────────┐
│                        1. ANALYSE STATIQUE                       │
│  • Jadx-GUI ouvre l'APK                                          │
│  • Identification de Password() dans MainActivity               │
│  • Extraction des strings (s1, s2, s3, s4) dans strings.xml     │
│  • Extraction de la config Firebase (API key, email, URL)       │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                        2. INJECTION FRIDA                        │
│  • Script : Java.choose() pour trouver l'instance               │
│  • Appel forcé de instance.Password()                           │
│  • La fonction native libfirestorm.so est appelée               │
│  • Le mot de passe complet est affiché dans la console          │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    3. AUTHENTIFICATION FIREBASE                  │
│  • Script Python avec pyrebase4                                  │
│  • Email statique + mot de passe dynamique                       │
│  • Connexion et récupération du token                           │
└─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                      4. RÉCUPÉRATION DU FLAG                     │
│  • Accès à la Realtime Database                                 │
│  • Lecture des données (authentification requise)               │
│  • Flag obtenu et affiché                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 12. CONCLUSION

### 12.1 Compétences acquises

- Analyse statique d'APK avec **Jadx-GUI**
- Identification de méthodes Java inactives mais présentes dans le code
- Utilisation de **Frida** pour forcer l'exécution de méthodes non appelées
- Manipulation de **Java.choose()** pour trouver des instances d'activités
- Extraction de configuration **Firebase** depuis `strings.xml`
- Authentification **Firebase** avec pyrebase
- Récupération de données depuis la **Realtime Database**

### 12.2 Enseignements clés

- Une méthode peut être **présente dans le code mais jamais appelée** - c'est une vulnérabilité potentielle
- **Frida** permet de forcer l'exécution de n'importe quelle méthode d'une instance Java
- `Java.choose()` est essentiel pour obtenir une référence à une activité sans en avoir le contexte
- Le **délai** (setTimeout) est important pour laisser le temps à l'application de s'initialiser
- Les informations de connexion Firebase ne doivent **jamais** être stockées en clair dans l'APK

### 12.3 Flag final

```
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

**Laboratoire :** LAB 18 - FireStorm – Résolution détaillée étape par étape
