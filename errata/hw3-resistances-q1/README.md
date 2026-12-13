# Proposition d'errata hw3 (micro-USB) : valeurs de résistances et résistance R5

> **À lire d'abord :** ceci est une **proposition**, pas une modification validée. Aucun fichier d'origine du dépôt n'est modifié. Je n'ai **pas fait fabriquer de PCB** à partir de ces fichiers.

## Ce qui a été constaté

Partant d'une carte **v3 d'origine**, j'ai changé des valeurs de résistances et ajouté une résistance à la main sur Q1. Avec ces changements, la carte décode correctement le **mode historique et le mode standard** du compteur avec le **firmware officiel**.

| Repère | Valeur v3 d'origine | Valeur qui fonctionne |
|---|---|---|
| R1 | 4,7k | **1k** |
| R2 | 10k | **1k** |
| R3 | 1k | **10k** |
| R4 | 10k | 10k (inchangée) |
| R5 (nouvelle) | — | **1k, CMS 0805, soudée en parallèle sur les pattes B et E de Q1** (les deux pattes alignées en bas du PCB) |

R5 relie la base de Q1 (net côté R2) à la masse : c'est une résistance de rappel base-émetteur.

![Q1 avec R5 soudée](images/hw3_q1_resistance.jpg)

## Ce qu'il faudrait changer dans le projet (à faire proprement sous Eagle)

1. **Schéma** `eagle/v3/teleinfokit.sch` : R1 = 1k, R2 = 1k, R3 = 10k ; ajouter R5 (1k, 0805) entre le net de base de Q1 et GND.
2. **PCB** `eagle/v3/teleinfokit.brd` : même changement de valeurs ; placer R5 (0805) sous Q1 avec une pastille sous B et une sous E, puis relancer le remplissage du plan de masse (`ratsnest`) et les contrôles ERC/DRC.
3. **Fichiers de production** `CAMOutputs/v3` : régénérer les gerbers, le fichier de placement (PnP) et la BOM depuis Eagle (cuivre, masque, pâte et sérigraphie du dessus sont concernés).
4. **Images** `documentation/schematics.png` et `board.png` : les ré-exporter.

Références LCSC : 1k = C17513, 10k = C17414 (la 4,7k C17673 n'est plus utilisée).

## Fichiers fournis dans ce dossier, et leurs limites

Le dossier [fichiers-proposes](fichiers-proposes) montre **ce qu'il faudrait obtenir**. Ces fichiers ont été **modifiés à la main, à l'aide de Claude, avec des scripts, sans Eagle** (je n'ai que KiCad, Notepad++ et Claude). Ils sont donc à prendre comme une **aide** :

- Le schéma et le PCB `.sch`/`.brd` sont du XML valide, mais **n'ont jamais été ouverts dans Eagle** (pas de ERC/DRC).
- Les **gerbers** ont été complétés à la main (pastilles, pistes, dégagement du plan de masse, masque, pâte, sérigraphie « R5 »). **Ils n'ont pas été contrôlés dans un visualiseur de gerbers.** Ne pas les envoyer en fabrication tels quels.
- Les images dans [images](images) sont des **retouches pixel** des images d'origine, pas des exports Eagle.

Dans Eagle, la date du cartouche (`>LAST_DATE_TIME`) se met à jour automatiquement à l'enregistrement ; dans les images retouchées, elle a été mise à jour à la main (13/12/2026 13:42).

Il vaut mieux que l'auteur, qui a les outils, refasse la modification proprement dans Eagle, ou au minimum vérifie qu'elle est correcte.
