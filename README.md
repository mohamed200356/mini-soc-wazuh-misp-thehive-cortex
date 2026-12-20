# Mini-SOC open source : Wazuh · MISP · TheHive · Cortex

Projet « Threat Intelligence » — ENIAD Berkane, année 2025/2026.

**Auteurs :** Mohamed BENLFAKIH, Aymane CHOUKRY
**Encadrante :** Pr. BAKRAOUY Zineb

## Objectif

Construire un mini-SOC avec des outils open source qui sait :
1. **détecter** un fichier suspect sur un poste (Wazuh),
2. **le reconnaître** grâce au renseignement sur les menaces (MISP),
3. **gérer l'incident** (TheHive) et **analyser** l'indicateur (Cortex avec MISP et VirusTotal).

![Chaîne complète](images/chaine-complete.png)

## Architecture

![Architecture](images/architecture.png)

| Machine | Rôle | IP Host-only | RAM |
|---|---|---|---|
| VM Serveur | Wazuh + MISP (Docker) | 192.168.56.10 | 6 Go |
| VM Victime | Kali + agent Wazuh | 192.168.56.11 | 1 Go |
| VM SOAR | TheHive + Cortex (Docker) | 192.168.56.40 | 10 Go |

Deux réseaux VMware : **Host-only** (supervision, API) et **Bridged** (Internet).

## Partie 1 — Wazuh + MISP
- Agent Wazuh sur la victime, module FIM (surveillance de fichiers).
- MISP en Docker (port 8443), flux CIRCL OSINT et Botvrij.
- Script d'intégration `custom-misp.py` : Wazuh interroge l'API de MISP avec le hash SHA256.
- Règles personnalisées 100620 / 100621 / 100622 (alerte « IOC trouvé »).
- Test avec le fichier inoffensif **EICAR**.

## Partie 2 — TheHive + Cortex
- Dépôt officiel StrangeBee (profil « testing »), TheHive 6 et Cortex 4.2.
- Analyseurs : VirusTotal_GetReport_3_1 et MISP_2_1.
- Scénario : cas dans TheHive, observable (hash), analyse Cortex, verdict.
- Shuffle (SOAR) non déployé : limite de 16 Go de RAM. Présenté comme perspective.

## Documents
- [Rapport complet (PDF)](docs/Rapport-complet.pdf) — version Word : `docs/Rapport-complet.docx`
- [Présentation partie 1 (PDF)](docs/Presentation-partie1-Wazuh-MISP.pdf)

## Sécurité
- Aucune clé API ni mot de passe dans ce dépôt.
- Les mots de passe par défaut des outils doivent être changés avant tout usage réel.
- Environnement de **laboratoire** : certificats auto-signés.
- Les tests ont été faits uniquement sur nos propres machines.

## Perspectives
- Intégration Wazuh → TheHive (création automatique d'alertes).
- Automatisation avec Shuffle.
- Cortex Responders (actions de réponse).
