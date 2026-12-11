# Dossier d'Architecture Sécurité (DAS) — AI Security Gateway v4.0

## 1. Présentation Générale
L'**AI Security Gateway** est une passerelle de sécurité déterministe conçue pour encadrer l'usage des modèles de langage (LLM) en entreprise. Elle agit comme un mandataire inverse (*Reverse Proxy*) applicatif assurant le filtrage bidirectionnel des flux, l'isolation multi-tenant et la traçabilité probante conforme à la **Loi 09-08** relative à la protection des personnes physiques à l'égard du traitement des données à caractère personnel.

## 2. Architecture Logique (Double-Sas)
1. **Authentification & Contrôle d'Accès (`api_server.py`)** : Validation de la clé `x-api-key` propre au tenant et application du quota par minute.
2. **Sas 1 — Inspection Entrée (`ai_firewall_proxy.py`)** : Normalisation Unicode (NFKC/NFD), neutralisation des homoglyphes/leetspeak, extraction Base64 et filtrage par expressions régulières métier.
3. **Inférence Isolée** : Transmission des seules requêtes conformes au moteur LLM local (Ollama).
4. **Sas 2 — Filtrage DLP Sortie (`ai_firewall_proxy.py`)** : Détection et blocage des fuites de données sensibles (RIB, CIN, secrets, données de santé) avant restitution à l'utilisateur.
5. **Journalisation Probante (`audit_logger.py`)** : Écriture atomique dans `tenants/<slug>/audit.jsonl` avec empreinte SHA-256 chaînée au bloc précédent.
6. **Supervision SOC (`webhook_alerter.py`, `/dashboard`)** : Notification Webhook asynchrone en temps réel et console d'administration protégée par Basic Auth (`admin_soc`).

## 3. Validation Purple Team (Module 13)
- **Score de résilience** : `8/8` scénarios conformes (légitimes autorisés sans faux positifs, injections et extractions bloquées).
- **Intégrité cryptographique** : `INTEGRE` vérifié sur 100 % des journaux multi-tenants (`atlas_conseil`, `banque_maroc`, `clinique_sante`).

## 4. Déploiement Production
- **Conteneurisation** : `Dockerfile` basé sur `python:3.11-slim`, exécution sans privilèges root (`USER secgateway`).
- **Persistance** : `docker-compose.yml` montant `./tenants:/app/tenants` pour préserver les configurations et preuves d'audit.
