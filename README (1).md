# 📱 LAB 6 — Analyse Statique d'APK avec MobSF

> **Module :** Cybersécurité Mobile | **Établissement :** EMSI Marrakech | **Auteur :** Mohamed Amine Znady

---

## 📋 Description

Ce dépôt contient le rapport complet du Lab 6 portant sur l'**analyse statique de sécurité** de l'application Android `InsecureBankv2`, réalisée à l'aide de **MobSF v4.5.0** dans un environnement isolé (VM Mobexler).

L'objectif est d'identifier les vulnérabilités présentes dans l'APK **sans exécuter l'application**, puis de les corréler au référentiel **OWASP MASVS**.

---

## 🎯 APK analysé

| Champ | Valeur |
|---|---|
| **Nom** | InsecureBankv2 |
| **Package** | `com.android.insecurebankv2` |
| **Version** | 1.0 |
| **SHA-256** | `b18af2a0e44d7634bbcdf93664d9c78a2695e050393fcfbb5e8b91f902d194a4` |
| **Taille** | 3,3 MB |
| **Score MobSF** | **28 / 100** 🔴 |

---

## 📁 Structure du dépôt

```
LAB6-SECURITE/
├── apk_analysis/
│   └── apk_analysis/
│       └── 2026-04-26/
│           ├── apk_hash.txt                          # Hash SHA-256
│           ├── analyse_info.txt                      # Métadonnées de session
│           ├── permissions.txt                       # Permissions dangereuses
│           ├── vulnerabilites.txt                    # Findings classés par sévérité
│           ├── correlation_masvs.txt                 # Cartographie OWASP MASVS
│           ├── rapport_final.md                      # Mini-rapport d'audit
│           └── MobSF_Report_InsecureBankv2_*.pdf     # Rapport complet MobSF
└── README.md
```

---

## 🔍 Résultats — Vue d'ensemble

| Sévérité | Nombre |
|---|:---:|
| 🔴 Critique | 4 |
| 🟠 Élevée | 3 |
| 🟡 Moyenne | 2 |
| 🟢 Faible | 0 |

---

## 🔓 Vulnérabilités identifiées

### 🔴 Critiques

| # | Vulnérabilité | Référence MASVS |
|---|---|---|
| 1 | Débogage activé en production (`android:debuggable=true`) | MASVS-RESILIENCE-2 |
| 2 | Secrets cryptographiques codés en dur (23 clés détectées) | MASVS-STORAGE-2 |
| 3 | Signature APK vulnérable — Janus CVE-2017-13156 (v1 only) | MASVS-CODE-2 |
| 4 | Task Hijacking — StrandHogg 2.0 sur 3 activités | MASVS-PLATFORM-1 |

### 🟠 Élevées

| # | Vulnérabilité | Référence MASVS |
|---|---|---|
| 5 | Composants Android exportés sans permission | MASVS-PLATFORM-1 |
| 6 | Sauvegarde ADB non restreinte (`allowBackup=true`) | MASVS-STORAGE-1 |
| 7 | SDK minimum obsolète (`minSdkVersion=15`) | MASVS-CODE-1 |

---

## 🛡️ Conformité OWASP MASVS

| Contrôle | Statut |
|---|:---:|
| MASVS-STORAGE-1 | ❌ |
| MASVS-STORAGE-2 | ❌ |
| MASVS-PLATFORM-1 | ❌ |
| MASVS-PLATFORM-3 | ❌ |
| MASVS-CODE-1 | ❌ |
| MASVS-CODE-2 | ❌ |
| MASVS-RESILIENCE-2 | ❌ |

**Score de conformité : 0 / 7** 🔴

---

## ✅ Recommandations prioritaires

1. Désactiver `android:debuggable="true"` dans tous les builds release
2. Migrer les secrets vers **Android Keystore** — supprimer toute clé en dur
3. Re-signer l'APK avec les schémas **v2 et v3** (éliminer Janus)
4. Restreindre les composants exportés : `android:exported="false"`
5. Désactiver la sauvegarde ADB : `android:allowBackup="false"`
6. Relever `minSdkVersion` à **29** minimum (Android 10)
7. Supprimer les permissions non nécessaires (`SEND_SMS`, `READ_CONTACTS`...)

---

## 🛠️ Environnement technique

- **VM :** Mobexler (Debian Buster)
- **Outil d'analyse :** MobSF v4.5.0
- **Python :** 3.12.0 (via pyenv)
- **SQLite :** 3.45 (compilé manuellement)
- **Date d'analyse :** 26 Avril 2026

---

## 👤 Auteur

**Mohamed Amine Znady**  
Étudiant ingénieur — CIR 4ème année  
EMSI — École Marocaine des Sciences de l'Ingénieur, Marrakech
