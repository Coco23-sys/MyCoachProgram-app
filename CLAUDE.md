# CLAUDE.md — CoachProgram

## Présentation du projet

CoachProgram est une application web dédiée à la programmation sportive.
Elle a pour objectif de permettre aux utilisateurs de planifier leurs séances,
organiser leurs entraînements et suivre leur progression.

Le projet est actuellement en cours de développement.

## Règles de développement

### HTML5 sémantique

- Utiliser des balises HTML5 sémantiques : `header`, `nav`, `main`,
  `section`, `article`, `footer`.
- Respecter la hiérarchie des titres (`h1`, `h2`, `h3`).
- Assurer la validité et la lisibilité du HTML.
- Éviter les éléments HTML utilisés uniquement pour la mise en forme.


## Accessibilité — RGAA AA et Design System CoachProgram

Toute interface développée doit respecter les fondations et les composants définis dans le Design System CoachProgram, avec un objectif de conformité RGAA niveau AA.

### 1. Contrastes et couleurs

Respecter strictement les couleurs du Design System :

| Usage | Couleur | Exigence |
|---|---|---|
| Texte principal | `#0F172A` | Contraste 17,9:1 sur blanc |
| Texte secondaire | `#334155` | Contraste 10,4:1 sur blanc |
| Texte atténué | `#475569` | Contraste 7,6:1 sur blanc |
| Bordure / champ | `#64748B` | Contraste 4,8:1 sur blanc |
| Bordure décorative | `#CBD5E1` | Usage décoratif uniquement |
| Fond de page | `#F1F5F9` | Fond général |
| Fond / surface | `#FFFFFF` | Cartes, champs et modales |
| Action principale | `#334155` | Boutons principaux |
| Action / survol | `#1E293B` | État hover |
| Accent / énergie | `#0F766E` | Liens, progression et mises en avant |
| Erreur | `#B91C1C` | Erreurs explicites |
| Succès | `#15803D` | Confirmations |
| Alerte | `#B45309` | Informations nécessitant une attention |
| Information | `#1D4ED8` | Messages informatifs |
| Focus | `#2563EB` | Contour de focus |

Règles de contraste :

- Texte courant : ratio minimum de 4,5:1.
- Texte de grande taille (24 px minimum ou 18,66 px en gras) : ratio minimum de 3:1.
- Composants d'interface et indicateurs visuels nécessaires à leur compréhension : ratio minimum de 3:1 avec les couleurs adjacentes.
- Ne jamais utiliser la couleur seule pour transmettre une information.
- La couleur décorative `#CBD5E1` ne doit jamais être utilisée seule pour délimiter un champ ou un composant interactif.
- Toujours vérifier le contraste réel de chaque combinaison de couleurs.

### 2. Typographie

Utiliser la police Inter, conformément au Design System.

| Élément | Taille | Interligne | Graisse |
|---|---|---|---|
| H1 | 32 px | 48 px | 700 |
| H2 | 24 px | 36 px | 600 |
| H3 | 20 px | 30 px | 600 |
| Corps de texte | 16 px | 24 px | 400 |
| Liens | 16 px | 24 px | 400 |
| Boutons | 16 px | 24 px | 600 |

Règles :

- Respecter la hiérarchie des titres HTML.
- Ne pas utiliser les tailles de texte uniquement pour des raisons décoratives.
- Prévoir une mise en page lisible et adaptable au zoom.
- Éviter les textes trop petits pour les aides et informations secondaires.

### 3. Boutons et actions

Bouton principal :

- Fond `#334155`.
- Texte blanc.
- Padding de 12 px en haut et en bas, 24 px à gauche et à droite.
- État hover avec fond `#1E293B`.
- État focus avec contour visible de 2 px en `#2563EB`.
- État disabled visuellement distinct et non interactif.

Bouton secondaire :

- Bordure de 2 px en `#334155`.
- Texte et fond respectant les contrastes requis.
- États default, hover, focus et disabled clairement définis.

Règles d'accessibilité :

- Utiliser des boutons HTML natifs.
- Garantir une activation au clavier avec Entrée et Espace.
- Ne pas supprimer l'indicateur de focus.
- Ne pas communiquer l'état d'un bouton uniquement par sa couleur.

### 4. Champs de formulaire

- Utiliser un label visible et associé à chaque champ.
- Ne jamais remplacer le label par un placeholder.
- Bordure standard de `#64748B`.
- Respecter les états default, hover, focus, disabled et error.
- Prévoir un contour focus visible de 2 px.
- Associer les aides et erreurs aux champs concernés.
- Les messages d'erreur doivent être explicites et compréhensibles.

Gestion des erreurs :

- Le rouge ne doit jamais être le seul indicateur d'erreur.
- Utiliser une bordure renforcée, une icône et un message explicite sous le champ.
- Exemple : « Saisissez une adresse email valide, par exemple prenom@exemple.fr. »
- Associer le message au champ avec `aria-describedby`.
- Utiliser `aria-invalid="true"` lorsque le champ est invalide.

Gestion des mots de passe :

- Afficher les critères de validation sous le champ.
- Exemple : « 8 caractères minimum, dont un chiffre. »
- Ne pas rendre les critères accessibles uniquement au survol.

### 5. Pastilles de filtre et navigation

Pastilles de filtre :

- Padding de 6 px vertical et 16 px horizontal.
- État sélectionné identifiable par une coche et un contraste renforcé.
- Ne jamais utiliser la couleur seule pour distinguer l'état sélectionné.
- Prévoir un état focus visible.

Navigation :

- État actif identifiable par un soulignement et une graisse renforcée.
- État hover distinct.
- État focus avec contour visible.
- Ne jamais utiliser uniquement la couleur pour indiquer la page active.
- Utiliser les éléments HTML adaptés à la navigation.

### 6. Cartes et alertes

Cartes d'exercice :

- Padding de 16 px.
- Espacement interne de 12 px.
- Informations essentielles accessibles sans interaction supplémentaire.
- Images informatives accompagnées d'un texte alternatif pertinent.

Alertes :

- Utiliser une icône et un texte explicite.
- Succès : `#15803D`.
- Erreur : `#B91C1C`.
- Prévoir une bordure et un texte lisibles.
- Ne jamais transmettre un état uniquement par sa couleur.

Exemple :
- Succès : « Séance enregistrée. Elle apparaît dans votre calendrier. »
- Erreur : « Enregistrement impossible. Vérifiez votre connexion puis réessayez. »

### 7. Focus et navigation clavier

- Tous les éléments interactifs doivent être accessibles au clavier.
- Respecter un ordre de tabulation logique.
- Garantir un focus visible avec un contour de 2 px en `#2563EB`.
- Ne jamais supprimer le focus sans proposer un remplacement visible.
- Éviter les pièges au clavier.
- Permettre de quitter chaque composant interactif au clavier.
- Prévoir des zones cliquables d'au moins 48 px de hauteur lorsque possible, conformément au Design System.

### 8. Responsive et ergonomie

- Adopter une approche mobile-first.
- Respecter la grille du Design System.
- Mobile : 4 colonnes, marges de 16 px, gouttière de 16 px.
- Bureau : 12 colonnes, marges de 80 px, gouttière de 24 px.
- Boutons et champs : arrondis de 8 px.
- Cartes : arrondis de 12 px.
- Pastilles : arrondis de 999 px.
- Garantir une utilisation au zoom et sur petits écrans.
- Éviter les débordements horizontaux.

### 9. Référentiel et bonnes pratiques

- Respecter le RGAA et viser le niveau AA.
- Utiliser des balises HTML5 sémantiques.
- Fournir des alternatives textuelles adaptées.
- Assurer la compatibilité avec les lecteurs d'écran.
- Utiliser les attributs ARIA uniquement lorsque nécessaire.
- Vérifier les contrastes, la navigation clavier et les formulaires.
- Respecter les fondations visuelles et les composants documentés dans Figma.
- Ne jamais inventer un état de composant sans vérifier sa cohérence avec le Design System.

### CSS et design system

- Respecter les couleurs, la typographie et les espacements définis dans Figma.
- Utiliser des variables CSS pour les couleurs et les valeurs récurrentes.
- Privilégier une approche responsive et mobile-first.
- Éviter les styles inline.
- Favoriser des composants et classes CSS réutilisables.

### Conventions Git

- `main` : branche stable.
- `integration` : branche de regroupement et de validation.
- `feature/nom-fonctionnalite` : branche de développement d'une fonctionnalité.

Conventions de commits :

- `feat:` ajout d'une fonctionnalité
- `fix:` correction d'un bug
- `docs:` documentation
- `style:` modifications de mise en forme
- `refactor:` amélioration du code sans changement fonctionnel
- `test:` ajout ou modification de tests
- `chore:` maintenance et configuration

Les fonctionnalités doivent être développées sur une branche dédiée,
puis intégrées dans `integration` avant validation sur `main`.

### Docker et sécurité

- Utiliser Docker Compose pour lancer l'environnement de développement.
- Utiliser un bind mount pour le dossier `public`.
- Ne jamais versionner le fichier `.env`.
- Maintenir un fichier `.env.example` sans secrets réels.
- Ne pas exposer inutilement les ports des services internes.
- Préserver les données persistantes PostgreSQL.

### Bonnes pratiques

- Produire un code lisible, maintenable et réutilisable.
- Éviter les duplications.
- Respecter les conventions de nommage.
- Ne pas introduire de dépendances inutiles.
- Documenter les changements importants.
- Vérifier le fonctionnement avant chaque intégration.
