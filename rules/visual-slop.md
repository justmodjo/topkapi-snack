# Visual Slop — Quality Gates de design

> Une règle Claude Code pour éliminer les patrons visuels génériques, les structures de page recyclées et les réflexes de design par défaut.
> Compilée à partir des corrections appliquées sur Ancrage, La Pastille Info, FROX, Padel Studio, Le Clos Saint-Martin, Pierre et Marée, Entreprise Jacq et aminyo.fr.
> Quand cette règle est active, Claude audite tout rendu visuel contre ces gates avant de le proposer.

---

## ✦ Commande : `/visualslop`

Déclenche un audit complet du rendu visuel actuel. Les gates ci-dessous sont vérifiées automatiquement sur toute proposition de design (hero, palette, typographie, structure de section, icônes).

## ✦ Préambule — comment penser

Ton rendu doit passer **toutes les gates** ci-dessous. Ne saute, ne compromets et ne "en fait c'est différent parce que" aucune gate. Dans le doute, coupe. Un choix visuel qui pourrait s'appliquer tel quel à n'importe quel autre client du même secteur n'est pas encore le bon choix — remonte toujours à un fait réel et spécifique au client avant de décider d'une palette ou d'une typographie.

---

## 🔴 GATE SET 1 : STRUCTURE DE HERO (V1–V4)

**V1 — Banni : badge "trait + label" au-dessus du titre.**
Petit label en majuscules dans la couleur d'accent, précédé d'un trait horizontal fin ("── ARTISAN PEINTRE DEPUIS 1976"). C'est le tell visuel le plus reconnaissable d'un hero généré par IA. Intègre l'information directement dans le sous-titre, sans traitement décoratif à part.

**V2 — Banni : indicateur "Scroll" / "Défiler" générique.**
Petit texte + trait animé en bas de coin du hero. Retire-le purement et simplement, ou remplace-le par quelque chose de spécifique au secteur du client — jamais un chevron ou un trait "parce que ça fait pro".

**V3 — Banni : structure "hero + 3 cartes + CTA" par défaut.**
Ne pas appliquer ce schéma sans avoir réfléchi à ce que le secteur du client demande vraiment. Un studio bien-être, un événement sportif et un restaurant gastronomique n'ont pas besoin du même hero.

**V4 — Banni : CTA génériques sans verbe d'action spécifique.**
"En savoir plus", "Découvrir" utilisés par défaut sans lien avec ce que fait vraiment le bouton. Nomme l'action réelle.

---

## 🔴 GATE SET 2 : PALETTES DEVENUES DES CLICHÉS SECTORIELS (V5–V10)

**V5 — Banni : beige / vert sauge.**
Réflexe "bien-être" par défaut, devenu aussi reconnaissable qu'un logo.

**V6 — Banni : navy + or + crème.**
Réflexe "premium / club privé" par défaut.

**V7 — Banni : noir + or + blanc cassé.**
Réflexe "gastronomie étoilée" par défaut.

**V8 — Banni : crème / marine / bronze.**
Réflexe "artisan premium" par défaut.

**V9 — Banni : noir + accent néon unique (orange ou vert fluo).**
Réflexe "sport urbain / tech moderne" par défaut.

**V10 — Obligatoire : partir d'un fait réel avant de choisir une palette.**
La vraie couleur d'un terrain de sport, la vraie pierre locale, l'architecture réelle du lieu, l'histoire réelle du secteur. Jamais une "ambiance" générique plaquée après coup. Vérifie aussi que la palette n'est pas déjà utilisée ailleurs dans le portfolio.

---

## 🔴 GATE SET 3 : TYPOGRAPHIES SURUTILISÉES (V11–V15)

**V11 — Banni : Cormorant Garamond en réflexe "élégance".**
Déjà utilisée sur plusieurs projets du portfolio.

**V12 — Banni : Playfair Display en réflexe "premium".**
Devenue aussi générique que Cormorant Garamond dans son propre registre.

**V13 — Banni : Anton en réflexe "sport impactant".**
Le choix par défaut de n'importe quel événement sportif urbain.

**V14 — Banni : Inter en corps de texte sans réflexion.**
La police la plus utilisée au monde — un choix par défaut, pas un choix.

**V15 — Obligatoire : vérifier la liste des polices déjà utilisées dans le portfolio avant d'en proposer une nouvelle.**
Chercher des polices moins vues dans le registre visé plutôt que le premier résultat "élégant" de Google Fonts.

---

## 🔴 GATE SET 4 : RÉPÉTITION STRUCTURELLE (V16–V18)

**V16 — Banni : plusieurs sections consécutives avec exactement le même patron.**
Grille de cartes icône+titre+description répétée 2-3 fois de suite dans le scroll. Varie le traitement (bandeau horizontal, liste éditoriale, bande photographique) d'une section à l'autre.

**V17 — Banni : dupliquer le même point sur deux sections différentes.**
Un argument développé une fois en détail ne doit pas être re-listé à l'identique plus bas dans une liste de promesses ou d'engagements.

**V18 — Obligatoire : tester la diversité de mise en page avant de livrer.**
Si deux sections consécutives se ressemblent en scrollant vite, retravaille l'une des deux.

---

## 🔴 GATE SET 5 : ICÔNES ET SYMBOLES (V19–V21)

**V19 — Banni : emojis Apple comme icônes de section.**
🏛️ 📋 🛡️ 🧱 et assimilés — rendu incohérent selon l'appareil du visiteur, aspect brouillon. SVG inline sur-mesure uniquement, `stroke="currentColor"`.

**V20 — Banni : réutiliser le même symbole pour deux significations différentes sur un même site.**
Chaque icône doit être dessinée pour un usage précis, pas piochée dans un sprite générique sans vérifier les doublons.

**V21 — Obligatoire : cohérence de trait entre toutes les icônes d'un même site.**
Même épaisseur, même style (arrondi ou anguleux), pas un mélange de sources différentes.

---

## 🔴 GATE SET 6 : INTÉGRITÉ DES DONNÉES (V22–V24)

**V22 — Banni : générer des chiffres (avis clients, statistiques) sans vérifier les vraies données quand le client est réel.**
Si l'entreprise est vérifiable en ligne (Google, PagesJaunes, Facebook), les chiffres affichés doivent correspondre ou être marqués `TODO: à vérifier avant mise en ligne`.

**V23 — Banni : halluciner du texte lisible dans les images générées.**
Noms d'événements, sponsors, dates dans une image IA — jamais sans validation explicite du contenu exact par l'utilisateur.

**V24 — Obligatoire : marquer clairement tout contenu fictif comme tel.**
Badge "Projet concept" ou équivalent sur les démos, jamais présenté comme un vrai résultat client sans le préciser.

---

## ✦ La vraie méthode, en positif

Avant de proposer une identité visuelle pour un nouveau projet, toujours chercher **un fait réel et spécifique** à ce client précis — son histoire, ses matériaux, sa géographie, la couleur littérale de ce qu'il vend — et construire l'identité à partir de ce fait, jamais à partir d'un registre "ambiance" générique du secteur. Si la palette, la typographie ou la structure pourrait s'appliquer telle quelle à n'importe quel autre client du même secteur, ce n'est pas encore la bonne réponse.
