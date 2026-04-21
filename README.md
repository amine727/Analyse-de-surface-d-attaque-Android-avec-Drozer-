# 📱 LAB 9 — Analyse de surface d’attaque Android avec Drozer

## 🧾 Informations générales

* **Application analysée** : InsecureBankv2
* **Package** : `com.android.insecurebankv2`
* **Outil** : Drozer
* **Type d’audit** : Audit défensif

---

## 🎯 Objectif

Identifier les composants Android exposés et analyser les risques de sécurité associés.

---

## ⚙️ Étape 1 — Connexion Drozer

<img width="371" height="731" alt="1" src="https://github.com/user-attachments/assets/149f63d9-bf3b-4268-becb-a4df48602327" />

---

## 📦 Étape 2 — Liste des applications

<img width="864" height="491" alt="2" src="https://github.com/user-attachments/assets/8579b341-33f9-4b48-99b6-4b7b35aee488" />

Commande utilisée :

```bash
dz> run app.package.list
```

---

## 🔍 Étape 3 — Informations sur l’application

<img width="836" height="461" alt="3" src="https://github.com/user-attachments/assets/0ae7119a-c9a9-42d4-8e53-829016716ab1" />

Commande :

```bash
dz> run app.package.info -a com.android.insecurebankv2
```

---

## 📱 Étape 4 — Analyse des Activities

<img width="632" height="425" alt="4" src="https://github.com/user-attachments/assets/2c1b3b20-cf3d-42db-8925-7eac0058944d" />

Commande :

```bash
dz> run app.activity.info -a com.android.insecurebankv2
```

---

## 📡 Étape 5 — Broadcast Receiver

<img width="778" height="344" alt="5" src="https://github.com/user-attachments/assets/8d0e9daa-d5f8-4e34-a721-e7e3fd38a844" />

Commande :

```bash
dz> run app.broadcast.info -a com.android.insecurebankv2
```

---

## 🗄️ Étape 6 — Content Provider

<img width="771" height="208" alt="image" src="https://github.com/user-attachments/assets/9cce8453-a9bd-4172-b6a5-f70ab13479b3" />

Commande :

```bash
dz> run app.provider.info -a com.android.insecurebankv2
```

---

## 📜 Étape 7 — Manifest

<img width="725" height="495" alt="6" src="https://github.com/user-attachments/assets/c752bac7-92c9-4bba-b249-b600d7e1d4fe" />

Commande :

```bash
dz> run app.package.manifest com.android.insecurebankv2
```

---

## 🔎 Étape 8 — Scan des URI

<img width="887" height="389" alt="image" src="https://github.com/user-attachments/assets/5b3f03ff-b5bd-45a2-9704-5b523ed38e58" />

Commande :

```bash
dz> run scanner.provider.finduris -a com.android.insecurebankv2
```

---

## 🚨 Vulnérabilités identifiées

### 🔴 1. Activities exportées sans protection

* PostLogin
* DoTransfer
* ViewStatement
* ChangePassword

👉 Risque : contournement de l’authentification

---

### 🔴 2. Broadcast Receiver exposé

* MyBroadCastReceiver

👉 Risque : injection d’intents

---

### 🔴 3. Content Provider vulnérable

```text
content://com.android.insecurebankv2.TrackUserContentProvider/trackerusers
```

👉 Accessible sans permission
👉 Risque : fuite de données sensibles

---

### 🔴 4. Permissions sensibles

* READ_CONTACTS
* SEND_SMS
* READ_CALL_LOG
* ACCESS_LOCATION

👉 Risque : abus de données utilisateur

---

### 🔴 5. Debug activé

```xml
android:debuggable="true"
```

👉 Risque : reverse engineering

---

## 📊 Tableau récapitulatif

| Type     | Nom                      | Exporté | Protection |
| -------- | ------------------------ | ------- | ---------- |
| Activity | PostLogin                | Oui     | Aucune     |
| Activity | DoTransfer               | Oui     | Aucune     |
| Activity | ViewStatement            | Oui     | Aucune     |
| Activity | ChangePassword           | Oui     | Aucune     |
| Receiver | MyBroadCastReceiver      | Oui     | Aucune     |
| Provider | TrackUserContentProvider | Oui     | Aucune     |

---

## 🛡️ Recommandations

* Désactiver export :

```xml
android:exported="false"
```

* Ajouter permissions
* Protéger les Content Providers
* Désactiver debug :

```xml
android:debuggable="false"
```

---

## 🧠 Conclusion

L’application **InsecureBankv2** présente plusieurs vulnérabilités critiques liées à :

* composants exposés
* absence de contrôle d’accès
* mauvaise gestion des permissions

👉 Cela permettrait à un attaquant d’accéder à des fonctionnalités sensibles et aux données utilisateur.

---
