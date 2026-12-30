# Généalogie Le Goff

L'arbre des ancêtres de Sébastien Le Goff, remonté aux archives départementales du Morbihan en décembre 2026.

- `index.html` : la page, en ligne sur https://goffle.github.io/genealogie-le-goff/. Le récit, qui s'ouvre en premier, l'arbre, la liste des personnes, la carte des communes, les soldats, les faits, les actes, les journaux et ce qui reste à trouver.
- `arbre.json` : toutes les personnes. Chacune porte son numéro Sosa (1 pour Sébastien, le père d'une personne n est 2n, sa mère 2n+1), ses dates, les lieux, ses sources et la façon dont le lien a été établi.
- `recit.json` : une seule histoire suivie, en chapitres, chacun avec une photo libre. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait de `arbre.json` a une `confiance`, un pourcentage entier jugé fait par fait, et un `pourquoi` en une ou deux phrases. De 95 à 99 : écrit en clair dans un acte lu. De 80 à 94 : lu, mais un mot est difficile ou un détail vient d'un second document. De 60 à 79 : déduit de plusieurs documents. De 30 à 59 : relevé ou arbre d'amateur, acte non lu. Moins de 30 : simple hypothèse. Jamais 100. Le pourcentage est celui de la partie la plus faible du fait.
- Ses `sources` listent chaque document : `document`, `date` (AAAA-MM-JJ, ou seulement l'année et le mois), `archives`, `lien` et `passage`, les mots du document qui prouvent le fait, recopiés tels que lus. Un mot suivi de (?) est incertain. Pour une page web, `passage` dit seulement où regarder. Un champ absent n'est pas connu ou n'a pas été relu.
- Chaque fait de `arbre.json` a une `cle`, une `image`, une `legende` et, quand il y en a, un `credit` et un `credit_url`. L'image est d'abord celle de l'acte, dans `actes/`. Sinon, c'est une photo ou un dessin de `recit/`. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la légende le dit.
- `actes/` : les images des actes lus, coupées autour de l'acte. La liste est dans `arbre.json`.
- `journaux/` : les articles de presse cités.

`preuve` dit d’où vient le lien d’une personne avec son enfant dans l’arbre, et rien d’autre : elle ne dit pas que toute la branche est sûre jusqu’à Sébastien. Quand une branche passe par un lien probable ou relevé, la note de son premier ancêtre le dit. Un nom difficile à lire est signalé dans la note.

Les liens marqués « acte » sont lus dans un acte. Ceux marqués « releve » viennent de Généarmor, le relevé des actes des Côtes-d’Armor : l’acte n’a pas encore été lu. Ceux marqués « recoupe » sont déduits de plusieurs documents : probables, pas encore prouvés.
