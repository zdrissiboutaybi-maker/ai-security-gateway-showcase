# 🛡️ AI Security Gateway v4.0 — Pare-feu IA Multi-Tenant & Conformité Loi 09-08

![OWASP LLM Top 10](https://img.shields.io/badge/OWASP_LLM-Top_10_Protected-blue?style=for-the-badge)
![Loi 09-08](https://img.shields.io/badge/Conformité-Loi_09--08_CNDP-green?style=for-the-badge)
![Audit SHA-256](https://img.shields.io/badge/Audit-SHA--256_Tamper--Evident-orange?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/Engine-FastAPI_Python-009688?style=for-the-badge)
![Docker Hardened](https://img.shields.io/badge/Deploy-Docker_Hardened-2496ED?style=for-the-badge)

> **Protégez vos données critiques (RIB, CIN, Dossiers Médicaux) et mettez vos usages IA en conformité avec la Loi marocaine 09-08.**

## 🎯 Le Problème Résolu
Les organisations adoptent massivement les assistants IA, mais s'exposent à 3 risques majeurs :
1. **Fuites de données confidentielles (DLP)** : Copie involontaire de RIB, numéros de CIN ou dossiers patients.
2. **Injections de prompts (OWASP LLM01)** : Contournement des règles internes par manipulation du modèle.
3. **Non-conformité réglementaire (Loi 09-08 / CNDP)** : Absence de traçabilité fiable et infalsifiable des traitements.

## ⚙️ Architecture Double-Sas & Preuve Cryptographique
- **Sas 1 (Entrée)** : Normalisation anti-évasion (NFKC, leetspeak, homoglyphes, Base64) et blocage déterministe avant tout appel au LLM (`0` token gaspillé).
- **Sas 2 (Sortie DLP)** : Inspection temps réel des réponses générées pour bloquer toute donnée personnelle ou critique.
- **Isolation Multi-Tenant** : Cloisonnement complet par entreprise cliente (clés API, quotas, règles métiers dédiées).
- **Journalisation SHA-256 (Loi 09-08)** : Logs `.jsonl` scellés par chaînage cryptographique vérifiable en un clic (`/verify-logs`).
- **Console SOC & Alertes Temps Réel** : Dashboard sécurisé (`Basic Auth`), export CSV et notifications Webhook instantanées (Slack / Teams / Discord).

## 📊 Validation Purple Team
- **Résilience multi-tenant** : `8/8` scénarios validés (Banque, Santé, Conseil).
- **Intégrité des preuves** : `100% INTEGRE` certifié par audit SHA-256.

---

## 📞 Demander une Démonstration Privée / Déploiement Pilote (POC)
Vous êtes **RSSI, DSI ou dirigeant** et souhaitez encadrer l'usage de l'IA générative dans votre organisation tout en garantissant la conformité **Loi 09-08** ?

- **Architecte & Fondateur :** Zakaria DRISSI BOUTAYBI
- **Contact Professionnel :** z.drissi_boutaybi@mudiapolis.ma
- **Déploiement :** Sur site (*On-Premise* / Docker isolé) ou Cloud Privé dédié.
