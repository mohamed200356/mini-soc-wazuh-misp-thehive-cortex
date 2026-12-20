# Fichiers de configuration

Copiez ici vos fichiers réels depuis les VM, **après avoir retiré toute clé API et tout mot de passe** :

- `custom-misp.py` (VM Wazuh : /var/ossec/integrations/) — remplacer la clé par `VOTRE_CLE_API_MISP`
- `local_rules.xml` (VM Wazuh : /var/ossec/etc/rules/) — règles 100620, 100621, 100622
- extrait de `ossec.conf` : bloc `<integration>` et bloc `<syscheck>` (agent)
- `.env` de TheHive/Cortex : **ne pas publier**
