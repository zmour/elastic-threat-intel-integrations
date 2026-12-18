# Lot 4 : décision Go / No-Go (threat-intel)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 11 retenu(s) (APPROVE), 0 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `ti_cyble` | Cyble Vision | APPROVE | Discuss 2024 (pas d'intégration dans Kibana) ; Sentinel « Cyble Vision » ; Google SecOps CYBLE_ASM / CYBLE_BIP | CEL : API Vision (alertes + IOC) | [lien](https://discuss.elastic.co/t/how-to-integrate-cyble-threat-intelligence-with-elk/366368) |
| `ti_cyfirma` | CYFIRMA DeCYFIR | APPROVE | Sentinel : 6 solutions Cyfirma ; Google SecOps CYFIRMA_DECYFIR | CEL : API DeCYFIR (IOC, surface d'attaque, comptes compromis) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Cyfirma%20Cyber%20Intelligence) |
| `ti_kela` | KELA (Monitor, Identity Guard) | APPROVE | Sentinel : KELAMonitor, KELAIdentityGuard, KELABrandControl | CEL : API KELA (alertes dark web, identifiants) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/KELAMonitor) |
| `ti_prodaft_usta` | PRODAFT USTA | APPROVE | Sentinel : 3 solutions USTA (IOC, prise de compte, fraude carte) | CEL : API USTA | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/PRODAFT%20USTA%20-%20IoC%20Threat%20Intelligence) |
| `ti_cognyte_luminar` | Cognyte Luminar | APPROVE | Sentinel : CognyteLuminar | CEL : API / TAXII Luminar (IOC + fuites) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/CognyteLuminar) |
| `whoisxml` | WhoisXML API | APPROVE | Sentinel : WhoisXML API (+ WhoisFreaks) | CEL : domaines nouvellement enregistrés / typosquatting (enrichment) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/WhoisXML%20API) |
| `ipinfo` | IPinfo | APPROVE | Sentinel : IPinfo | CEL : flux privacy / ASN / géoloc (enrichment) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/IPinfo) |
| `ti_xposedornot` | XposedOrNot | APPROVE | Sentinel : XposedOrNot | CEL : fuites par domaine (complète haveibeenpwned) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/XposedOrNot) |
| `ctm360` | CTM360 (CyberBlindspot, HackerView) | APPROVE | Sentinel : CTM360 | CEL : incidents DRP / surface d'attaque | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/CTM360) |
| `nordstellar` | NordStellar | APPROVE | Sentinel : NordStellar | CEL : fuites d'identifiants / dark web | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/NordStellar) |
| `thehive` | TheHive (StrangeBee) | APPROVE | Sentinel : TheHive | http_endpoint : webhooks (alertes, cases, audit) | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/TheHive) |
