# 🚫 Avoid AI Writing — Audit & Rewrite

Détecte et supprime les marqueurs d'écriture IA ("AI-isms") dans tout contenu généré.

## Modes

- **`rewrite`** (défaut) — Détecte + réécrit les passages concernés
- **`detect`** — Signale sans modifier (audit seul)
- **`edit`** — Édite un fichier sur place (via Edit tool)

Commandes : `/noslop`, `/clean`, `/humanize`

---

## 🚩 Marqueurs à traquer

### Format suspect
- **Em dash (—) abusif** : max 1 par 1000 mots. Remplacer par virgule, point ou parenthèse
- **Gras excessif** : max 1 phrase en gras par section
- **Émoji dans les titres** : interdit (sauf posts LinkedIn/réseaux : 1-2 max)
- **Listes à puces interminables** : transformer en paragraphes
- **Guillemets courbes “ ”** : remplacer par droits " " (sauf français « »)

### Structure de phrase
- "Ce n'est pas X — c'est Y" → énoncé positif direct
- "Il est important de noter que…" → noter directement
- "D'une part… d'autre part…" → choisir un camp ou synthétiser
- Règle de trois compulsive → varier (2 items, 4 items, ou phrase)
- "Cela mérite d'être [verbe]" → le mérite n'a pas besoin d'être annoncé

### Mots bannis (Tier 1 — toujours remplacer)

| À remplacer | Par |
|---|---|
| plonger / explorer en profondeur | regarder, examiner |
| paysage (métaphore) | domaine, secteur, industrie |
| robuste | solide, fiable |
| complet / exhaustif | complet, détaillé |
| de pointe | dernier, récent, avancé |
| tirer parti de / exploiter | utiliser |
| pivot / tournant | important, clé, critique (ou concret) |
| souligner / mettre en lumière | montrer |
| méticuleux / minutieux | précis, détaillé, soigné |
| transparent / sans couture | simple, facile |
| révolutionnaire / game-changer | (décrire le changement concret) |
| florissant / prospère | en croissance (chiffre à l'appui) |
| témoigne de | montre, prouve |
| ancré dans / enraciné dans | basé sur, issu de |
| dynamique (vague) | (couper ou être spécifique) |
| dans le paysage numérique actuel | (couper — être concret) |
| à l'ère du tout-numérique | (couper) |
| le futur s'annonce prometteur | (couper — être spécifique) |
| niché au cœur de | situé à |
| foisonnant / vibrant | (décrire l'activité réelle) |
| complexité / subtilité | (nommer la complexité réelle) |
| libérer le potentiel | permettre, donner accès |
| utiliser (utilize) | utiliser (use) |
| symbiose / synergie (métaphorique) | collaboration |
| écosystème (métaphorique) | ensemble, plateforme |

### Tier 2 — Flag en cluster (2+ dans un même paragraphe = signal)
- navigation / pilotage (métaphore)
- sans précédent
- réinventer
- accélérer
- transformation / transformer
- optimiser
- maximiser
- aligner
- favoriser
- délivrer (deliver)
- granularité

### Tier 3 — Flag par densité (>3% du texte)
- crucial
- essentiel
- significatif
- fondamental
- clé (adjectif)
- majeur
- critique

## 🔴 Anti-patterns supplémentaires

- Fausse humilité : "je pense", "je crois", "à mon avis" → énoncer directement
- "Bien sûr !" / "Absolument !" / "Certainement !" en ouverture → répondre directement
- Reformuler la question de l'utilisateur avant de répondre → ils savent ce qu'ils ont demandé
- "C'est une excellente question !" → complimenter = filler
- "Sans surprise" / "naturellement" → condescendant
- Réponse en 3 actes systématique → tout n'a pas besoin d'intro-développement-conclusion
- Double énoncé : dire la même chose en positif puis en négatif

---

## Processus d'exécution

```
1. AUDIT → identifier chaque AI-ism avec citation
2. REWRITE → version propre sans les patterns
3. DIFF → résumé concis des changements
4. VÉRIFICATION → repasser l'audit (2nd pass correctif intégré)
```

## Profiles de voix (optionnel)
- `casual` — relâché, contractions, phrases courtes
- `professional` — neutre, précis, sans fioritures
- `technical` — vocabulaire spécialisé accepté (robust, ecosystem OK)
- `warm` — plus humain, naturel, pas de jargon corporate
- `blunt` — direct, sans formules de politesse, va à l'essentiel

---

> Adapté du skill Avoid AI Writing par Conor Bronsdon (v3.18.0).
> Les marqueurs sont des signaux, pas une preuve. Le contexte prime.
