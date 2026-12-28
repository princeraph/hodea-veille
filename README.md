# hodea-veille

Veilles récurrentes de la plateforme Hodea (dépôt privé `princeraph/Hodea`),
lancées ici parce que les minutes Actions d'un dépôt **public** sont gratuites.
Même modèle qu'`ahome-releases` et `mirei-releases`.

| Workflow | Quand | Ce qu'il fait |
|---|---|---|
| `veille-supabase.yml` | lundi et jeudi, 12:23 UTC | le projet Supabase répond-il ? Trois essais à 90 s d'écart avant de conclure, puis un pouls écrit dans la table `pouls` (les lectures ne comptent pas comme activité) ; issue « Supabase ne répond pas » dans Hodea, refermée au premier passage vert |
| `fraicheur-preuves.yml` | lundi, 13:17 UTC | échéance des preuves du catalogue ; issue « Preuves à revérifier » dans Hodea |

## Ce qui arrive sur la machine, et donc dans les journaux publics

Une extraction partielle de Hodea, huit fichiers, tous déjà publiés sur le
site : `data/catalogue.json`, `contenu/journal.json`, `contenu/nouvelles.json`,
`site/parcours.html`, et quatre outils. Jamais `docs/`.

Les outils restent dans Hodea : rien n'est copié ici, rien ne peut dériver.

## Le secret

`HODEA_TOKEN` : jeton GitHub à grain fin, limité au dépôt `princeraph/Hodea`,
permissions **Contents : Read** et **Issues : Read and write**. **Sans
date d'expiration**, choix du propriétaire (7 décembre 2026). En cas de doute
sur une fuite : le révoquer, en créer un autre aux mêmes droits, remplacer le
secret.
