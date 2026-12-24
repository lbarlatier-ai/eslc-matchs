# Rapport de la sonde FFF

- Horodatage (UTC) : 2026-12-24T07:38:24.007927+00:00
- IP sortante du runner GitHub : 135.119.109.172
- **Verdict : BLOQUÉE : aucun endpoint api-dofa.fff.fr ne répond 200 depuis les serveurs GitHub (voir codes dans le rapport)**

| Test | Code HTTP | Type | ACAO | Akamai | Erreur |
|---|---|---|---|---|---|
| fiche club (.json) | 403 | text/html | - | oui | - |
| equipes du club (.json) | 403 | text/html | - | oui | - |
| site public www.fff.fr | 403 | text/html | - | oui | - |
| ancien schema /api/club/… | 403 | text/html | - | oui | - |
| nouveau host prd-aws | - | - | - | - | URLError: <urlopen error [Errno -2] Name or service not known> |
| fiche club + Origin https://lbarlatier-ai.github.io | 403 | text/html | - | oui | - |
