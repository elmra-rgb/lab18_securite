# LAB 18 - FIRESTORM
## Résolution détaillée étape par étape

---

## 1. INTRODUCTION

Ce laboratoire avait pour objectif de récupérer un flag caché dans une application Android Firebase. L'application contient une fonction qui génère un mot de passe pour se connecter à une base de données Firebase, mais cette fonction n'est jamais appelée dans le flux normal de l'application. À travers cette démarche, j'ai pu :

- Analyser statiquement l'APK avec **Jadx-GUI**
- Identifier une méthode inactive générant un mot de passe
- Forcer son exécution avec **Frida**
- Extraire la configuration Firebase depuis `strings.xml`
- S'authentifier sur Firebase avec le mot de passe dynamique
- Récupérer le flag depuis la base de données

---

## 2. OBJECTIF DU CHALLENGE

| Élément | Description |
|---------|-------------|
| **Niveau** | Medium |
| **Application** | FireStorm.apk |
| **Package** | com.pwnsec.firestorm |
| **Objectif** | Forcer l'exécution d'une méthode inactive pour obtenir un mot de passe, puis s'authentifier sur Firebase |

---

## 3. ENVIRONNEMENT DE TEST

### 3.1 Configuration matérielle et logicielle

| Élément | Spécification |
|---------|---------------|
| **Machine hôte** | Mac Apple Silicon M2 (ARM-64 Native) |
| **Système d'exploitation** | macOS (terminal zsh) |
| **Client Frida** | Version 16.x |
| **Outil d'analyse** | Jadx-GUI |
| **Appareil cible** | Émulateur Android AVD |
| **Langage** | Python 3.11 + pyrebase |

---

## 4. ANALYSE STATIQUE AVEC JADX-GUI

### 4.1 Analyse de la méthode Password()

![Méthode Password() dans Jadx](screens/2)
*Figure 1 : Décompilation de la méthode Password() - Construction du mot de passe par concaténation de sous-chaînes*

**Structure de la méthode Password() :**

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

**Observation critique :** La méthode `Password()` existe dans le code mais **n'est appelée nulle part**. C'est le point clé du challenge.

---

## 5. SCRIPT FRIDA - FORCER L'EXÉCUTION DE PASSWORD()

### 5.1 Script utilisé

![Script Frida frida_firestorm.js](screens/3)
*Figure 2 : Script Frida pour forcer l'exécution de la méthode Password()*

Le script Frida permet de :
1. Parcourir la mémoire à la recherche d'instances de `MainActivity`
2. Appeler manuellement la méthode `Password()` sur l'instance trouvée
3. Récupérer et afficher le mot de passe généré

**Lancement du script :**
```bash
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause
```

### 5.2 Mot de passe généré

Le mot de passe change à chaque lancement de l'application à cause de la fonction native `generateRandomString()`. Il faut donc exécuter le script Frida pour obtenir le mot de passe dynamique.

---

## 6. CONFIGURATION FIREBASE EXTRAITE

### 6.1 Extraction depuis strings.xml

![Configuration Firebase dans strings.xml](screens/4)
*Figure 3 : Fichier strings.xml contenant la configuration Firebase*

**Configuration Firebase extraite :**

| Clé | Valeur |
|-----|--------|
| `firebase_database_url` | `https://firestorm-9d3db-default-rtdb.firebaseio.com` |
| `firebase_email` | `TK757567@pwsec.xyz` |
| `google_api_key` | `AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY` |
| `google_storage_bucket` | `firestorm-9d3db.appspot.com` |

**Remarque :** L'email contient une petite faute d'orthographe : `@pwsec.xyz` au lieu de `@pwnsec.xyz` (à corriger dans le script Python).

---

## 7. SCRIPT PYTHON POUR L'AUTHENTIFICATION

### 7.1 Script get_flag.py

![Script Python d'authentification Firebase](screens/5)
*Figure 4 : Script Python pour l'authentification Firebase et la récupération du flag*

**Points importants :**
- Il faut remplacer `LE_MOT_DE_PASSE_OBTENU_AVEC_FRIDA` par le mot de passe dynamique affiché par Frida
- L'email doit être corrigé (`@pwnsec.xyz` au lieu de `@pwsec.xyz`)

### 7.2 Exécution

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
| 1 | Analyse statique de l'APK | Jadx-GUI |
| 2 | Identification de la méthode inactive | Jadx-GUI |
| 3 | Création du script Frida | JavaScript |
| 4 | Forçage de l'exécution de `Password()` | Frida |
| 5 | Extraction du mot de passe | Frida |
| 6 | Extraction de la configuration Firebase | strings.xml |
| 7 | Authentification sur Firebase | Python + pyrebase |
| 8 | Récupération du flag | Firebase Realtime Database |

---

## 9. ENSEIGNEMENTS CLÉS

- **Analyse statique** : Jadx-GUI permet d'identifier facilement les méthodes inutilisées
- **Hooking Java** : Frida peut forcer l'exécution de n'importe quelle méthode sur une instance vivante
- **Java.choose()** : Fonction Frida qui parcourt la mémoire pour trouver des instances de classe
- **Firebase** : La configuration est souvent stockée dans `strings.xml` (peu sécurisé)
- **Mots de passe dynamiques** : Nécessitent une exécution réelle pour être récupérés

---

## 10. CONCLUSION

### 10.1 Compétences acquises

- Analyse statique d'APK avec **Jadx-GUI**
- Identification de méthodes inactives dans le code
- Forçage d'exécution avec **Frida** via `Java.choose()`
- Extraction de configuration **Firebase**
- Authentification sur Firebase avec **pyrebase**
- Récupération de données depuis Realtime Database

### 10.2 Flag obtenu

```
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

**Laboratoire :** LAB 18 - FireStorm – Résolution détaillée étape par étape
