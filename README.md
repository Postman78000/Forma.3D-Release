# Forma Studio — Versions

Téléchargements et nouveautés de chaque version de Forma Studio, de la plus récente à la plus ancienne.

## ⬇️ Télécharger la dernière version : Forma Studio 2.0.8

- [Forma.Studio_2.0.8_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.8/Forma.Studio_2.0.8_x64-setup.exe)
- [Page de la release et notes de version](https://github.com/Postman78000/Forma.3D-Release/releases/latest)

Documentation : [wiki](https://github.com/Postman78000/Forma.3D-Release/wiki)

---

## Forma Studio 2.0.8 — 12 décembre 2026

#### Évolutions

- Agent modeleur : l’agent analyse d’abord le plan ou le croquis, ordonne les opérations selon leurs dépendances et peut revenir à une étape antérieure pour reconstruire dans un autre ordre.

**Téléchargements :** [Forma.Studio_2.0.8_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.8/Forma.Studio_2.0.8_x64-setup.exe)

---

## Forma Studio 2.0.7 — 12 décembre 2026

#### Évolutions

- Choix des clients IA à l’installation : l’installateur demande quels clients configurer (Claude, GitHub Copilot, Cursor, Codex, Gemini CLI, Mistral Vibe, Grok Build), plusieurs choix possibles, et n’installe que leurs fichiers.

**Téléchargements :** [Forma.Studio_2.0.7_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.7/Forma.Studio_2.0.7_x64-setup.exe)

---

## Forma Studio 2.0.6 — 12 décembre 2026

#### Évolutions

- Agent IA et pièces symétriques : l’agent « forma3d-modeler » modélise une seule moitié d’une pièce symétrique, la copie avec la copie en miroir puis réunit les deux corps, au lieu de redessiner l’autre moitié.

**Téléchargements :** [Forma.Studio_2.0.6_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.6/Forma.Studio_2.0.6_x64-setup.exe)

---

## Forma Studio 2.0.5 — 12 décembre 2026

#### Évolutions

- Agent IA pour Cursor : l’installateur prépare aussi le sous-agent « forma3d-modeler » et le serveur MCP pour Cursor (.cursor/).

**Téléchargements :** [Forma.Studio_2.0.5_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.5/Forma.Studio_2.0.5_x64-setup.exe)

---

## Forma Studio 2.0.4 — 12 décembre 2026

#### Évolutions

- Agent IA pour d’autres clients : l’installateur prépare aussi l’agent « forma3d-modeler » et le serveur MCP pour GitHub Copilot (VS Code), OpenAI Codex, Gemini CLI, Mistral Vibe et Grok Build, en plus de Claude Code et Claude Desktop.

**Téléchargements :** [Forma.Studio_2.0.4_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.4/Forma.Studio_2.0.4_x64-setup.exe)

---

## Forma Studio 2.0.3 — 12 décembre 2026

#### Évolutions

- Grille d'esquisse : unités (traits principaux) et dixièmes (traits secondaires) qui suivent le zoom par puissances de 10, comme dans la vue 3D.

**Téléchargements :** [Forma.Studio_2.0.3_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.3/Forma.Studio_2.0.3_x64-setup.exe)

---

## Forma Studio 2.0.2 — 12 décembre 2026

#### Corrections

- Contour d'une face : les formes 2D reprises d'une face lors d'une demande d'esquisse ne sont plus des lignes de construction ; elles comptent comme profil à extruder, comme toute forme tracée.

#### Évolutions

- Décalage d'un contour de face : quand tous les segments d'un contour repris d'une face sont sélectionnés, le Décalage le traite d'un seul tenant, angles raccordés (un segment seul reste décalé seul).

**Téléchargements :** [Forma.Studio_2.0.2_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.2/Forma.Studio_2.0.2_x64-setup.exe)

---

## Forma Studio 2.0.1 — 10 décembre 2026

#### Corrections

- Esquisse ouverte du côté où vous regardez : un plan ou une face vu de dessous (ou par l’arrière) s’ouvre en esquisse sans basculer la caméra en vue de dessus ; le sens de l’esquisse suit votre point de vue, sans miroir.
- Rotation d’une pièce éloignée de l’origine : l’aperçu pendant la saisie tourne la pièce autour de son centre, comme le résultat validé (il la faisait tourner autour de l’origine) ; la pièce ne saute plus.

**Téléchargements :** [Forma.Studio_2.0.1_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.1/Forma.Studio_2.0.1_x64-setup.exe)

---

## Forma Studio 2.0.0 — 10 décembre 2026

#### Corrections

- Nouvelle esquisse sur une face déjà extrudée : l’esquisse démarre vide ; les contours de la face sont repris en lignes de construction (accrochables, jamais un profil) au lieu d’être mélangés à l’esquisse précédente.
- Perçage sur un point de construction : un point de référence, par exemple au bout d’une ligne de construction, peut ancrer un perçage une fois l’esquisse validée.
- Cube de navigation toujours accessible : le panneau d’options (perçage, taraudage…) s’arrête sous le cube au lieu de le recouvrir, et se place à sa gauche dans une fenêtre peu haute.
- Faces inclinées d’un seul tenant : après un perçage sur une face inclinée, la face et le fond du trou ne sont plus découpés en éclats (numérotation des faces, sélection au clic et retouches de face).

#### Évolutions

- Nouveau noyau de modélisation B-rep (OpenCascade) : les pièces sont calculées avec des surfaces exactes (plans, cylindres, cônes, tores) et non plus comme des maillages de triangles. Les congés, chanfreins, évidages, perçages (taraudages compris), répétitions et miroirs sont plus robustes, et les cercles et arcs de vos esquisses donnent de vraies faces cylindriques.
- Faces et arêtes exactes : une face plane est une seule face même si elle est découpée, un cercle est une seule arête, et la sélection suit la pièce réelle.
- Congés et évidages qui suivent vos modifications : après avoir changé une dimension en amont dans l’historique, les arêtes arrondies et les faces ouvertes sont retrouvées par leur origine au lieu de leurs coordonnées.
- Export STEP en surfaces exactes, avec le nom des corps : le fichier STEP contient de vrais cylindres, cônes et plans (et non des facettes) et chaque corps y porte son nom (pièce nommée, ou assemblage de pièces nommées s’il y en a plusieurs) ; les exports STL et OBJ suivent la précision choisie.
- Reprise automatique : les fonctions que le nouveau noyau ne calcule pas encore (épaississement d’une surface courbe, déplacer, bomber ou aligner obliquement une face, division de faces, et quelques cas particuliers comme la dépouille d’une face voisine non perpendiculaire) restent calculées par l’ancien moteur, sans rien changer à votre façon de travailler.
- Centre des polygones accrochable : le centre d’un polygone dessiné avec la commande Polygone est un point d’accrochage (déplacé, tourné ou mis à l’échelle, il suit le polygone) ; il disparaît si vous déformez le contour.
- Ligne de construction plus facile à trouver : l’outil est directement sous « Ligne » dans le menu Tracés, avec une icône vraiment pointillée et une infobulle explicative.
- Désinstallation plus propre : le désinstalleur retire la clé de registre du programme mais garde le profil des réglages (sauf case « Supprimer les données de l’application » cochée) ; une mise à jour conserve tout.

**Téléchargements :** [Forma.Studio_2.0.0_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v2.0.0/Forma.Studio_2.0.0_x64-setup.exe)

---

## Forma Studio 1.4.5 — 9 décembre 2026

#### Évolutions

- Rotation de la vue sans butée : la rotation autour de la pièce (Maj + clic molette) n’est plus arrêtée à 180° sous la pièce ; vous pouvez continuer à tourner dans tous les sens, la scène se retourne simplement.
- Captures de l’agent IA en « ombré avec arêtes » : l’agent contrôle son travail dans ce mode d’affichage, plus lisible, et termine son rapport par une section « Problèmes rencontrés » qui décrit les anomalies observées (gravité, étapes, attendu, obtenu).

**Téléchargements :** [Forma.Studio_1.4.5_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.5/Forma.Studio_1.4.5_x64-setup.exe)

---

## Forma Studio 1.4.4 — 9 décembre 2026

#### Évolutions

- L’agent IA se documente sur internet : avant de modéliser un objet réel ou normalisé, l’agent recherche ses dimensions et ses caractéristiques en ligne, vous indique les valeurs retenues et leurs sources, et cite les sources consultées dans son rapport. Vos propres dimensions restent prioritaires.

**Téléchargements :** [Forma.Studio_1.4.4_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.4/Forma.Studio_1.4.4_x64-setup.exe)

---

## Forma Studio 1.4.3 — 9 décembre 2026

#### Évolutions

- Arêtes plus fines en mode ombré avec arêtes : les traits des arêtes sont moins épais (environ 0,8 pixel au lieu de 1,25), pour un rendu plus léger des faces. Le mode filaire garde son épaisseur.

**Téléchargements :** [Forma.Studio_1.4.3_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.3/Forma.Studio_1.4.3_x64-setup.exe)

---

## Forma Studio 1.4.2 — 9 décembre 2026

#### Évolutions

- Agent IA proposé à l’installation : l’installateur propose d’installer le serveur MCP et un répertoire de travail contenant l’agent, ses compétences et un Node.js portable. Si vous l’acceptez, Forma Studio démarre avec le serveur disponible et Claude (ou une autre IA) peut le piloter sans rien configurer ni installer d’autre.

**Téléchargements :** [Forma.Studio_1.4.2_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.2/Forma.Studio_1.4.2_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.2/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.4.1 — 8 décembre 2026

#### Évolutions

- Pilotage par une IA étendu : un assistant compatible MCP accède désormais aux volumes, aux retouches, au mode Maillage, aux esquisses contraintes, à l’historique et aux fichiers (ouvrir, enregistrer, importer, exporter). Il fonctionne toujours depuis le dossier des sources du projet, pas avec le seul installateur.

**Téléchargements :** [Forma.Studio_1.4.1_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.1/Forma.Studio_1.4.1_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.1/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.4.0 — 8 décembre 2026

#### Évolutions

- Pilotage par une IA (prototype) : un assistant compatible MCP peut créer des paramètres, des boîtes, des esquisses et des extrusions dans Forma.3D, annuler et regarder la vue 3D pour vérifier son travail. Le programme ne fait lui-même aucun appel à une IA. Cette première version demande les outils de développement du projet : l’installateur seul ne suffit pas.

**Téléchargements :** [Forma.Studio_1.4.0_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.0/Forma.Studio_1.4.0_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.4.0/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.3.1 — 8 décembre 2026

#### Corrections

- Lettre E dans un paramètre : dans le champ de distance du panneau Extrusion, taper un nom de paramètre contenant un « e » (=Hauteur) cochait ou décochait « Pousser / tirer » et la lettre disparaissait du nom. Pendant la saisie d’une expression « = », la touche E écrit désormais la lettre ; hors expression, elle bascule toujours « Pousser / tirer ».
- Entrée dans le panneau Extrusion : dans les champs du panneau (distance, seconde distance, épaisseur de paroi), la touche Entrée ne faisait rien. Elle valide désormais la commande, comme le ✓ de la saisie flottante ; une valeur impossible reste bloquée.

**Téléchargements :** [Forma.Studio_1.3.1_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.3.1/Forma.Studio_1.3.1_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.3.1/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.3.0 — 28 novembre 2026

#### Corrections

- Scène 3D visible pendant l'esquisse : sur un plan central ou un plan de construction, un fond plein cachait toute la scène ; sur une face, les objets situés devant le plan disparaissaient, et le thème sombre cachait tout. Les objets affichés restent désormais visibles derrière le dessin, calés sur le plan d'esquisse.

**Téléchargements :** [Forma.Studio_1.3.0_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.3.0/Forma.Studio_1.3.0_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.3.0/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.2.8 — 28 novembre 2026

#### Corrections

- Milieu d'un arc : le curseur s'accrochait au milieu de petites facettes d'affichage, à côté du vrai milieu, et ne glissait pas le long de l'arc. Il vise désormais le milieu exact de l'arc ; les courbes lisses n'ont plus de faux milieux.
- Ellipses inclinées : « Sur la forme » donne de nouveau un point situé sur l'ellipse.
- Intersections exactes : aux croisements avec un arc, un cercle ou une ellipse, le point accroché est calculé sur la courbe réelle, contacts tangents compris, et l'accrochage reste fluide sur une esquisse très chargée.

#### Évolutions

- Aimant d'esquisse complété : le curseur s'accroche maintenant aux angles des rectangles, des polylignes et des polygones, et aux centres des ellipses et des arcs d'ellipse. Pour une intersection ou un centre, les formes concernées sont entourées d'un halo.
- Étirer et centre de répétition aimantés : un sommet tiré avec Étirer s'accroche aux formes qui ne bougent pas ; le choix du centre de Répéter en cercle montre le repère du point qui sera retenu.

**Téléchargements :** [Forma.Studio_1.2.8_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.8/Forma.Studio_1.2.8_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.8/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.2.7 — 27 novembre 2026

#### Corrections

- Congé sans fausses arêtes : arrondir ou chanfreiner une arête ne découpe plus les faces voisines. Les arêtes longitudinales qui pouvaient apparaître sur la paroi d'un cylindre, surtout irrégulier ou creusé d'une gorge, sont supprimées à leur origine (triangles en aiguille à la jonction du congé), et les facettes d'une surface courbe ne sont plus prises pour des limites de raccord.
- Décalage d'esquisse, distance au clavier : la saisie de la distance, placée hors de l'écran, apparaît désormais dans le dessin. Sa valeur suit la souris, accepte les décimales et les valeurs négatives, et se valide par Entrée ou par un clic. Décalage peut aussi être lancé avant de choisir la forme.
- Sélection après un décalage : le contour d'origine (chaque côté et la forme entière) reste sélectionnable quand un contour plus grand l'entoure ; entre deux traits très proches, le clic choisit le plus proche et non le dernier créé.
- Extrusion de plusieurs régions : une région et le contour qui l'entoure (un rectangle et son décalage, par exemple) sont désormais extrudés ensemble. Auparavant, une seule des deux était prise en compte. Ctrl + clic dans l'esquisse retire aussi une région de la sélection, et Valider conserve toutes les régions choisies.
- Ligne de construction : l'outil crée de nouveau une ligne.
- Nombre de côtés d'un polygone : taper 12 donnait 32.
- Entrée et unités : Entrée valide les tracés, les formulaires et les panneaux de répétition ; la saisie d'une cote affiche in en mode pouces ; l'aperçu des arcs ne disparaît plus quand on va saisir une valeur.

#### Évolutions

- Les extrusions suivent leur esquisse : quand vous modifiez une esquisse, les extrusions issues de ses régions sont recalculées. Une région supprimée est signalée et son extrusion garde sa forme.
- Saisie des dimensions dans le dessin : tous les tracés d'esquisse proposent une saisie flottante (X et Y pour le premier point, puis longueur, angle ou cotes de la forme). On tape directement depuis le dessin ; Tab, Entrée et Échap fonctionnent partout. Les cotes ont quitté le bandeau du haut.
- Saisies qui ne masquent plus le dessin : tracés, décalage, déplacement, cote imposée, arrondi, chanfrein et répétitions placent leur saisie à l'écart des formes, des cotes et des poignées.
- Déplacer, Pivoter et Étirer : ΔX, ΔY et angle dès le lancement de Déplacer / Pivoter, avec aperçu ; un clic sur un sommet ou un côté dans Étirer permet de saisir son déplacement.

**Téléchargements :** [Forma.Studio_1.2.7_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.7/Forma.Studio_1.2.7_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.7/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.2.6 — 26 novembre 2026

#### Évolutions

- Quatre modes d'affichage : Ombré, Ombré, arêtes visibles, Filaire, arêtes visibles et Filaire remplacent les anciens modes et leurs cases à cocher ; les contours des surfaces courbes et les limites des congés sont tracés, l'éclairage distingue mieux les faces et la touche W fait défiler les modes. Un ancien projet s'ouvre dans le mode le plus proche.

**Téléchargements :** [Forma.Studio_1.2.6_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.6/Forma.Studio_1.2.6_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.6/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.2.5 — 25 novembre 2026

#### Évolutions

- Quatre modes d'affichage : Ombré, Ombré, arêtes visibles, Filaire, arêtes visibles et Filaire remplacent les anciens modes et leurs cases à cocher ; les contours des surfaces courbes et les limites des congés sont tracés, l'éclairage distingue mieux les faces et la touche W fait défiler les modes. Un ancien projet s'ouvre dans le mode le plus proche.

**Téléchargements :** [Forma.Studio_1.2.5_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.5/Forma.Studio_1.2.5_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.5/Forma.Studio_x64_fr-FR.msi)

---

## Forma Studio 1.2.4 — 25 novembre 2026

#### Corrections

- Sélection des arcs : un arc se sélectionne désormais en entier, y compris avec Maj + clic pour en ajouter plusieurs ; auparavant, seule la petite portion cliquée de chaque arc apparaissait en bleu.
- Décaler la face sur une surface courbe : le décalage s'applique à toute la surface sélectionnée (toutes ses facettes), et non à la seule facette cliquée.

#### Évolutions

- Export STEP : le menu Fichier exporte aussi le projet (ou la sélection) en STEP, et le clic droit sur un volume propose Export STL, OBJ et STEP ; les maillages et les esquisses n'ont plus ces entrées.
- Barres personnalisables partout : dans les modes Maillage et Esquisse, on peut ajouter une commande depuis son menu, déplacer une icône dans sa barre ou la retirer en la glissant hors de la barre.
- Clic droit sur un maillage : nouvelle entrée Convertir en volume (maillage fermé).
- Sélection de maillages mise en évidence : quand un ou plusieurs maillages sont sélectionnés (arbre ou scène, Ctrl/Maj+clic pour plusieurs), ils restent opaques et bleus tandis que les autres maillages deviennent translucides.
- Import 3D unifié : une seule commande Importer un objet 3D dans le mode Maillage lit STEP, STL, OBJ et 3MF, et la détection des objets du fichier (pièces reliées entre elles) a été corrigée ; le bouton Objet 3D de l'onglet Modèle est retiré.
- Mode Maillage : Déplacer utilise directement le manipulateur des volumes (translation et rotation), et Convertir en volume a son icône dans la barre.
- Import 3D analysé : STEP, OBJ et STL sont importés comme maillages ; un fichier à plusieurs objets donne autant de maillages séparés, nommés « Maillage 1 », « Maillage 2 »…
- Plans de construction déplacés comme les volumes : un plan utilise le même manipulateur que les corps (flèches, carrés et anneaux dans la vue, saisie de la distance selon X, Y ou Z) à la place de l'ancien panneau de translation et de rotation et de sa flèche le long de la normale.
- Texte vectoriel et Marquer sur une face : à la validation, un texte d'esquisse devient des surfaces 2D fermées (chaque lettre, trous compris), sélectionnables comme n'importe quel dessin et modifiables par double-clic. Marquer projette ces lettres (ou tout profil fermé d'une esquisse visible) sur la face plane choisie d'un corps, en relief ou en creux, avec un panneau en périphérie de la vue 3D et un aperçu en direct.
- Esquisse : texte en direct et réglages réorganisés : la commande Texte affiche son panneau (police du système écrite dans sa propre police, hauteur en points, gras, italique, souligné, barré) à droite de la zone de dessin, avec le texte et un curseur clignotant dans le dessin (défaut Arial 12 pt Normal). L'arbre du projet s'ouvre en haut à gauche de la zone de dessin, sous les barres d'outils ; les menus Tracés, Retouches et Contraintes s'affichent en entier ; « Autres paramètres » est remplacé par les Préférences (pas de grille) et les Paramètres du projet (paramètres de l'esquisse).

**Téléchargements :** [Forma.Studio_1.2.4_x64-setup.exe](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.4/Forma.Studio_1.2.4_x64-setup.exe) · [Forma.Studio_x64_fr-FR.msi](https://github.com/Postman78000/Forma.3D-Release/releases/download/v1.2.4/Forma.Studio_x64_fr-FR.msi)

---
