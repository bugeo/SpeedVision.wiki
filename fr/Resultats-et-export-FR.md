🌐 [Italiano](Risultati-ed-esportazione) · [English](Results-and-export-EN) · [Deutsch](Ergebnisse-und-Export-DE) · [Español](Resultados-y-exportacion-ES) · **Français**

# Résultats et export

## La page des résultats

En bas du panneau, il y a quatre boutons sur une ligne : **Limite** (affiche la limite actuelle, par exemple « Limite : 50 km/h ») et **Statistiques** s'ouvrent dans une fenêtre ; **Exporter** et **Générer la vidéo** demandent tout de suite où enregistrer. Le bouton **Filtre** se trouve au-dessus de la liste des passages ; il s'ouvre lui aussi dans une fenêtre et est mis en évidence quand le filtre est actif.

De haut en bas, vous trouvez :

1. **Filtre**, replié au départ : il s'ouvre d'un clic. Il filtre par vitesse (« Vitesse supérieure à »), type de véhicule (voitures, motos, bus, camions, mesures manuelles), sens de circulation, voie et point de mesure (« Roue avant » ou « Coin du cadre », pour les mesures automatiques uniquement). Quand il masque quelque chose, le titre devient « Filtre (actif) ». Les statistiques, le graphique et l'export ne comprennent que les passages affichés.
2. **Limitation de vitesse**, 50 km/h si vous ne la changez pas (le programme retient la dernière valeur).
3. **Moyenne, minimale et maximale** des passages affichés, et **Amendes** : combien de véhicules ont dépassé la limite. Le nombre est rouge s'il y en a au moins un.
4. **Graphique** avec le nombre de passages par tranches de 5 km/h, de 0 à 100 km/h ; les tranches au-dessus de la limite sont **rouges**. Une colonne « 100+ » n'apparaît qu'en cas de besoin.
5. Le bouton d'**export**.
6. La **liste** de tous les passages ; ceux au-dessus de la limite ont une **bordure rouge**, ceux mesurés sur la roue avant ont une **icône de roue** à côté de leur numéro. Les flèches au-dessus de la liste la trient du premier au dernier passage (par défaut), du dernier au premier, ou par vitesse croissante ou décroissante.

« Amendes » compte les véhicules au-dessus de la limite, mais les mesures de SpeedVision ne sont pas homologuées et ne peuvent pas servir à des sanctions (voir [Confidentialité et limites](Confidentialite-et-limites-FR)).

Quand vous sélectionnez un passage, ses boutons apparaissent :

- « Entrée » et « Sortie » montrent les images où les lignes sont franchies (pour un véhicule écarté sans passage, la première et la dernière image où il est suivi) ;
- « Modifier » en corrige les points directement dans la liste, avec « Annuler la modification » et « Enregistrer la modification » : une fois enregistré, le véhicule reste dans son onglet jusqu'à ce que vous le déplaciez ;
- les autres boutons déplacent le véhicule entre les onglets (ci-dessous). Aucun véhicule n'est supprimé.

Les véhicules sont répartis en trois onglets :

- **Corrects** : les mesures fiables ; seules celles-ci entrent dans les statistiques, le graphique, l'export CSV et les PDF. « À corriger » déplace un passage vers l'onglet suivant.
- **À corriger** : les mesures automatiques où la roue avant n'a pas été bien suivie près des lignes A et B (voir [Calcul de la vitesse](Calcul-de-la-vitesse-FR#le-point-de-référence-du-véhicule)) et celles que vous avez retirées des corrects. « Déplacer vers les passages valides » les ramène parmi les corrects, « Supprimer » les déplace vers les écartés.
- **Écartés** : les véhicules suivis par l'analyse sans passage valide entre les lignes (par exemple ils ne franchissent pas les deux, ou plus après un changement d'étalonnage), et ceux supprimés de « À corriger ». À la place de la vitesse figure le motif. On les corrige avec « Modifier » et, s'ils ont un passage valide, on les ramène parmi les corrects avec « Déplacer vers les passages valides ».

Si l'étalonnage avec une voiture n'est pas encore terminé, les vitesses restent masquées : la distance entre les lignes n'est que provisoire.

## Exporter

Cliquez sur **Exporter** et choisissez un dossier. Si un filtre est actif, seuls les passages affichés sont exportés (l'info-bulle du bouton indique combien).

Un dossier `<nom de la vidéo>_misure_<date et heure>` est créé avec :

| Fichier | Contenu |
|---|---|
| `passages.csv` | un passage par ligne : Id, sens, voie (avec plusieurs voies), heure d'entrée et de sortie, temps de parcours, vitesse |
| `rapport.pdf` | récapitulatif avec statistiques et graphique, puis une page par véhicule avec les données et les images en clair |
| `rapport_anonymise.pdf` | le même rapport avec les véhicules pixellisés, à utiliser pour le partage |
| `images/` | image d'entrée et de sortie de chaque véhicule, en pleine résolution, avec les lignes et l'heure en surimpression |
| `images_anonymisees/` | les mêmes images avec les véhicules pixellisés |
| `calibrazione.tsacal.json` | l'étalonnage utilisé, réutilisable |
| `info.txt` | vidéo, étalonnage, méthode, filtre et avertissements |

Les noms des fichiers et des dossiers, les en-têtes du CSV et les textes du PDF suivent la langue de l'interface. Le CSV utilise le séparateur et les décimales de la langue : en français `;` et la virgule, pour s'ouvrir directement dans Excel.

### La vidéo des passages

**Générer la vidéo** ouvre d'abord une fenêtre où saisir l'adresse de la rue et la date (celle détectée à l'import de la vidéo est proposée) : elles apparaissent en bas de la vidéo, la rue à gauche et la date à droite ; laissez-les vides pour ne pas les afficher. Puis elle enregistre une vidéo MP4 (jusqu'à 1920×1080) avec les passages corrects l'un après l'autre, à la vitesse réelle de la vidéo. Pour chaque véhicule :

1. la vidéo commence 3 secondes avant que le véhicule touche la première ligne ;
2. quand il la touche, une clochette sonne, la vidéo s'arrête et le chronomètre apparaît à zéro ;
3. la vidéo repart et le chronomètre tourne ;
4. quand il touche la seconde ligne, la clochette sonne de nouveau et la vidéo s'arrête : le chronomètre s'arrête sur le temps mesuré ;
5. après 2 secondes, un bip retentit et la vitesse apparaît pendant 3 secondes.

Un cadre vert suit le véhicule mesuré. En haut figurent le logo SpeedVision, le numéro du véhicule et trois cadres : **Distance A–B** (toujours, en mètres avec 2 décimales), **Temps** (dès l'entrée) et **Vitesse** (2 secondes après la sortie). Si la vidéo d'origine a du son, le son d'origine (le bruit des véhicules) accompagne la vidéo pendant qu'elle défile ; les arrêts sont silencieux. La même fenêtre propose **Flouter voitures et personnes**, activé à l'ouverture : les véhicules sont pixellisés et la vidéo peut être partagée ; désactivez-le seulement pour un usage interne. Elle contient les mêmes passages que le CSV, filtre compris.

### Les rapports PDF

- **Première page** : logo, vidéo, date d'export, début de l'enregistrement, distance entre les lignes, méthode d'étalonnage, filtre, nombre de passages, moyenne, minimale, maximale et graphique.
- **Une page par véhicule** : vitesse, sens, voie, heures, temps de parcours, incertitude, type de détection et les images d'entrée et de sortie.

Il y a deux rapports, identiques sauf pour les images : `rapport.pdf` les montre en clair, `rapport_anonymise.pdf` avec les véhicules pixellisés. Pour partager, utilisez le rapport anonymisé.

« Ouvrir le dossier exporté » ouvre le dossier dans l'Explorateur de fichiers.
