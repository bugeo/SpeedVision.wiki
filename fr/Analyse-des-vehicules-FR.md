🌐 [Italiano](Analisi-veicoli) · [English](Vehicle-analysis-EN) · [Deutsch](Fahrzeuganalyse-DE) · [Español](Analisis-de-vehiculos-ES) · **Français**

# Analyse des véhicules

Cliquez sur « Tout analyser » : le programme trouve les véhicules dans chaque image et les suit tout au long de la vidéo. Les vitesses ne sont pas encore calculées : il faut pour cela les lignes A et B, que vous placerez dans l'[Étalonnage](Etalonnage-FR).

## Fonctionnement

- La reconnaissance utilise les modèles **YOLOX** (Megvii) avec ONNX Runtime, sur votre PC.
- Un algorithme de suivi (ByteTrack) relie les cadres d'un même véhicule d'une image à l'autre.
- Dans chaque cadre, le programme cherche les roues : le point où la roue avant touche l'asphalte est la référence la plus précise pour la mesure (voir [Calcul de la vitesse](Calcul-de-la-vitesse-FR#le-point-de-référence-du-véhicule)).
- Les trajectoires trop courtes, celles hors de la route et les cadres coupés par le bord de l'image sont écartés.

## Modèle

Le modèle, l'accélération et les options se choisissent dans la fenêtre « Paramètres », en haut à droite ; ils ne peuvent pas être modifiés pendant l'analyse. Le modèle par défaut est YOLOX-S.

| Modèle | Quand l'utiliser |
|---|---|
| Précis (YOLOX-S) | recommandé |
| Équilibré (YOLOX-Tiny) | PC lents |
| Rapide (YOLOX-Nano) | PC très lents ; davantage de véhicules manqués |

La première fois, cliquez sur « Télécharger le modèle » : il est téléchargé une seule fois depuis GitHub. Les vidéos ne sont pas envoyées.

## Accélération

Si le PC dispose d'une carte graphique compatible, SpeedVision essaie de l'utiliser (DirectML). Il vérifie d'abord qu'elle donne les mêmes résultats que le processeur sur une image de test : sur certains PC, la carte graphique renvoie des résultats faux sans signaler d'erreur. Dans ce cas, il utilise le processeur et l'indique dans le message final.

« Test de vitesse » mesure combien de millisecondes il faut par image sur ce PC et estime la durée de l'analyse complète.

## Options

- **Sauter les portions sans mouvement** : le modèle n'est pas exécuté tant que la route est vide. L'analyse est beaucoup plus rapide sur les longues vidéos.
- **Confiance minimale pour suivre un véhicule** : plus elle est élevée, moins il y a de faux véhicules, mais quelques véhicules sont manqués. La valeur conseillée est 0,50.

## Lancer et interrompre

- « Tout analyser » analyse la vidéo depuis le début.
- « Depuis l'image actuelle » part de l'image affichée et va jusqu'à la fin.
- « Interrompre » arrête l'analyse ; les véhicules trouvés jusque-là sont conservés.

Si vous relancez l'analyse alors qu'il existe déjà des résultats automatiques, le programme demande quoi faire : « Oui » supprime les passages automatiques précédents, « Non » les conserve et ajoute les nouveaux.

À la fin, un message indique les véhicules suivis, le temps nécessaire, la vitesse de l'analyse en images par seconde et les trajectoires écartées.
