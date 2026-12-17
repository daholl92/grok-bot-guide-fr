# Pack de démarrage : outils et modèles pour un système de bots économe

Ce dossier contient tout ce qu’il faut pour mettre en place un système de bots économe : de petits scripts sans modèle de langage, des modèles et des compétences. Les scripts se chargent des tâches qui n’ont pas besoin de modèle de langage : compter, comparer, chercher, vérifier si quelque chose a changé. Le bot ne lit plus que ce qui demande vraiment du jugement, et vous économisez des tokens.

Les commentaires des scripts, leurs messages ainsi que les textes des modèles et des compétences sont restés en allemand. Votre bot lit aussi l’allemand : demandez-lui de vous expliquer et de vous proposer les choses en français.

Si quelque chose tourne déjà chez votre bot (par exemple une carte des tâches, un journal ou un veilleur), le bot ne remplace rien et n’installe rien en double. Il vous montre ce qu’il a trouvé, vous le signale et vous propose un plan pour combiner les deux. Il ne met en œuvre qu’après votre accord.

## Installation

Vous n’avez pas besoin de programmer. Collez la phrase suivante dans la conversation avec votre assistant principal :

> Lis https://daholl92.github.io/grok-bot-guide-fr/starter/EINRICHTUNG.md et installe pour moi le pack de démarrage. Vérifie d’abord ce que mon système contient déjà, puis présente-moi les propositions une par une. N’installe rien sans mon accord.

Le bot télécharge les fichiers, lance l’autotest, puis vous propose un par un ce qu’il mettrait en place.

## Contenu

- `werkzeugkasten/` : petits scripts pour Python 3 (3.9 ou plus récent). Autotest : `bash werkzeugkasten/test_werkzeugkasten.sh`
- `vorlagen/` : modèles pour la liste des tâches, les règles internes, la note de passation et autres
- `skills/` : compétences que votre bot peut enregistrer

La liste des outils (en allemand) se trouve dans [README_de.md](README_de.md), le guide d’installation détaillé (en allemand) dans [EINRICHTUNG_de.md](EINRICHTUNG_de.md).

Retour : [page d’accueil](https://daholl92.github.io/grok-bot-guide-fr/)
