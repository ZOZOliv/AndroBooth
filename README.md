# pibooth pour Android (Java)

Portage Android du photomaton [pibooth](https://github.com/pibooth/pibooth)
(Python / pygame / gPhoto2, Linux), pour tablette, **avec pilotage d'un
reflex ou d'un hybride en USB**. Écrit en **Java** (pas de Kotlin dans le
code de l'application) avec le build Gradle en Groovy.

## Ce qui est porté

| pibooth (Linux)                         | pibooth Android                                              |
|-----------------------------------------|--------------------------------------------------------------|
| `booth.py` + `states.py` (machine à états) | `MainActivity` : wait → choose → chosen → preview → capture → processing → print → finish, + failsafe |
| `camera/gphoto.py` (libgphoto2)         | `camera/DslrCamera` + `ptp/*` : pilote PTP/USB écrit en Java (API USB Host d'Android) |
| `camera/opencv.py` / `rpi.py`           | `camera/TabletCamera` (CameraX, caméra avant ou arrière)      |
| `camera/hybrid.py`                      | `camera/HybridCamera` : aperçu tablette + prise reflex        |
| `pictures/factory.py` (PIL / OpenCV)    | `picture/PictureFactory` (Canvas) : mêmes mises en page 1 à 4 photos, marges, textes, fond, calque PNG, recadrage, orientation auto |
| `printer.py` (CUPS)                     | `printer/BoothPrinter` : IPP direct (sans dialogue) ou service d'impression Android |
| `counters.py`                           | `Counters` (taken / printed / forgotten / remaining_duplicates) |
| `config/parser.py` + menu               | `BoothConfig` + écran `SettingsActivity` (mêmes options, mêmes noms) |
| `language.py`                           | `res/values` (anglais) et `res/values-fr` (français)          |
| Boutons GPIO                            | écran tactile, clavier / télécommande USB ou Bluetooth (Espace/Entrée/Vol+ = photo, P/Vol− = impression) |
| Polices et pictos                       | repris tels quels (`assets/fonts`, `assets/images`)           |

Les photos sont enregistrées comme dans pibooth, dans la galerie :
`Images/pibooth/AAAA-MM-JJ-hh-mm-ss_pibooth.jpg`, les prises brutes dans
`Images/pibooth/raw/<date>/` et les photos « oubliées » dans `Images/pibooth/forget/`.

## Reflex / hybride en USB

Pas de libgphoto2 : l'application parle directement le protocole **PTP**
(ISO 15740) sur USB, via l'API USB Host d'Android.

| Marque              | Visée en direct | Déclenchement                          | État |
|---------------------|-----------------|----------------------------------------|------|
| Canon EOS (reflex, R) | oui (`GetViewFinderData`) | `RemoteReleaseOn/Off` avec AF (repli sans AF), `RemoteRelease` sur les EOS d'avant 2010 (1000D, 450D, 40D…) | testé sur simulateur (dont profil 1000D) |
| Nikon D / Z         | oui (`StartLiveView` / `GetLiveViewImg`) | `InitiateCaptureRecInMedia` ou `Capture` | testé sur simulateur |
| Autres PTP (Fuji, Olympus, Panasonic, Pentax, Sony en mode PC distant…) | non → aperçu par la tablette (mode hybride automatique) | `InitiateCapture` standard | dépend du boîtier |

- Si l'appareil enregistre en RAW+JPEG, seul le JPEG est téléchargé.
- Option Canon « prise de vue en RAM » : pas besoin de carte SD.
- Option « effacer les photos de l'appareil après transfert » (`delete_internal_memory`).
- L'orientation EXIF est respectée ; rotation et miroir réglables.
- Au branchement d'un appareil photo, Android propose d'ouvrir pibooth (et
  accorde l'accès USB). Débranché en cours de séquence → écran « Oups », puis
  retour à la caméra de la tablette en mode automatique.

### Matériel

- Une tablette Android 7.0+ avec **USB OTG** (mode hôte).
- Un câble ou adaptateur OTG vers le câble USB du boîtier.
- Pour une soirée entière : un **hub USB-C alimenté / adaptateur OTG avec charge**,
  sinon la tablette se décharge (et certains boîtiers tirent du courant).
- Régler l'appareil en mode **PTP** (et non MTP / stockage de masse) s'il le
  propose ; Sony : « PC distant ». Désactiver la mise en veille automatique du boîtier.
- Mettre l'objectif en AF (ou désactiver l'option autofocus si la mise au point échoue en faible lumière).

## Galaxy Tab A 10.1 (SM-T580)

Tablette de référence du projet : Exynos 7870, 2 Go de RAM, écran 1920×1200,
micro-USB 2.0 OTG, livrée sous Android 7.0 (mise à jour officielle jusqu'à 8.1).

- **Android 7.0 supporté** (`minSdk 24`), avec une icône de lanceur dédiée
  (les icônes adaptatives n'existent qu'à partir d'Android 8).
- **Mémoire** : réglage *Photo → Résolution du montage* sur « Automatique »
  par défaut, qui choisit **300 dpi** (1200×1800, largement suffisant pour un
  tirage 10×15) sur cette tablette au lieu des 600 dpi de pibooth ; les prises
  sont décodées en conséquence et la largeur des bordures est mise à l'échelle.
  Avant Android 8, les images sont comptées dans la mémoire Java de l'appli :
  un montage 600 dpi avec 4 prises risquerait le manque de mémoire.
- **Visée du reflex** allégée (≈15 images/s, décodage RGB 565 sous-échantillonné)
  pour ménager l'Exynos 7870.
- **Appli Samsung « MTP Host »** : au branchement d'un appareil photo, Android
  peut ouvrir cette appli système, qui s'empare du boîtier. pibooth réessaie
  plusieurs fois de prendre la main ; si l'erreur « Interface USB déjà utilisée »
  persiste : *Paramètres → Applications → ⋮ → Afficher les applis système →
  MTP Host → Désactiver*, puis rebrancher le boîtier. Cocher « Utiliser par
  défaut pour ce périphérique USB » quand Android propose pibooth.
- **Alimentation** : le port micro-USB ne charge pas pendant l'OTG. Prévoir un
  câble OTG en Y avec alimentation (le support dépend de la tablette : à tester)
  ou une batterie pleine (compter quelques heures de borne). Utiliser un câble
  OTG micro-USB (mâle) → USB-A (femelle), puis le câble d'origine du boîtier.
- **Caméras intégrées** : avant 2 Mpx, arrière 8 Mpx. En mode « tablette » ou
  « hybride », l'aperçu frontal est de qualité modeste ; pour de belles photos,
  utiliser le reflex.
- **Écran** : 16:10, orientation paysage forcée, barre de navigation masquée
  (balayer depuis le bord pour la faire réapparaître).
- **Mode borne** : *Paramètres → Écran de verrouillage et sécurité → Autres
  paramètres de sécurité → Épingler les fenêtres*.

## Canon EOS 1000D

Boîtier de référence du projet (DIGIC III, 2008, USB mini-B). Il passe par le
pilote Canon EOS, avec ce qui est propre à cette génération :

- **Déclenchement** par l'ancienne commande `RemoteRelease` (le 1000D n'a pas
  `RemoteReleaseOn/Off` des EOS récents), avec un nouvel essai si le boîtier
  répond « occupé ».
- **Visée en direct** relancée automatiquement si le boîtier la coupe après une prise.
- **Maintien en éveil** toutes les 20 s entre deux invités (`KeepDeviceOn`).

### Réglages à faire sur l'appareil

1. **Molette sur P, Av, Tv ou M** : la visée en direct (et donc l'aperçu dans
   pibooth) n'est pas disponible dans les modes automatiques (carré vert, portrait…).
2. **Activer la visée en direct** : *Menu → onglet outils jaune n° 2 →
   Fonctions Live View → Prise de vue avec Live View : Activée*. Sans ce
   réglage, pas d'aperçu : pibooth affiche le compte à rebours sans image
   (ou passez en mode caméra « Hybride » pour utiliser la caméra de la tablette en aperçu).
3. **Arrêt auto : Désactivé** (*Menu → outils jaune n° 1*).
4. **Qualité JPEG** (L fine ou M) : le RAW seul est refusé ; le RAW+JPEG
   fonctionne mais ralentit le transfert (seul le JPEG est téléchargé).
5. **Mise au point** : en intérieur sombre, l'AF peut ne pas accrocher et le
   boîtier ne déclenche alors pas (« Aucune photo reçue »). Faire la mise au
   point une fois sur l'emplacement des invités puis passer l'objectif en **MF**.
6. **Carte SD présente** (l'option « Canon : prise de vue en RAM » n'est pas
   garantie sur ce modèle ancien : la laisser désactivée).
7. Flash intégré possible en mode P ; pour un éclairage régulier, préférer
   une lumière continue.

### Branchement et alimentation

- Câble : **OTG micro-USB (mâle) → USB-A (femelle)** côté tablette, puis le
  câble **USB-A → mini-USB** fourni avec le 1000D (ou un câble direct micro-USB
  OTG → mini-USB).
- La batterie LP-E5 tient peu en visée continue : pour une soirée, utiliser
  l'**adaptateur secteur ACK-E5** (ou un coupleur DR-E5).

## Impression

- **Réseau (IPP, recommandé)** : impression sans boîte de dialogue, comme CUPS
  sur pibooth. Adresse du type `ipp://192.168.1.20:631/ipp/print`
  (imprimante AirPrint / IPP Everywhere / Mopria) ou
  `ipp://serveur:631/printers/MonImprimante` (imprimante partagée par un CUPS,
  par exemple une Canon Selphy branchée sur un Raspberry Pi).
  Support optionnel : `na_index-4x6_4x6in` pour du 10×15.
- **Service d'impression Android** : passe par la boîte de dialogue système
  (pas adapté à une borne en libre-service, mais fonctionne avec n'importe quelle imprimante installée).
- Options reprises : `printer_delay`, `auto_print`, `max_pages`, `max_duplicates`, `pictures_per_page`.

## Construire l'APK

Prérequis : Android Studio (Koala ou plus récent) ou le SDK Android + JDK 17.

```bash
cd pibooth-android
./gradlew assembleDebug          # APK : app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Ou ouvrir le dossier `pibooth-android` dans Android Studio et lancer ▶.

## Utilisation en borne

- Écran plein écran, toujours allumé, orientation paysage.
- **Réglages** : appui long sur l'engrenage (coin haut droit) ou touche Échap.
  Un code peut être exigé (Réglages → Général → Code des réglages).
- Le bouton Retour ne quitte pas l'application (Réglages → Quitter pibooth).
- Pour verrouiller la tablette sur l'application : Paramètres Android →
  Sécurité → **Épinglage d'écran**, puis épingler pibooth.

## Différences avec pibooth

- Pas de système de plugins (pluggy) : les fonctions « core » sont intégrées.
- Effets : `none`, `grayscale`, `sepia`, `vintage`, `invert` (les filtres PIL
  `blur`, `contour`, … n'existent pas tels quels sous Android).
- Pas d'animation de la photo précédente (`animate`).
- Langue : celle de la tablette (français ou anglais).
- Les couleurs acceptent `#RRGGBB` ou le format pibooth `(r, g, b)`.

## Licence

pibooth est sous licence MIT (© Vincent Verdeil et Antoine Rousseaux) ; le
texte est repris dans `app/src/main/assets/PIBOOTH_LICENSE.txt`. Polices :
Amatic, Dancing Script et Monoid sous OFL (textes joints dans `app/src/main/assets/fonts`), Roboto sous Apache 2.0.
