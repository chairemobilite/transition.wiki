*Dernière révision : 2026-09-30*
 
> **Note :** Cette page a été rédigée par Claude Opus 5.5 (modèle d'IA d'Anthropic) en septembre 2026, à partir d'une recherche web. Les sources sont listées au bas de la page. Le contenu a été vérifié et validé par @kaligrafy.
 
## Question
 
Un transport par câble peut-il changer de direction **en ligne** (hors station), avec le même câble, **sans débrayage ni ralentissement** des véhicules ?
 
## Réponse courte
 
**Oui, mais dans des limites étroites.** Des cas réels existent, mais ils sont rares, souvent démantelés et coûteux à entretenir. Pour les systèmes modernes à forte capacité (monocâble débrayable, 3S), le seul précédent en service trouvé est une **déviation de 6,5° sur un seul pylône** (Penkenbahn, 3S) [[1]](#ref-1)[[2]](#ref-2). Au-delà de quelques degrés, la solution standard reste la **gare d'angle**, où les véhicules débrayent et ralentissent.
 
**Note sur la vitesse :** sur un système à mouvement continu, tous les véhicules sont fixés au même câble, donc un ralentissement *local* en ligne est impossible. Toute courbe en ligne est donc franchie à la vitesse du câble. Dans certains cas, c'est toutefois *tout l'appareil* qui est conçu pour tourner plus lentement afin que la courbe reste acceptable (ex. Pontresina, 1,5 m/s) [[7]](#ref-7).
 
## Pourquoi c'est difficile
 
Un câble tendu dévié horizontalement tire vers l'intérieur de la courbe ; les poulies de déviation doivent donc être à l'intérieur. En monocâble, la pince dépasse d'un seul côté du câble. Avec deux brins parallèles (montée et descente), l'un des deux a toujours sa pince à l'intérieur de la courbe, où elle heurte les poulies [[7]](#ref-7)[[10]](#ref-10). Toutes les solutions réelles contournent ce problème.
 
## Cas réels
 
| Type de système | Cas | Déviation horizontale | Vitesse de ligne | Statut | Réf. |
|---|---|---|---|---|---|
| 3S (tricâble) | Penkenbahn, Mayrhofen (AT), Doppelmayr 2015 | 6,5° au pylône 1 (sabots ≈50 m, rayon ≈70 m) | 7,5 m/s | En service | [[1]](#ref-1)[[2]](#ref-2) |
| Bicâble (2S) | Ancienne Penkenbahn, Leitner 1995 | ≈7° au pylône 1 | n.d. | Remplacé en 2015 ; usure excessive du câble tracteur dans la courbe | [[3]](#ref-3)[[4]](#ref-4) |
| Télécabine monocâble débrayable | Rellerli, Schönried (CH), Habegger 1981 | 15,7° au pylône 11 (galets inclinés) | 4 m/s | Fermée en janvier 2019 | [[5]](#ref-5)[[6]](#ref-6) |
| Télésiège à pinces fixes, poulie BACO | Pontresina–Alp Languard (CH), BACO-Poma 1991 | 32,5° | 1,5 m/s (réduite volontairement) | Été seulement ; remplacement à l'étude | [[7]](#ref-7) |
| Télésiège minier souterrain à pinces fixes | Gamme SMT Scharf APOD I | Jusqu'à 120°, rayon min. 4 m | 1,5 m/s | Produit commercial | [[8]](#ref-8) |
| Téléskis | Nombreux (Poma, Hefti, BACO…) | Variable | Faible | Courant | [[9]](#ref-9)[[10]](#ref-10) |
 
## Techniques
 
1. **Balanciers inclinés** sur pylônes : petites déviations seulement. À titre indicatif, un code indien permet ±30 minutes d'arc par pylône avant d'exiger une gare d'angle [[12]](#ref-12). Les limites EN exactes n'ont pas été vérifiées.
2. **Sabots de câble porteur courbes et guidage spécial du câble tracteur** (3S). La Penkenbahn a nécessité une courbe d'essai, un chariot redessiné, une nouvelle poulie et une surveillance dédiée de la position du câble [[1]](#ref-1).
3. **Poulie BACO** (Max Maurer, fin des années 1960) : le câble repose sur des patins mobiles verticalement, et un « toit » sur la pince soulève quelques patins pour la laisser passer. Inconvénients : usure des patins, torsion centrifuge des sièges, vitesse réduite, et dommages répétés à l'axe à Pontresina [[7]](#ref-7).
4. **Galets de courbe à basse vitesse** (télésièges miniers) : grands angles, mais seulement à environ 1,5 m/s avec des véhicules légers [[8]](#ref-8).
## Exclus ou non confirmés
 
- Télésiège de **Ski Dubai** : le virage se fait dans une station intermédiaire ; ce n'est donc pas une courbe en ligne [[11]](#ref-11).
- **CURVO** (Inde) : concept à pince verticale annonçant des courbes à vitesse de ligne. Aucune installation en service trouvée [[13]](#ref-13).
- **Funitel** et **téléphériques va-et-vient** : aucun exemple de courbe horizontale en ligne trouvé.
## À retenir pour la planification
 
- Les courbes en ligne sont éprouvées jusqu'à environ **6,5° par pylône** pour un système moderne à forte capacité (3S), avec une ingénierie sur mesure [[1]](#ref-1).
- Les angles plus grands n'existent que sur des systèmes lents, anciens, légers ou souterrains, avec des coûts d'entretien élevés [[5]](#ref-5)[[7]](#ref-7)[[8]](#ref-8).
- Pour un changement de direction plus important, prévoir une **gare d'angle** (éventuellement sans échange de passagers).
## Notes d'incertitude
 
- L'inventaire suisse des remontées mécaniques décrit le pylône 11 de Rellerli comme conçu aussi en station intermédiaire [[6]](#ref-6). D'autres sources décrivent un passage des cabines à vitesse de ligne sur galets inclinés [[5]](#ref-5). Non confirmé dans une source primaire.
- La référence [[12]](#ref-12) est une copie non officielle d'un code non européen. Idéalement, elle devrait être remplacée par une limite normative vérifiée (EN 12929/12930 ou CSA Z98).

## Dans Transition
 
Dans Transition, le mode transport par câble (télécabine/téléphérique) ne peut pas tourner: il ne permet pas de points de passage hors des stations, ni de lissage horizontal de la courbe du câble. N'hésitez pas à demander du soutien dans une *issue* si cela pouvait être utile dans un cas précis.
 
## Références
 
1. <a name="ref-1"></a>ISR Internationale Seilbahn Rundschau (2016). [*Weltneuheit in Mayrhofen*](https://isr.at/weltneuheit-in-mayrhofen/) (3S Penkenbahn, données techniques).
2. <a name="ref-2"></a>Doppelmayr. [*Penkenbahn*](https://www.doppelmayr.com/de/systeme/referenzen/30-tgd-penkenbahn/) (page de référence).
3. <a name="ref-3"></a>Alpintreff. [*2S Penkenbahn 1995–2015*](https://www.alpintreff.de/regionen/201469-Alte-Penkenbahn/).
4. <a name="ref-4"></a>Skiwelt.de. [*3S Penkenbahn in Mayrhofen*](https://www.skiwelt.de/regionen/201697-3S-Penkenbahn/).
5. <a name="ref-5"></a>Wikipédia (de). [*Gondelbahn Rellerli*](https://de.wikipedia.org/wiki/Gondelbahn_Rellerli).
6. <a name="ref-6"></a>Schweizer Seilbahninventar, Office fédéral de la culture (Suisse). [*72.073 Schönried – Rellerligrat*](https://www.seilbahninventar.ch/objekt.php?objid=40515&lang=de).
7. <a name="ref-7"></a>ISR Internationale Seilbahn Rundschau (2022). [*Sesselbahn mit BACO-Kurve in Pontresina*](https://isr.at/sesselbahn-mit-baco-kurve-in-pontresina/).
8. <a name="ref-8"></a>SMT Scharf. [*Chairlifts – The Economic Personnel Mover*](https://www.smtscharf.com/wp-content/uploads/2021/03/Sessellift_GB-1.pdf) (brochure, PDF).
9. <a name="ref-9"></a>POMA. [*Detachable surface lift*](https://www.poma.net/en/product-range/detachable-surface-lift/).
10. <a name="ref-10"></a>Wikipédia (de). [*Kurvenschlepplift*](https://de.wikipedia.org/wiki/Kurvenschlepplift).
11. <a name="ref-11"></a>POMA. [*Dubai Indoor Skiing – fixed chairlift*](https://www.poma.net/en/work/dubai-indoor-skiing-chailift/).
12. <a name="ref-12"></a>[*Aerial Ropeways – Design Code of Practice*](https://www.scribd.com/doc/170421847/Aerial-Ropeways-Design-Practice) (code indien, via Scribd).
13. <a name="ref-13"></a>The Gondola Project (2013). [*Curvo Ropeway: Non-Linear Aerial Urban Cable Cars by CSR*](https://www.gondolaproject.com/2013/06/19/curvo-ropeway-non-linear-aerial-urban-cable-cars-by-csr/).