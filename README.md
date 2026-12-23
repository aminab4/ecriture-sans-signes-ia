# Écrire en français sans les tics de l’IA

Une skill de relecture en français pour repérer les formules creuses et aller au fait dans un post LinkedIn, un mail ou un compte rendu.

**Avant**

> Dans le cadre de la préparation de notre réunion de jeudi, je me permets de vous demander s’il vous serait possible de m’envoyer les chiffres de mars avant mercredi midi.

**Après**

> Pour la réunion de jeudi, pourriez-vous m’envoyer les chiffres de mars avant mercredi midi?

La demande, le délai et la raison tiennent dans la même phrase. Le vouvoiement reste aussi.

## L’essayer

Choisis ton outil pour voir les étapes.

[ChatGPT](#chatgpt) · [Claude](#claude) · [Codex](#codex) · [Lire les consignes](./plugins/ecriture-sans-signes-ia/skills/ecriture-sans-signes-ia/SKILL.md) · [Proposer une tournure](#proposer-une-tournure)

Colle ensuite ton brouillon à la suite d’une de ces demandes.

> Où commence vraiment mon post? Montre-moi les passages que tu couperais et explique pourquoi. Laisse le reste tel quel.

> Raccourcis ce mail. Garde le tutoiement, les dates et les réserves que j’ai formulées.

## Quelques choix de rédaction

| Ce que je remarque dans un brouillon | Ce que la skill propose |
| --- | --- |
| « Ce qui m’intéresse particulièrement dans ce projet, c’est de comprendre pourquoi les clients partent. » | « Dans ce projet, j’aime chercher pourquoi les clients partent. » |
| « Votre offre décrit ce que j’aime faire : repérer une tâche lente ou répétitive et l’automatiser. » | « J’aime repérer les tâches qui prennent du temps ou qui se répètent, puis les automatiser. » |
| Une suite de « de plus », « par ailleurs » et « en outre » | Relire sans les connecteurs et garder ceux qui changent le sens. |
| « Ce projet a eu un impact considérable. » | Demander ce qui a changé et pour qui. |
| « Si les tests passent, on livre vendredi. » | Garder la condition. La livraison reste incertaine. |

Dans un paragraphe, je préfère intégrer l’explication à la phrase. La skill remplace les deux-points explicatifs par des mots courants comme « et », « avec » ou « puis » quand ils conviennent. Elle garde les deux-points dans les horaires, les liens, le code et les citations exactes.

J’ai choisi de coller le point d’interrogation au dernier mot, comme dans « Tu peux vérifier le total? ». C’est une préférence de rédaction. Les [conventions typographiques](https://vitrinelinguistique.oqlf.gouv.qc.ca/22039/la-typographie/espacement/espacement-avant-et-apres-les-signes-de-ponctuation-et-les-symboles) varient. Tu peux demander à la skill de suivre celles de ton équipe.

Un petit mot peut donner le ton de toute une phrase. Une anecdote peut expliquer pourquoi tu racontes cette histoire. Si tu hésites, demande un avis avant de réécrire.

## Installation

### ChatGPT

**Avec un projet, sans télécharger de fichier**

1. Ouvre [les consignes](./plugins/ecriture-sans-signes-ia/skills/ecriture-sans-signes-ia/SKILL.md). Copie le texte depuis le titre « Écriture sans signes d’IA » jusqu’à la fin, en laissant de côté les champs `name` et `description`.
2. Sur [ChatGPT](https://chatgpt.com/), clique sur **+** à côté de **Projets** et crée un projet « Relecture en français ».
3. Dans le projet, ouvre **⋯ → Paramètres du projet**. Colle le texte dans **Instructions** et enregistre.
4. Ouvre une conversation dans ce projet et colle ton brouillon. Ces consignes s’appliquent uniquement aux conversations du projet.

Pour un essai ponctuel, tu peux aussi coller les consignes et ton brouillon dans un seul message. [Guide des projets ChatGPT](https://help.openai.com/fr-fr/articles/10169521-projects-in-chatgpt).

**Si ton compte propose l’import de compétences**

Télécharge [la skill seule](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia.zip). Dans ChatGPT, ouvre **Plugins → Compétences → Ajouter → Importer depuis votre ordinateur**. Choisis le ZIP si le sélecteur accepte les archives. S’il demande un fichier Markdown, décompresse le ZIP et sélectionne `SKILL.md`. L’accès dépend de ton compte et des réglages de ton espace de travail. [Guide des compétences ChatGPT](https://help.openai.com/fr-fr/articles/20001066-skills-in-chatgpt).

### Claude

1. Garde le [ZIP du plugin Claude](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-claude.zip) compressé.
2. Ouvre [Plugins](https://claude.ai/plugins), puis choisis **Ajouter** et **Télécharger un plugin**. Sélectionne le fichier.
3. Si ton interface propose plutôt **Personnaliser > Compétences**, utilise le [ZIP de la skill seule](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia.zip). Clique sur **+**, puis sur **Créer une compétence** et **Télécharger une compétence**.

Un seul des deux fichiers suffit. [Consulter le guide de Claude](https://support.claude.com/fr/articles/12512180-utiliser-les-competences-dans-claude).

### Codex

**Depuis GitHub, sans ZIP**

1. Sur Windows, ouvre le menu Démarrer, recherche **PowerShell** et ouvre-le. Si tu travailles dans VS Code, tu peux aussi utiliser **Terminal → Nouveau terminal**. Sur macOS ou Linux, ouvre le Terminal.
2. Tape `codex --version` et appuie sur Entrée. Si la commande est introuvable, suis le [guide d’installation de Codex CLI](https://learn.chatgpt.com/docs/codex/cli), puis rouvre le terminal.
3. Dans ce même terminal, colle les commandes suivantes une par une. Appuie sur Entrée après chaque ligne et attends que la première commande se termine avant de lancer la seconde. Tu peux partir de n’importe quel dossier.

```powershell
codex plugin marketplace add aminab4/ecriture-sans-signes-ia
codex plugin add ecriture-sans-signes-ia@ecriture-fr
```

La première commande ajoute le catalogue. La seconde installe le plugin. Pour vérifier l’installation, lance `codex plugin list --marketplace ecriture-fr --json`. Tu dois voir `"installed": true` et `"enabled": true`.

Ouvre ensuite une **nouvelle conversation dans Codex** et essaie ce message.

> Utilise la skill ecriture-sans-signes-ia pour raccourcir ce mail en gardant le vouvoiement. « Je me permets de vous contacter afin de vous demander s’il vous serait possible de confirmer la date de livraison. »

<details>
<summary>Autre méthode si tu as déjà téléchargé le ZIP Codex</summary>

Utilise cette méthode uniquement si tu préfères installer la copie locale. Décompresse le [ZIP Codex](https://github.com/aminab4/ecriture-sans-signes-ia/releases/latest/download/ecriture-sans-signes-ia-codex.zip) dans un dossier que tu garderas. Ouvre le dossier contenant `.agents` et `plugins`. Sur Windows, clique dans la barre d’adresse de l’Explorateur, tape `powershell` et appuie sur Entrée.

Lance les deux commandes ci-dessous dans le terminal. Le point à la fin de la première ligne désigne le dossier ouvert.

```powershell
codex plugin marketplace add .
codex plugin add ecriture-sans-signes-ia@ecriture-fr
```

</details>

[Documentation des plugins Codex](https://developers.openai.com/plugins/build/plugins)

## Proposer une tournure

Tu remarques une expression qui revient souvent dans tes brouillons en français? [Propose-la sur GitHub](https://github.com/aminab4/ecriture-sans-signes-ia/issues/new?template=tournure.yml). Un exemple inventé ou anonymisé suffit. Tu peux aussi proposer une reformulation ou expliquer dans quel contexte tu garderais la phrase d’origine.

Les [suggestions](https://github.com/aminab4/ecriture-sans-signes-ia/issues) sont publiques. Pense à retirer les noms et les informations confidentielles.

## Origine du projet

J’ai commencé avec la [page d’aide de Wikipédia en français](https://fr.wikipedia.org/wiki/Aide:Identifier_l%27usage_d%27une_IA_g%C3%A9n%C3%A9rative) et le [guide anglophone](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), rédigés par les contributeurs de Wikipédia. J’y ai ajouté mes propres observations sur les brouillons en français, notamment sur les débuts de phrase, les deux-points et la ponctuation.

La skill ne détermine jamais qui a écrit un texte. Elle peut proposer de couper une généralité. Seule la personne qui écrit peut raconter ce qui lui est arrivé.
