# Écrire en français sans les tics de l’IA

Une skill pour Claude et Codex qui aide à aller au fait dans un post LinkedIn, un mail ou un compte rendu.

**Avant**

> Dans le cadre de la préparation de notre réunion de jeudi, je me permets de vous demander s’il vous serait possible de m’envoyer les chiffres de mars avant mercredi midi.

**Après**

> Pour la réunion de jeudi, pourriez-vous m’envoyer les chiffres de mars avant mercredi midi?

La demande, le délai et la raison tiennent dans la même phrase. Le vouvoiement reste aussi.

## L’essayer

[Télécharger pour Claude](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-claude.zip) · [Télécharger pour Codex](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-codex.zip) · [Lire la skill](./plugins/ecriture-sans-signes-ia/skills/ecriture-sans-signes-ia/SKILL.md)

Après installation, colle ton brouillon à la suite d’une de ces demandes.

> Où commence vraiment mon post? Montre-moi les passages que tu couperais et explique pourquoi. Laisse le reste tel quel.

> Raccourcis ce mail. Garde le tutoiement, les dates et les réserves que j’ai formulées.

## Quelques choix de rédaction

| Ce que je remarque dans un brouillon | Ce que la skill propose |
| --- | --- |
| « Ce qui m’intéresse particulièrement dans ce projet, c’est de comprendre pourquoi les clients partent. » | « Dans ce projet, j’aime chercher pourquoi les clients partent. » |
| Une explication introduite par des deux-points en plein paragraphe | Relier les idées avec un mot courant si le sens le permet. « On a décalé la réunion parce que les chiffres manquaient. » |
| Une suite de « de plus », « par ailleurs » et « en outre » | Relire sans les connecteurs et garder ceux qui changent le sens. |
| « Ce projet a eu un impact considérable. » | Demander ce qui a changé et pour qui. |
| « Si les tests passent, on livre vendredi. » | Garder la condition. La livraison reste incertaine. |

J’ai choisi de coller le point d’interrogation au dernier mot, comme dans « Tu peux vérifier le total? ». C’est une préférence de rédaction. Les [conventions typographiques](https://vitrinelinguistique.oqlf.gouv.qc.ca/22039/la-typographie/espacement/espacement-avant-et-apres-les-signes-de-ponctuation-et-les-symboles) varient. Tu peux demander à la skill de suivre celles de ton équipe.

Un petit mot peut donner le ton de toute une phrase. Une anecdote peut expliquer pourquoi tu racontes cette histoire. Si tu hésites, demande un avis avant de réécrire.

## Installation

### Claude

1. Garde le [ZIP du plugin Claude](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-claude.zip) compressé.
2. Ouvre [Plugins](https://claude.ai/plugins), puis choisis **Ajouter** et **Télécharger un plugin**. Sélectionne le fichier.
3. Si ton interface propose plutôt **Personnaliser > Compétences**, utilise le [ZIP de la skill seule](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia.zip). Clique sur **+**, puis sur **Créer une compétence** et **Télécharger une compétence**.

Un seul des deux fichiers suffit. [Consulter le guide de Claude](https://support.claude.com/fr/articles/12512180-utiliser-les-competences-dans-claude).

### Codex

Avec la ligne de commande Codex, tu peux installer le plugin directement depuis ce dépôt.

```sh
codex plugin marketplace add aminab4/ecriture-sans-signes-ia
codex plugin add ecriture-sans-signes-ia@ecriture-fr
```

Si tu préfères utiliser le [ZIP Codex](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-codex.zip), décompresse-le dans un dossier que tu garderas. Ouvre un terminal dans le dossier contenant `.agents` et `plugins`, puis lance ces deux commandes à la place.

```sh
codex plugin marketplace add .
codex plugin add ecriture-sans-signes-ia@ecriture-fr
```

Dans une nouvelle conversation, demande à Codex d’utiliser la skill `ecriture-sans-signes-ia` pour relire ton texte. [Consulter la documentation des plugins](https://developers.openai.com/plugins/build/plugins).

## Origine du projet

J’ai commencé avec la [page d’aide de Wikipédia en français](https://fr.wikipedia.org/wiki/Aide:Identifier_l%27usage_d%27une_IA_g%C3%A9n%C3%A9rative) et le [guide anglophone](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), rédigés par les contributeurs de Wikipédia. J’y ai ajouté mes propres observations sur les brouillons en français, notamment sur les débuts de phrase, les deux-points et la ponctuation.

La skill ne détermine jamais qui a écrit un texte. Elle peut proposer de couper une généralité. Seule la personne qui écrit peut raconter ce qui lui est arrivé.

Si tu as un exemple où la version longue fonctionne mieux, ouvre une [discussion dans les issues](https://github.com/aminab4/ecriture-sans-signes-ia/issues) avec un extrait anonymisé et la raison pour laquelle tu le garderais.
