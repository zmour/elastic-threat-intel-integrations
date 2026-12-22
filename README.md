# Elastic integrations : Threat intelligence and attack surface

5 intégrations Elastic Agent / Fleet pour la threat intelligence, la déception et la surface d'attaque, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh analyst1 shodan
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `analyst1` | Analyst1 | Collect threat intelligence indicators tasked to an Analyst1 sensor with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23177](https://github.com/elastic/integrations/pull/23177) |
| `shodan` | Shodan | Collect the internet exposure (open services and vulnerabilities) of your public IP addresses from Shodan with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23172](https://github.com/elastic/integrations/pull/23172) |
| `haveibeenpwned` | Have I Been Pwned | Collect breached accounts of your domains and the breach catalog from Have I Been Pwned with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23163](https://github.com/elastic/integrations/pull/23163) |
| `thinkst_canary` | Thinkst Canary | Collect incidents from Thinkst Canary honeypots and Canarytokens with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23162](https://github.com/elastic/integrations/pull/23162) |
| `attackiq` | AttackIQ | Collect breach and attack simulation results from AttackIQ with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23178](https://github.com/elastic/integrations/pull/23178) |
| `censys` | Censys Attack Surface Management | Collect risk events from Censys Attack Surface Management (ASM) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23344](https://github.com/elastic/integrations/pull/23344) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `cofense_intelligence` | Cofense Intelligence (ThreatHQ) | APPROVE | Demande Elastic Discuss (avr. 2026) ; Sentinel (CofenseIntelligence) |
| `securityscorecard` | SecurityScorecard | APPROVE | Sentinel ; Splunkbase ; XSIAM ; Sumo Logic |
| `hyas_protect` | HYAS Protect | APPROVE | Sentinel (HYAS Protect) |
| `ti_vmray` | VMRay | APPROVE | Sentinel (VMRay) |
| `ti_joe_sandbox` | Joe Sandbox | APPROVE | Sentinel (JoeSandbox) |
| `ti_reversinglabs` | ReversingLabs | APPROVE | Sentinel (ReversingLabs) |
| `ti_silent_push` | Silent Push | APPROVE | Sentinel (SilentPush) |
| `ti_feedly` | Feedly Threat Intelligence | APPROVE | Sentinel (Feedly) |
| `ti_lumen` | Lumen Defender Threat Feed | APPROVE | Sentinel |
| `ti_cyjax` | Cyjax | APPROVE | Sentinel (Cyjax) |
| `ti_spur` | Spur | APPROVE (réserve) | Sentinel (Spur) |
| `netcraft` | Netcraft | APPROVE (réserve) | Sentinel (NetcraftIntegrationGateway) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `ti_cyble` | Cyble Vision | APPROVE | Discuss 2024 (pas d'intégration dans Kibana) ; Sentinel « Cyble Vision » ; Google SecOps CYBLE_ASM / CYBLE_BIP |
| `ti_cyfirma` | CYFIRMA DeCYFIR | APPROVE | Sentinel : 6 solutions Cyfirma ; Google SecOps CYFIRMA_DECYFIR |
| `ti_kela` | KELA (Monitor, Identity Guard) | APPROVE | Sentinel : KELAMonitor, KELAIdentityGuard, KELABrandControl |
| `ti_prodaft_usta` | PRODAFT USTA | APPROVE | Sentinel : 3 solutions USTA (IOC, prise de compte, fraude carte) |
| `ti_cognyte_luminar` | Cognyte Luminar | APPROVE | Sentinel : CognyteLuminar |
| `whoisxml` | WhoisXML API | APPROVE | Sentinel : WhoisXML API (+ WhoisFreaks) |
| `ipinfo` | IPinfo | APPROVE | Sentinel : IPinfo |
| `ti_xposedornot` | XposedOrNot | APPROVE | Sentinel : XposedOrNot |
| `ctm360` | CTM360 (CyberBlindspot, HackerView) | APPROVE | Sentinel : CTM360 |
| `nordstellar` | NordStellar | APPROVE | Sentinel : NordStellar |
| `thehive` | TheHive (StrangeBee) | APPROVE | Sentinel : TheHive |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
