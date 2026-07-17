# Helionis — Refonte et sécurisation d'un système d'information hybride

Projet réalisé dans le cadre du **Bloc 4 (RNCP 35078)**, en équipe de 4 (Juin 2026).

## Contexte

Helionis est une entreprise fictive du secteur des dispositifs médicaux connectés :
150 collaborateurs, 3 sites en France (Lyon — siège/DSI, Clermont-Ferrand — usine de
production, Grenoble — centre R&D). Le projet répond à une problématique concrète :

> Comment refondre un SI vieillissant, mono-site et sans haute disponibilité pour
> garantir résilience, sécurité et collaboration multi-sites, dans un contexte
> réglementaire exigeant (RGPD, NIS2) ?

Le SI existant reposait sur un serveur unique (AD mono-contrôleur = SPOF critique),
sans PRA, sans MFA, sans supervision et avec un réseau plat non segmenté.

## Ma contribution

Ce projet a été mené en équipe de 4. Mes contributions spécifiques, évaluées dans le
cadre des compétences RNCP, ont porté sur :

- **Analyse de risques (C4.2)** — construction de la matrice de risques
  impact/vraisemblance selon la méthodologie **EBIOS RM**, sur des scénarios tels que
  ransomware, vol d'identifiants, panne du serveur unique, fuite de données patients.
- **Conception de l'architecture cible (C4.4 — compétence éliminatoire)** —
  modélisation de l'architecture selon le cadre **ArchiMate**, à travers ses 4 vues
  complémentaires : vue métier (processus, acteurs, flux inter-sites), vue applicative
  (services, flux de données, intégrations), vue technologique (infrastructure, réseau,
  segmentation) et vue de déploiement (mapping composants / nœuds d'exécution).
- Référent Q&A sur les compétences C4.1 (contexte et enjeux), C4.9 (défense en
  profondeur) et C4.12 (cartographie réseau et inventaire).

## Architecture cible

**On-premise (Lyon — VMware)**
- `SRV-AD01` — Contrôleur de domaine principal, DNS, DHCP
- `SRV-FICHIERS` — Partages de fichiers, Windows Server Backup
- `SRV-SUPERVISION` — Zabbix 7.0
- `SRV-WAZUH` — SIEM Wazuh 4.11, Active Response
- `SRV-GLPI` — ITSM, inventaire (GLPI 10.0.17)
- `pfSense` — Firewall, IDS Suricata, VPN
- `PC-CLIENT01` — Poste utilisateur

**Microsoft Cloud (Azure + M365)**
- `VM-PRA-DC-AZURE` — Contrôleur de domaine secondaire (PRA)
- Azure Blob Storage — Sauvegarde immuable
- Microsoft Entra ID — Identité cloud
- Exchange Online, Teams, SharePoint/OneDrive
- Entra Connect Sync — Synchronisation hybride

Liaison inter-sites : tunnel OpenVPN.

## Choix techniques structurants

| Choix | Option retenue | Alternative écartée | Critère déterminant |
|---|---|---|---|
| Modèle cloud | Hybride Microsoft | Full cloud / Full on-prem | Contraintes usine, coût progressif |
| Continuité AD | DC actif-actif | DC standby + promotion | RTO quasi-nul, pas de risque de promotion manuelle |
| Tunnel inter-sites | OpenVPN | Azure VPN Gateway | Coût (0 € vs ~140 €/mois en lab) |
| SIEM | Wazuh 4.11 | Splunk / ELK / QRadar | Open source, all-in-one, Active Response natif |
| Supervision | Zabbix 7.0 | Nagios / PRTG / Prometheus | Maturité, agents natifs Windows |
| Sauvegarde externalisée | Azure Blob immuable | Veeam / NAS distant | Immuabilité native, coût, intégration Azure |

## Résultats mesurés (tests en lab)

| Indicateur | Cible | Résultat mesuré |
|---|---|---|
| RTO bascule identité (T01) | < 30s | ✓ validé |
| RPO réplication AD | — | ≈ 15s |
| RTO restauration ransomware (T02) | — | ≈ 8 min |
| RPO sauvegardes | — | ≈ 2 min |
| Composants supervisés | 100% | ✓ (Zabbix + Wazuh) |

## Défense en profondeur

- **Périmètre** : pfSense stateful, Suricata IDS, règles de segmentation LAN
- **Réseau** : segmentation par alias (serveurs / clients), blocage SMTP sortant
- **Identité** : MFA Entra ID, GPO de durcissement, politique de mots de passe
  (12 caractères, historique 5, verrouillage après 5 tentatives), gestion des accès
  à privilèges (PAM)
- **Données** : sauvegarde 3-2-1, Azure Blob immuable, PKI interne (Helionis-CA)
- **Détection** : Wazuh SIEM + Active Response, supervision Zabbix

## Démonstrations réalisées

1. **Détection et réponse automatique** — scan réseau détecté par Suricata, corrélé
   par Wazuh (règle 100100), blocage automatique de l'IP source (Active Response,
   sans intervention humaine).
2. **Supervision et ticketing automatique** — anomalie détectée par Zabbix, création
   automatique d'un ticket GLPI catégorisé et priorisé.
3. **Bascule PRA identité** — extinction simulée du contrôleur de domaine principal,
   bascule automatique vers le contrôleur de domaine Azure, reprise de la réplication.

## Budget (An 1)

- CAPEX : ~35 200 € (serveurs, licences, mise en œuvre, formation)
- OPEX annuel : ~23 000 € (M365 Business Standard pour 150 utilisateurs, Azure)
- Run : 0,5 ETP support N1/N2 interne, prestation N3 externalisée ponctuelle

## Trajectoire d'évolution

- **An 1 — Socle hybride** : AD haute disponibilité, Entra ID + MFA, M365, pfSense +
  Suricata, Wazuh, Zabbix, GLPI, sauvegarde immuable
- **An 3 — Consolidation** : VLANs 802.1Q en production, Azure VPN Gateway, Intune MDM,
  Conditional Access avancé, audit ISO 27001, SOC mutualisé
- **An 5 — Zero Trust** : architecture Zero Trust, micro-segmentation, SOC externalisé
  24/7, détection par IA/ML, certification ISO 27001, conformité NIS2 complète

## Contenu de ce dépôt

- [`docs/analyse-risques-ebios-rm.md`](docs/analyse-risques-ebios-rm.md) — détail de
  la matrice de risques EBIOS RM
- [`docs/architecture-archimate.md`](docs/architecture-archimate.md) — détail de la
  conception d'architecture selon le cadre ArchiMate

*Note : les diagrammes ArchiMate, le dossier écrit complet et les scripts
d'automatisation (ticketing GLPI) seront ajoutés ultérieurement.*

## Avertissement

Helionis est une entreprise fictive construite dans un cadre pédagogique
(certification RNCP 35078). L'infrastructure a été déployée et testée dans un
environnement de lab (VMware Workstation), pas en production.
