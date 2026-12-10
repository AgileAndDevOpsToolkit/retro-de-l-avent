# 🎄 La rétro de l'Avent

> **👉 Utiliser le site : <https://advent-retro.agiletoolkit.fr/>**

24 portes, 24 questions, une équipe qui grandit ensemble.

« La rétro de l'Avent » est une petite application web qui transforme une rétrospective d'équipe en calendrier de l'Avent : chaque case cache une question de rétro tirée au hasard.

## Principe de la rétro

1. Préparez une liste de questions de rétrospective (au moins 24).
2. Chargez-les dans l'application : un calendrier de 24 portes est généré.
3. À tour de rôle, chaque membre de l'équipe choisit une porte et l'ouvre.
4. La personne qui a ouvert la porte répond en premier, puis toute l'équipe peut participer à la discussion.
5. Les portes ouvertes restent ouvertes, avec la question visible en plus petit, jusqu'à ce que les 24 soient ouvertes. 🎉

## Utilisation

### Fournir les questions

Une ligne = une question. Deux possibilités :

- **Fichier texte (`.txt`)** : glisser-déposer le fichier sur la zone prévue, ou cliquer pour le parcourir.
- **Copier-coller** : coller directement les questions dans la zone de texte.

Un fichier d'exemple est fourni : [questions.txt](questions.txt).

### Règles

- Les lignes vides sont ignorées.
- **Moins de 24 questions** : une popup d'erreur (« Pas assez de question ») s'affiche et le calendrier n'est pas créé.
- **Plus de 24 questions** : 24 questions sont tirées au sort parmi toutes celles fournies.
- Les questions sont réparties aléatoirement derrière les portes.

### Dans le calendrier

- Cliquer sur une porte affiche la question dans une fenêtre, avec un bouton **📋 Copier la question** (pratique pour la coller dans votre outil de visioconférence ou de tchat).
- Une barre de progression indique le nombre de portes ouvertes.
- Le bouton **Modifier les questions** permet de revenir à l'écran de saisie.

## Confidentialité

Tout se passe dans votre navigateur : les questions ne sont ni envoyées ni stockées sur un serveur.

## Développement

Application statique en HTML / CSS / JavaScript « vanilla », sans dépendance ni étape de build : tout le code est dans [index.html](index.html).

Pour la lancer en local, servez simplement le dossier avec n'importe quel serveur web statique, par exemple :

```bash
php -S localhost:8000
```

puis ouvrez <http://localhost:8000>.

## Déploiement

Le site est publié sur <https://advent-retro.agiletoolkit.fr/> (le domaine est déclaré dans le fichier [CNAME](CNAME)).

## Documentation

Les prompts utilisés pour développer l'application avec l'IA sont conservés dans [doc/ai-prompts/](doc/ai-prompts).