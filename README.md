# gousset-flux

Données publiques signées pour **Gousset Connecté** (ADR 0037 du dépôt budget--planner-). Aucune donnée personnelle :
seulement des taux et des ventes immobilières publiques, publiés chaque lundi sur
https://bastiensabos.github.io/gousset-flux/v1/.

| Fichier | Contenu | Source |
|---|---|---|
| `taux.json` | Livret A, LDDS, LEP et leur date ; inflation sur 12 mois | `sources/livrets.json` (à la main) ; Insee, série BDM 011814632 |
| `credit.json` | Taux moyen des nouveaux crédits à l'habitat | `sources/manuel.json` (à la main), ou Webstat avec le secret `WEBSTAT_API_KEY` |
| `logement-<dép>.json` | Prix au m² des 200 ventes les plus récentes par commune et par type, sur 3 ans | DVF géolocalisées (data.gouv.fr), Licence ouverte |

Chaque fichier est signé (ECDSA P-256) par la clé du secret `FLUX_SIGNING_KEY` ; l'application refuse tout fichier
non signé, plus ancien, ou d'un autre département. `flux.pub` est la clé publique que l'application contient (`FeedKey.kt`) : la tâche refuse de publier si le secret ne lui correspond pas.

- **Chaque lundi** : `.github/workflows/publier.yml` reconstruit et signe les taux, puis un second job, sans la clé, les publie. Les ventes DVF ne se retéléchargent que si
  DVF a été mis à jour depuis la dernière construction (date notée dans `etat-dvf.json` sur gh-pages), ou si elle a plus
  de 200 jours ; la case « logements » force le retéléchargement.
- **À la main** : `sources/livrets.json` le 1er février et le 1er août ; `sources/manuel.json` (crédit) chaque mois,
  après la publication « Crédits aux particuliers » de la Banque de France.
- **En local** : `python3 build.py --out public --key flux.pem` (Python 3.10+ et openssl).
