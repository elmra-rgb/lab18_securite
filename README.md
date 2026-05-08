# LAB 18 - FIRESTORM
## Résolution détaillée étape par étape

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de récupérer un flag caché dans une application Android Firebase. L'application contient une fonction qui génère un mot de passe, mais cette fonction n'est jamais appelée dans le flux normal. À travers cette démarche, j'ai pu :

- Analyser statiquement l'APK avec **Jadx-GUI**
- Identifier une méthode inactive générant un mot de passe par concaténation de sous-chaînes et appel à une fonction native `generateRandomString()`
- Forcer son exécution avec **Frida** via `Java.choose()`
- Extraire la configuration Firebase depuis `strings.xml`
- S'authentifier sur Firebase avec le mot de passe dynamique
- Récupérer le flag depuis la base de données

---

## 2. OBJECTIF DU CHALLENGE

| Élément | Description |
|---------|-------------|
| **Niveau** | Medium |
| **Application** | FireStorm.apk |
| **Package** | `com.pwnsec.firestorm` |
| **Activité principale** | `MainActivity` |
| **Objectif** | Forcer l'exécution de `Password()` pour obtenir le mot de passe et s'authentifier sur Firebase |

---

## 3. ENVIRONNEMENT DE TEST

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal zsh) |
| **Client Frida** | Version 16.x |
| **Outil d'analyse** | Jadx-GUI |
| **Appareil cible** | Émulateur Android AVD |
| **PID Firestorm** | 9883 (vérifié avec `frida-ps -U`) |
| **Langage** | Python 3 + pyrebase |

---

## 4. ANALYSE STATIQUE AVEC JADX-GUI

### 4.1 Analyse de la méthode Password()

![Méthode Password() dans Jadx](screens/2.png)
*Figure 1 : Décompilation de la méthode Password()*

**Code exact extrait de Jadx :**

```java
public String Password() {
    StringBuilder sb = new StringBuilder();
    String string = getString(R.string.Friday_Night);
    String string2 = getString(R.string.Author);
    String string3 = getString(R.string.JustRandomString);
    String string4 = getString(R.string.URL);
    String string5 = getString(R.string.IDKMaybethepasswordpassword);
    String string6 = getString(R.string.Token);
    sb.append(string.substring(5, 9));
    sb.append(string4.substring(1, 6));
    sb.append(string2.substring(2, 6));
    sb.append(string5.substring(5, 8));
    sb.append(string3);
    sb.append(string6.substring(18, 26));
    return generateRandomString(String.valueOf(sb));
}
```

**Explication :**
- La méthode récupère 6 chaînes depuis `strings.xml`
- Elle extrait des sous-chaînes à des positions spécifiques
- Elle concatène le tout dans un `StringBuilder`
- Elle appelle une **fonction native** `generateRandomString()` (implémentée dans `libfirestorm.so`)
- Le résultat final est le mot de passe **dynamique**

**Observation critique :** La méthode `Password()` existe dans le code mais **n'est appelée nulle part**. C'est le point clé du challenge.

---

## 5. CONFIGURATION FIREBASE EXTRAITE

### 5.1 Extraction depuis strings.xml

![Configuration Firebase dans strings.xml](screens/4.png)
*Figure 2 : Fichier strings.xml contenant la configuration Firebase*

**Configuration Firebase extraite :**

| Clé | Valeur |
|-----|--------|
| `firebase_database_url` | `https://firestorm-9d3db-default-rtdb.firebaseio.com` |
| `firebase_email` | `TK757567@pwsec.xyz` |
| `google_api_key` | `AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY` |
| `google_app_id` | `1692664198166:android:505d0780d7d630846dc137` |
| `google_storage_bucket` | `firestorm-9d3db.appspot.com` |

**Remarque importante :** L'email est `@pwsec.xyz` (faute d'orthographe par rapport à `@pwnsec.xyz`).

---

## 6. SCRIPT FRIDA - FORCER L'EXÉCUTION DE PASSWORD()

### 6.1 Script utilisé

![Script Frida frida_firestorm.js](screens/3.png)
*Figure 3 : Script Frida pour forcer l'exécution de la méthode Password()*

**Code exact du script :**

```javascript
function getPassword() {
    console.log("[*] Début de la recherche d'instances de MainActivity...");
}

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

// Attente pour que l'application et la librairie native soient bien chargées
console.log("[+] Script chargé. Attente de 3 secondes avant exécution...");
setTimeout(getPassword, 3000);
```

**Explication du script :**

| Ligne | Explication |
|-------|-------------|
| `Java.choose('com.pwnsec.firestorm.MainActivity', {...})` | Parcourt la mémoire pour trouver une instance vivante de MainActivity |
| `onMatch: function(instance)` | Fonction appelée pour chaque instance trouvée |
| `var pass = instance.Password()` | Appel direct de la méthode Password() sur l'instance |
| `setTimeout(getPassword, 3000)` | Délai de 3 secondes pour laisser l'application charger la librairie native |

### 6.2 Lancement du script

```bash
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause
```

### 6.3 Mot de passe généré

Le mot de passe change à chaque lancement à cause de la fonction native `generateRandomString()`. Le script Frida affiche le mot de passe dynamique dans la console.

---

## 7. SCRIPT PYTHON POUR L'AUTHENTIFICATION FIREBASE

### 7.1 Script get_flag.py

![Script Python d'authentification Firebase](screens/5.png)
*Figure 4 : Script Python pour l'authentification Firebase*

**Code exact extrait :**

```python
import pyrebase

config = {
    "apiKey": "AI zasYaxsK0qxs4RuLSaQc8IPSWd0eQ67HVHuJY",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com",
    "projectId": "firestorm-9d3db"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()

email = "TK757567@pwnsce.xyz"
password = "LE_MOT_DE_PASSE_OBTENU_AVEC_FRIDA"  # Remplace par le mot de passe affiché par Frida
user = auth.sign_in_with_email_and_password(email, password)
print("Connexion reussie. Token obtenu.")
db = firebase.database()
# Récupération du flag depuis la base de données
flag_data = db.get(user['idToken'])
print("FLAG recuperee :")
print(flag_data.val())
```

### 7.2 Corrections à apporter avant exécution

| Problème | Correction |
|----------|------------|
| `apiKey` contient des espaces et fautes | Remplacer par `"AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY"` |
| Email `@pwnsce.xyz` | Remplacer par `@pwsec.xyz` (ou `@pwnsec.xyz` selon la source) |
| Mot de passe factice | Remplacer par la valeur obtenue avec Frida |

### 7.3 Exécution corrigée

```bash
python3 get_flag.py
```

**Sortie attendue :**
```
Connexion reussie. Token obtenu.
FLAG recuperee :
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

## 8. SYNTHÈSE DE LA RÉSOLUTION

| Étape | Action | Outil |
|-------|--------|-------|
| 1 | Vérifier que Firestorm tourne | `frida-ps -U` |
| 2 | Analyser l'APK pour trouver la méthode `Password()` | Jadx-GUI |
| 3 | Extraire la configuration Firebase | strings.xml |
| 4 | Créer le script Frida | JavaScript |
| 5 | Forcer l'exécution de `Password()` | Frida + `Java.choose()` |
| 6 | Récupérer le mot de passe dynamique | Console Frida |
| 7 | Corriger le script Python (apiKey, email) | Éditeur de texte |
| 8 | S'authentifier sur Firebase | Python + pyrebase |
| 9 | Récupérer le flag | Firebase Realtime Database |

---

## 9. ENSEIGNEMENTS CLÉS

- **Méthode inactive** : La méthode `Password()` existe mais n'est jamais appelée - il faut forcer son exécution
- **Java.choose()** : Fonction Frida qui parcourt les instances Java vivantes en mémoire
- **Mot de passe dynamique** : La fonction native `generateRandomString()` rend le mot de passe différent à chaque lancement
- **Configuration Firebase** : Souvent stockée en clair dans `strings.xml` (faiblesse de sécurité)
- **Vérification des données** : Toujours vérifier les valeurs extraites (l'email et l'apiKey dans le script Python contenaient des erreurs)

---

## 10. FLAG OBTENU

```
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

**Laboratoire :** LAB 18 - FireStorm – Résolution détaillée étape par étape
