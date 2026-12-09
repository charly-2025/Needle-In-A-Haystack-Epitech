# Rapport d'enquête : le véhicule d'Annabelle PICARD

Enquêteurs : Baptiste et Charly (PI_Tech). Enquête du 24/11/2026 au 06/12/2026.

> Chaque affirmation renvoie à une source numérotée (`[^n]`), listée en section 12 avec sa capture dans `Preuves/`.
> Certitude : **établi** (source directe), **probable** (plusieurs indices concordants), **hypothèse** (indices sans preuve directe).

## Sommaire

1. [Résumé exécutif](#1-résumé-exécutif)
2. [Demande de la cliente](#2-demande-de-la-cliente)
3. [Méthode](#3-méthode)
4. [Outils et commandes](#4-outils-et-commandes)
5. [Le foyer](#5-le-foyer)
6. [Qui sait quoi](#6-qui-sait-quoi)
7. [Chronologie](#7-chronologie)
8. [Analyse](#8-analyse)
9. [Pistes écartées](#9-pistes-écartées)
10. [Zones d'ombre](#10-zones-dombre)
11. [Limites des preuves](#11-limites-des-preuves)
12. [Sources](#12-sources)

## 1. Résumé exécutif

- **Qui utilise la voiture ?** Camille MARTIN, frère de la cliente, sans permis valide, au moins deux fois (**établi**) : le 12/08/2026 pour aller voir l'éclipse à Wolxheim, puis une seconde fois, à une date inconnue, pour retourner dans un bâtiment abandonné qu'il appelle le « haunted hotel ». Il l'a reconnu lui-même les 09 et 10/09/2026, dans une conversation privée en ligne avec `driftptr`, très probablement son neveu Charles[^irc-secret] [^fb-eclipse]. Le reste des trajets s'expliquerait par la cliente elle-même, qui conduirait en état de somnambulisme sous zolpidem, traitement commencé le 07/08/2026 (**hypothèse**)[^traitement] [^somnambulisme] [^rcp].
- **Pourquoi ?** Camille : « j'avais besoin de bouger » (sans emploi, ambiance pesante à la maison)[^irc-secret].
- **Qui est au courant ?** Charles PICARD, fils de la cliente, qui couvre Camille (**probable**)[^irc-secret]. Le mari est témoin des crises de somnambulisme[^somnambulisme].
- **Hors demande** : Camille gère un compte caché et a simulé des attaques contre son propre profil[^irc-secret]. La famille était en vacances en Albanie fin juillet (**probable**)[^gps-alain] [^vacances]. Le mari a très probablement une relation cachée avec une certaine Sandrine Keller, sans lien trouvé avec la voiture (**probable**)[^keller] [^post-supprime] [^diner]. Le fils n'est probablement plus étudiant depuis février 2026, alors qu'il annonce un stage d'été (**probable**)[^cv-charles] [^masto-charles].

## 2. Demande de la cliente

Annabelle PICARD constate depuis plusieurs mois une forte hausse de sa consommation de diesel, une usure anormale des pneus, des kilomètres en trop, un siège et une radio déréglés, et une voiture une fois garée ailleurs. Le garage n'a trouvé aucune fuite. Elle vit avec plusieurs personnes et veut savoir qui utilise la voiture[^mail].

## 3. Méthode

Enquête passive en sources ouvertes, menée selon le cycle du renseignement :

1. **Préparation** : trois questions de la cliente (qui, pourquoi, qui est au courant). Point de départ : son mail et le lien Mastodon de sa signature. Règles : sources publiques uniquement, aucune interaction, rien sur les auteurs réels ou l'infrastructure.
2. **Collecte** : profils publics du foyer et de l'entourage (Mastodon, Facebook, LinkedIn, Bluesky, Pixelfed, Substack, OpenStreetMap), recherche de pseudonymes, dépôts GitHub publics et leur historique, serveur IRC public de Camille, site .onion, archives de la Wayback Machine. Chaque preuve est capturée dans `Preuves/`.
3. **Traitement** : nommage des captures (`personne_plateforme_contenu_date`), extraction des métadonnées des photos et de la vidéo, conversion des heures UTC en heure de Paris, chronologie.
4. **Analyse** : recoupement des dates, des comptes et des lieux ; niveau de certitude pour chaque conclusion ; pistes écartées et doutes notés.
5. **Diffusion** : ce rapport, et la mindmap (`Mindmap/Mindmap.canvas`) qui garde le détail de chaque étape.

Aucun contact, aucun message, aucune tentative d'intrusion.

Points à justifier :
- **Salons IRC protégés** : les clés étaient publiées en clair (commentaire du fichier public `script.js`[^script], fichier `.env` dans l'historique public du dépôt `irc-ufotopia`[^repo-irc]). Lecture seule, clés non reproduites.
- **Lettre de permis** : ouverte depuis un lien partagé en clair dans `#secret`. Authenticité non vérifiée[^permis].
- **Site .onion** : adresse donnée par Camille dans `#secret`, ouvert en lecture seule avec Tor Browser[^onion].

## 4. Outils et commandes

| Outil | Usage | Commande ou procédure |
| --- | --- | --- |
| [Mastodon (API publique)](https://docs.joinmastodon.org/methods/accounts/) | Profils, abonnements, dates de création | `https://mastodon.social/api/v1/accounts/lookup?acct=s_keller` |
| [maigret](https://github.com/soxoj/maigret) (dans [Exegol](https://docs.exegol.com/)) | Recherche de pseudonymes | `maigret driftptr`, `maigret san-keller` (sans récursion) |
| [git](https://git-scm.com/docs/git-log) | Historique des dépôts publics | `git clone https://github.com/Cam-Code-90/irc-ufotopia` puis `git log -p --all` |
| Client IRC ([commandes Ergo](https://github.com/ergochat/ergo/blob/master/docs/MANUAL.md)) | Lecture du serveur de Camille | `/msg NickServ INFO driftptr`, `/msg ChanServ INFO #secret`, `/join #secret <clé>`, `/motd`, `/list`, `/topic` |
| [Tor Browser](https://tb-manual.torproject.org/) | Site .onion | Ouverture en mode « Safest », lecture du code source |
| [exiftool](https://exiftool.org/exiftool_pod.html) | Métadonnées des photos | `exiftool -G alain.png` |
| [ffmpeg](https://ffmpeg.org/ffmpeg-all.html) | Analyse de la vidéo du .onion | `ffmpeg -i video.mp4 -lavfi showspectrumpic=s=1920x1080 spectre.png` ; `ffmpeg -ss 00:01:51 -i video.mp4 -frames:v 2 img_%02d.png` |
| [Wayback Machine (CDX)](https://github.com/internetarchive/wayback/tree/master/wayback-cdx-server) | Contenu supprimé | `https://web.archive.org/cdx/search/cdx?url=mastodon.social/@apicard1*` comparé à l'API Mastodon |
| [OpenStreetMap (API)](https://wiki.openstreetmap.org/wiki/API_v0.6) | Modifications d'Alain | `https://api.openstreetmap.org/api/0.6/changesets?display_name=apicard1` |
| [OSRM](https://project-osrm.org/docs/v5.24.0/api/) | Distances routières | Itinéraire Mundolsheim vers Wolxheim, puis vers Gjirokastër |
| [Maltego](https://docs.maltego.com/) | Comptes liés à l'email public d'Alain | Recherche de l'adresse affichée sur son site |
| [Epieos](https://epieos.com/) | Comptes liés à une adresse email | Recherche de l'adresse |

## 5. Le foyer

| Personne | Ce qu'on sait | Lien avec la voiture |
| --- | --- | --- |
| **Annabelle PICARD**, cliente | Mastodon `@annabelle_67`[^masto-annabelle]. Traitement par zolpidem et sertraline depuis le 07/08[^traitement], crises de somnambulisme[^somnambulisme] | Hypothèse : conduit en dormant (8.2) |
| **Camille MARTIN**, frère | Vit chez elle, sans emploi[^irc-secret]. Comptes : `camille_martin_90`, `Cam-Code-90`, `Ell1maCipher`[^masto-camille] [^gh-camille] [^irc-info]. Permis invalidé depuis 2019[^permis] [^sans-permis] | Établi : au moins 2 trajets (8.1) |
| **Charles PICARD**, fils | Se présente comme étudiant, mais n'est probablement plus à Epitech depuis février 2026 (8.4)[^cv-charles] [^masto-charles]. Pseudonyme `driftptr`, probable (chemin `/Users/charles.picard/` dans son dépôt, « ma mère »)[^gh-driftptr] [^irc-secret] | Au courant, garde le secret |
| **Chloé PICARD**, fille | Étudiante en mode[^masto-chloe] | Aucun élément |
| **Alain PICARD**, mari (`@apicard1`) | Traducteur indépendant à Strasbourg[^site-alain]. Témoin des crises de somnambulisme[^somnambulisme] [^masto-apicard]. En Albanie le 30/07 (photo géolocalisée)[^gps-alain], en vacances en famille fin juillet[^vacances]. Relation cachée probable avec Sandrine Keller (8.5) | Aucun élément |

Entourage :
- **Jean Benoit**, voisin. Il propose de venir garder les plantes pendant les vacances de la famille, ce qu'Annabelle accepte : il entre donc chez eux en leur absence[^plantes]. Il dit aussi noter « TOUT depuis des mois » la nuit dans la rue[^vol-carburant].
- **Sandrine Keller**, qui échange avec le mari en ligne, notamment sous un post qu'il a ensuite supprimé (voir 8.5)[^keller] [^post-supprime]. Profil évalué : ses comptes Mastodon et Bluesky sont créés le même jour (13/07/2026), son Substack le lendemain, sans aucun article. Sur Mastodon elle ne suit que `@apicard1`, et sur Substack elle est abonnée à sa publication. Elle se présente comme cheffe de projet localisation, le même domaine que lui. Ils se tutoient, et il lui demande le 24/07 s'il l'a manquée à un meetup professionnel[^keller]. Profil récent, peu fourni et tourné vers Alain : son identité réelle n'est pas vérifiable (**fiabilité faible**).

Arbre familial (d'après les publications de la famille) :

```
Camille MARTIN (né le 09/03/1990)
  |
  +-- frère de -- Annabelle PICARD == mariée à == Alain PICARD
                         |
                         +-- Charles PICARD (fils)
                         +-- Chloé PICARD (fille)

R. Picard (@rpicard5) : se dit cousin d'Annabelle, lien exact inconnu
```

Sources : frère et permis[^sans-permis] [^permis], mari[^rando] [^somnambulisme], enfants (« ma mère », « Bravo frangin »)[^irc-secret] [^masto-charles], cousin[^rpicard5]. Les parents d'Alain et d'Annabelle ne sont pas identifiés.

## 6. Qui sait quoi

| Qui | Sait quoi | Certitude | Sur quelle base |
| --- | --- | --- | --- |
| Charles (`driftptr`) | Camille a pris la voiture, et il promet de ne rien dire | Probable (identité de `driftptr` probable) | Conversation `#secret`[^irc-secret] |
| Charles | Le traitement de sa mère | Probable | Conversation `#secret`[^irc-secret] |
| Camille | Le traitement et les crises de somnambulisme d'Annabelle (« les médocs et la nightwalker ») | Établi | Conversation `#secret`[^irc-secret] |
| Alain | Les crises de somnambulisme de sa femme | Établi | Post d'Annabelle du 31/08 qui le cite[^somnambulisme] |
| Annabelle | Son frère n'a pas le permis | Établi | Son post du 14/08[^sans-permis] |
| Annabelle | Ne sait pas qui prend la voiture | Établi | Son mail[^mail], son post du 05/09[^vol-carburant] |
| Jean Benoit | Ce qui se passe la nuit dans la rue | Hypothèse (il le dit, notes non publiées) | Sa réponse du 07/09[^vol-carburant] |

## 7. Chronologie

| Date             | Fait                                                     | Source                         |
| ---------------- | -------------------------------------------------------- | ------------------------------ |
| 09/12/2019       | Permis de Camille invalidé                               | [^permis]                      |
| 17/07/2026       | Charles annonce avoir trouvé un stage d'été              | [^masto-charles]               |
| 21/07/2026       | Annabelle annonce des vacances en famille ; le voisin propose de garder les plantes | [^vacances] [^plantes] |
| 30/07/2026       | Alain en Albanie (photo géolocalisée) ; post de vacances supprimé ensuite | [^gps-alain] [^post-supprime] |
| 04/08/2026       | Annabelle : « Ces vacances nous ont vraiment fait du bien » | [^vacances]                 |
| 07/08/2026       | Annabelle commence un traitement (zolpidem, sertraline)  | [^traitement]                  |
| 12/08/2026       | Éclipse : Camille prend la voiture, Annabelle la cherche | [^irc-secret]                  |
| 13 et 14/08/2026 | Camille publie ses photos de l'éclipse à Wolxheim        | [^masto-camille] [^fb-eclipse] |
| 14/08/2026       | Annabelle : son frère n'a pas le permis                  | [^sans-permis]                 |
| 31/08/2026       | Annabelle « ENCORE » en crise de somnambulisme           | [^somnambulisme]               |
| 03/09/2026       | Alain : photos d'un dîner à deux pendant l'horaire du meetup annoncé | [^meetup] [^diner] |
| 05/09/2026       | Annabelle soupçonne un vol de carburant                  | [^vol-carburant]               |
| 08/09/2026       | Camille crée son compte IRC `Cam_Code_90` (23:03)        | [^irc-info]                    |
| 09 et 10/09/2026 | Conversation `#secret` : aveux de Camille                | [^irc-secret]                  |
| Date inconnue    | Camille retourne au « haunted hotel » avec la voiture    | [^irc-secret]                  |

## 8. Analyse

### 8.1 Camille a pris la voiture (établi)

Dans `#secret`, `driftptr` demande « c'est toi cam ? », réponse « yep ». `Ell1maCipher` est le compte administrateur du serveur IRC de Camille[^irc-info].

- **Première utilisation, le 12/08/2026** : Camille reconnaît « c'est moi qui l'avait prise » le jour de l'éclipse[^irc-secret]. Ses posts le confirment : seul sur un « spot caché » (« il n'y avait personne »)[^masto-camille], il photographie une Citroën bleue (C3 Picasso d'après la forme) sur place, à Wolxheim[^fb-eclipse]. C'est donc très probablement la voiture d'Annabelle (**probable** : plaque non visible, modèle non confirmé par une autre source).
- **Seconde utilisation, date inconnue** : il dit être retourné au « haunted hotel » avec la voiture, « les 2 seules et unique fois »[^irc-secret]. Le lieu n'est pas identifié (voir 10).

Il n'a pas de permis valide[^sans-permis] [^permis].

### 8.2 Le reste : Annabelle en état de somnambulisme (hypothèse)

- Un seul trajet connu de Camille fait environ 41 km aller-retour[^osm], loin des pleins fréquents décrits « depuis plusieurs mois »[^mail]. Charles : « c'est pas le problème principal »[^irc-secret].
- Annabelle prend du zolpidem depuis le 07/08[^traitement] et fait des crises de somnambulisme à répétition[^somnambulisme].
- La notice officielle du zolpidem cite « conduire en état de somnambulisme », « accompagnés d'amnésie au réveil »[^rcp]. La notice de la sertraline cite aussi le somnambulisme parmi ses effets indésirables (rare)[^rcp-sertraline].
- Camille évoque « les médocs et la nightwalker » (la somnambule) à la maison[^irc-secret].

Aucune source ne montre Annabelle au volant : c'est une hypothèse.

### 8.3 Lieu des vacances (probable)

La famille a passé ses vacances dans la région de Gjirokastër, en Albanie. La photo d'Alain, prise le 30/07/2026 à Gerhot (Gjirokastër), le place là-bas (**établi** pour Alain)[^gps-alain]. Le même jour, il publie un selfie « #vacances »[^post-supprime], et Annabelle parle de vacances « avec ma famille » avant et après cette date[^vacances]. Que toute la famille y était reste **probable** : aucune source ne montre Annabelle ou les enfants sur place.

### 8.4 Charles : sa vraie situation (probable)

- En public, il se présente comme étudiant : le 17/07/2026, au career meeting Epitech, il écrit « content d'avoir trouvé un stage pour cet été ! », et sa sœur lui répond « Bravo frangin »[^masto-charles].
- Son propre CV le présente comme « Développeur logiciel » et arrête Epitech en février 2026, juste après un stage chez Sogeti en janvier 2026[^cv-charles].
- Son dépôt `dev-tools` contient le chemin `/Users/charles.picard/Documents/dev/freelance-july2026`[^gh-driftptr] : en juillet 2026, il travaille en freelance.

Charles n'est donc probablement plus étudiant depuis février 2026 et travaille en indépendant. L'annonce d'un stage d'été ne colle pas avec son CV (**probable** : le lien avec le dépôt passe par `driftptr`, voir 10).

### 8.5 Le mari et Sandrine Keller : relation cachée (probable)

- Les comptes de Sandrine sont créés les 13 et 14/07/2026, trois semaines après ceux d'Alain. Sur Mastodon, elle ne suit que lui[^keller].
- Sur Substack, ils se tutoient. Le 24/07, il lui écrit « je t'ai pas vue jeudi au product meetup finalement ? » : il est allé à un meetup produit, qui n'est pas son métier de traducteur, et s'attendait à l'y voir[^keller].
- Le 30/07, sous son selfie de vacances, elle demande « et mes photos tu as aimé ? ». Il répond « ça m'a fait très plaisir ! », puis supprime le selfie ; les réponses restent visibles[^post-supprime].
- Le 01/09, il partage le lien d'un meetup d'échange linguistique prévu le 03/09 de 19 h à 21 h[^meetup]. Le 03/09, il publie sous `#meetup` deux photos de restaurant : une table avec deux couverts, un verre de vin et un vêtement posé sur la chaise d'en face[^diner]. Rien sur ces photos ne montre un échange de groupe.

Ces faits vont dans le sens d'une relation qu'Alain ne montre pas à sa famille (**probable**). Aucune source ne les montre ensemble ni ne nomme la relation : ce n'est pas établi. Rien ne relie cette relation à la voiture.

### 8.6 Déplacements d'Alain (probable)

- **OpenStreetMap** : 13 modifications du 17/07 au 01/09/2026, toutes sur des commerces (horaires, téléphone, adresse) : 12 dans le centre de Strasbourg, 1 à Mundolsheim (pharmacie, 21/07). Elles sont faites à midi, l'après-midi et le soir, jusqu'à 23 h 39[^osm-alain]. Certaines s'appuient sur des images Panoramax : elles ne prouvent pas toutes sa présence sur place.
- **Sorties publiées** : café en terrasse le 18/07[^masto-apicard], meetup en ligne du groupe « FRENGLISH » le 21/07[^meetup-0721], meetup produit le jeudi 23/07[^keller], Albanie le 30/07[^gps-alain], restaurant le 03/09[^diner].

Alain travaille en indépendant et, depuis le domicile familial (Mundolsheim, probable), se déplace surtout vers le centre de Strasbourg, en journée comme en soirée (**probable**). Aucune trace ne le relie à la voiture d'Annabelle.

### 8.7 La vidéo du site .onion (énigme non résolue)

La vidéo est une copie identique de « 11B-X-1371 »[^11b]. Ce que nous y avons relevé[^video] :
- de 0:32 à 0:55, une lumière clignote en Morse : « 2015 THERE WILL BE THREE » ;
- le spectrogramme du son montre « You are already dead » et « We are the antivirus » ;
- de 1:26 à 1:32, 20 symboles (un triangle dans un carré et un point), alphabet non identifié ;
- à 1:51 et à 1:58, deux textes chiffrés, lisibles en partie, non déchiffrés.

Ces éléments viennent de la vidéo d'origine et sont déjà documentés publiquement. Aucun message ajouté par Camille n'a été trouvé, et le lieu du « haunted hotel » n'en ressort pas.

## 9. Pistes écartées

| Piste | Raison |
| --- | --- |
| Fuite de carburant | Le garage n'a rien trouvé[^mail] |
| Le mari ou Sandrine Keller au volant | Aucun lien avec la voiture trouvé ; leur relation est traitée en 8.5[^keller] |
| Instagram `@cam_90`, `@camille_martin` | Sans lien avec Camille[^insta] |
| La vidéo du .onion montre le « haunted hotel » | Copie de la vidéo publique « 11B-X-1371 » (2015, Pologne)[^11b] |
| Comptes `tatianapicard` et `marymcaly23` (Mary demande la voiture d'Annabelle) | Créés le 02/12/2026, bien après les faits ; ils ne dialoguent qu'entre eux, sans aucune interaction avec la famille : écartés[^faux-comptes] |

## 10. Zones d'ombre

- Date du second trajet de Camille et lieu du « haunted hotel » : inconnus.
- **Camille a-t-il pris la voiture plus de 2 fois ?** Sa version change (« c'est qu'une fois », puis « les 2 seules fois »)[^irc-secret]. Le siège et la radio déréglés font penser à un autre conducteur qu'Annabelle[^mail], et 3 de ses 8 infractions passées ont eu lieu entre 0 h et 6 h[^permis]. Cela pèse contre l'hypothèse du somnambulisme comme seule explication du reste.
- Camille dit à Charles « ta soeur a emmené sa voiture au garage », alors que d'après le mail c'est Annabelle qui l'a emmenée[^irc-secret] [^mail].
- `driftptr` signe ses commits `driftptr@proton.me`, alors que le CV de Charles donne `chrlspicard@proton.me` : le lien entre les deux reste probable, pas prouvé[^gh-driftptr] [^cv-charles].
- Le pastebin cité par Camille : non trouvé[^irc-secret]. Aucune source accessible ne le donne : la vidéo est une copie identique de « 11B-X-1371 »[^11b], la page .onion n'est qu'un lecteur vidéo sans commentaire ni lien[^onion], et le serveur IRC n'affiche que son message d'accueil, sans sujet de salon[^irc-info]. Le seul pastebin trouvé, celui d'Alain (03/08, liste d'outils de traduction), n'a pas de rapport avec l'affaire[^paste-alain].
- Les notes nocturnes du voisin Jean Benoit : non publiées à notre connaissance[^vol-carburant].
- **La voiture pendant les vacances** : Alain était en Albanie le 30/07 (**établi**)[^gps-alain], et Annabelle parle de vacances « avec ma famille » (**probable** qu'elle l'accompagnait, on ne sait pas si Camille est parti aussi)[^vacances]. Si la voiture est restée à Mundolsheim avec Camille, elle était à sa disposition, ce qui pourrait expliquer une partie des kilomètres, alors qu'il parle de « 2 seules fois »[^irc-secret]. Le voisin, qui venait garder les plantes, entrait aussi dans la maison pendant cette période[^plantes]. Si la voiture est partie avec eux, le trajet (1 899 km aller, environ 3 800 km aller-retour[^osm-albanie]) pèserait aussi dans l'usure. Aucune source ne permet de trancher.
- **Le post supprimé d'Alain** : le 30/07, il publie un selfie de vacances (« Ça fait du bien de déconnecter un peu du boulot. Mais qui est sur Mastodon fin juillet ? #vacances ») puis le supprime. Sandrine Keller y avait répondu « ça te va bien, et mes photos tu as aimé ? », et Alain « Elles sont très bien, ça m'a fait très plaisir ! » ; ces deux réponses sont toujours visibles[^post-supprime] [^keller]. La raison de la suppression est inconnue ; elle va dans le sens d'une relation qu'il préfère cacher (8.5).

**Découvertes annexes** : Camille gère un compte caché, `Ell1maCipher`, et a simulé des attaques contre son propre profil[^irc-secret] ; son CV LinkedIn affiche « permis B »[^linkedin-camille].

## 11. Limites des preuves

- Aucune source ne montre directement qui est au volant. Les seuls aveux sont ceux de Camille, dans un salon qu'il croyait privé.
- Les kilomètres réels de la voiture ne sont donnés par aucune source : on ne peut pas chiffrer la part de chaque conducteur.
- Le lien entre un pseudonyme et une personne (`driftptr` et Charles) repose sur des indices, pas sur une preuve.
- Les profils peuvent être modifiés ou supprimés (cas du post d'Alain) : les captures datées de `Preuves/` font foi.
- Les métadonnées d'une photo peuvent être modifiées. Ici, celles de la photo d'Alain concordent avec son post du même jour.
- La relation entre Alain et Sandrine repose sur des indices : aucune source ne les montre ensemble.
- La lettre de permis n'est pas authentifiée (fautes dans le texte du scan).
- L'enquête se limite aux sources publiques : comptes privés, messages privés et notes du voisin restent inaccessibles.

## 12. Sources

Consultées du 24/11/2026 au 06/12/2026. Captures dans `Preuves/`. La date de consultation est précisée quand elle est connue.

### Fiabilité des sources

| Source | Fiabilité | Pourquoi |
| --- | --- | --- |
| Posts Mastodon de la famille | Bonne | Publiés par les personnes elles-mêmes et capturés. Ce sont des déclarations, pas des preuves matérielles |
| Conversation `#secret` | Bonne pour les aveux de Camille | Propos spontanés, dans un salon qu'il croyait privé. Identité de `driftptr` seulement probable |
| Lettre de permis | Moyenne | Lien partagé par `driftptr`, fautes dans le scan, non authentifiée. Cohérente avec le post d'Annabelle du 14/08 |
| CV LinkedIn de Camille (« permis B ») | Faible sur ce point | Contredit par la lettre et par sa sœur |
| Wayback Machine | Bonne | Archive tierce, capture datée |
| Métadonnées GPS de la photo d'Alain | Moyenne à bonne | Modifiables, mais cohérentes avec son post « #vacances » du même jour |
| Notices ANSM | Bonne | Source officielle |
| Comptes de Sandrine Keller | Faible | Comptes récents, peu de contenu, identité non vérifiable |
| Comptes `tatianapicard` et `marymcaly23` | Très faible | Créés après les faits, sans lien avec la famille |

### Liste des sources

[^mail]: Mail d'Annabelle PICARD à PI_Tech (sujet du projet, page 1).
[^masto-annabelle]: https://mastodon.social/@annabelle_67 (consulté le 24/11/2026)
[^traitement]: Post Mastodon d'Annabelle du 07/08/2026, « Nouveau traitement » (boîtes de Zolpidem Biogaran 10 mg et de Sertraline). `Preuves/annabelle_mastodon_post-traitement-zolpidem-sertraline_2026-08-07.png`
[^somnambulisme]: Post Mastodon d'Annabelle du 31/08/2026 (crise de somnambulisme, citant `@apicard1`). `Preuves/annabelle_mastodon_post-somnambulisme_2026-08-31.png`
[^sans-permis]: Post Mastodon d'Annabelle du 14/08/2026 (son frère n'a pas le permis). `Preuves/annabelle_mastodon_post-frere-sans-permis_2026-08-14.png`
[^vol-carburant]: Post Mastodon d'Annabelle du 05/09/2026 et réponse de `@JeanBenoit` du 07/09/2026. `Preuves/annabelle_mastodon_post-vol-carburant-reponse-jeanbenoit_2026-09-05.png`
[^plantes]: Post Mastodon d'Annabelle du 21/07/2026 (« Bientôt les vacances avec ma famille ») et réponses de `@JeanBenoit` (« je viens garder vos plantes ? ») et d'Annabelle (« Mais avec plaisirs !! »), https://mastodon.social/@annabelle_67/116959339699638394. `Preuves/jeanbenoit_mastodon_reponses-garde-plantes_2026-07-21.png`
[^rcp]: RCP de ZOLPIDEM BIOGARAN 10 mg, rubrique 4.4 « Somnambulisme et comportements associés » (ANSM, mis à jour le 28/05/2024), https://base-donnees-publique.medicaments.gouv.fr/medicament/62969974/extrait
[^rcp-sertraline]: RCP de SERTRALINE VIATRIS 50 mg, rubrique 4.8 « Effets indésirables » (ANSM, mis à jour le 27/06/2025), https://base-donnees-publique.medicaments.gouv.fr/medicament/63417060/extrait
[^masto-camille]: https://mastodon.social/@camille_martin_90 (post du 13/08/2026, consulté le 24/11/2026). `Preuves/camille_mastodon_eclipse-soleil-spot-cache_2026-08-13_1.jpg`, `Preuves/camille_mastodon_eclipse-croissant-spot-cache_2026-08-13_2.jpg`
[^fb-eclipse]: Post Facebook de Camille du 14/08/2026, Wolxheim, https://www.facebook.com/profile.php?id=61591912180973 (consulté le 06/12/2026). `Preuves/camille_facebook_post-eclipse-wolxheim_2026-08-14.png`, `Preuves/camille_facebook_eclipse-voiture-bleue_2026-08-14.jpg`
[^linkedin-camille]: https://www.linkedin.com/in/camille-martin-08016b425/ (consulté le 24/11/2026). `Preuves/camille_linkedin_cv-permis-b.jpeg`
[^gh-camille]: https://github.com/Cam-Code-90 (consulté le 24/11/2026)
[^repo-irc]: https://github.com/Cam-Code-90/irc-ufotopia (historique des commits, consulté le 06/12/2026)
[^script]: https://ufotopia.fr/script.js (consulté le 06/12/2026)
[^irc-info]: irc.ufotopia.fr, NickServ INFO et ChanServ INFO (`ell1macipher`, `driftptr`, `Cam_Code_90` créé le 08/09/2026 21:03 UTC) ; `/MOTD`, `/LIST` et `/TOPIC` consultés le 06/12/2026 (message d'accueil seul, aucun sujet de salon)
[^irc-secret]: irc.ufotopia.fr, salon `#secret`, 09/09/2026 23:52 au 10/09/2026 00:29 (consulté le 06/12/2026). `Preuves/irc-ufotopia_chat-cam-driftptr_2026-09-09_2-second-canal-aveu-eclipse.png`, `Preuves/irc-ufotopia_chat-cam-driftptr_2026-09-10_3-alias-ell1macipher.png`
[^permis]: Lettre de retrait de permis de Camille MARTIN (lien OneDrive partagé dans `#secret`, consulté le 06/12/2026). `Preuves/camille_onedrive-driftptr_lettre-retrait-permis_2019.jpeg`
[^gh-driftptr]: https://github.com/driftptr (dépôt dev-tools, `sync_paths.py`)
[^cv-charles]: CV DoYouBuzz de Charles Picard (consulté le 24/11/2026). `Preuves/charles_cv-doyoubuzz.png`
[^masto-charles]: Post Mastodon de `@charles_pi` du 17/07/2026 (career meeting Epitech, « content d'avoir trouvé un stage pour cet été ! ») et réponse de `@chloepicard` du 28/07/2026 (« Bravo frangin »), https://mastodon.social/@charles_pi (consulté le 24/11/2026). `Preuves/charles_mastodon_post-career-meeting-epitech-reponse-chloe-frangin_2026-07-17.png`
[^rando]: Post Mastodon d'Annabelle du 25/06/2026 (randonnée avec son mari). `Preuves/annabelle_mastodon_post-rando-avec-mari_2026-06-25.png`
[^rpicard5]: Post Mastodon de `@rpicard5` du 23/11/2026 (« Au bar avec ma cousine !! @annabelle_67 »), https://mastodon.social/@rpicard5 (consulté le 24/11/2026). `Preuves/rpicard5_mastodon_post-bar-avec-cousine_2026-11-23.png`
[^meetup]: Lien Meetup partagé par `@apicard1` le 01/09/2026 (« English & French language exchange », 03/09/2026 de 19 h à 21 h, Chez les Lùschtig, 86 Grand'Rue, Strasbourg), https://mastodon.social/@apicard1 (consulté le 06/12/2026). `Preuves/apicard1_mastodon_profil-activite-photos-restaurant_2026-09-06.png`
[^meetup-0721]: Billet Meetup publié par `@apicard1` le 21/07/2026 (groupe « FRENGLISH Paris France », 18 h 20). `Preuves/apicard1_mastodon_ticket-meetup-frenglish_2026-07-21.png`
[^diner]: Post Mastodon de `@apicard1` du 03/09/2026 (`#meetup`, deux photos de restaurant), https://mastodon.social/@apicard1 (consulté le 06/12/2026). `Preuves/apicard1_mastodon_photo-restaurant-interieur-deux-couverts_2026-09-03_2.png`, `Preuves/apicard1_mastodon_photo-restaurant-terrasse-soir_2026-09-03_1.png`
[^osm-alain]: https://www.openstreetmap.org/user/apicard1 (compte créé le 23/06/2026, historique des modifications via l'API publique, consulté le 06/12/2026)
[^video]: `video.mp4` du site .onion, analysée image par image et en spectrogramme avec ffmpeg (06/12/2026). `Preuves/onion_spectrogramme.png`, `Preuves/onion_symboles_1m26.png`, `Preuves/onion_symboles_1m26_liste.png`, `Preuves/onion_texte_1m51.png`, `Preuves/onion_texte_1m58.png`
[^paste-alain]: https://pastebin.com/PJxJncsZ (lien publié dans les notes Substack d'Alain, https://substack.com/@apicard1/notes, consulté le 06/12/2026). `Preuves/alain-picard_pastebin_stack-outils_PJxJncsZ_2026-08-03.txt`
[^masto-chloe]: https://mastodon.social/@chloepicard/ (consulté le 24/11/2026). `Preuves/chloe_mastodon_post-cursus-mode_2026-08-10.png`
[^masto-apicard]: https://mastodon.social/@apicard1 (consulté le 24/11/2026). `Preuves/apicard1_mastodon_profil-activite-photos-restaurant_2026-09-06.png`, `Preuves/apicard1_mastodon_photo-cafe-terrasse_2026-07-18.png`
[^site-alain]: Site d'Alain Picard, qui renvoie lui-même vers `@apicard1`, https://app.alainpicard-traduction.workers.dev/ (consulté le 06/12/2026). `Preuves/alain-picard_site_page-accueil_2026-12-06.html`
[^keller]: https://mastodon.social/@s_keller, https://bsky.app/profile/san-keller.bsky.social, https://gram.social/sandrine-k, https://substack.com/@sandrinekeller/notes (consulté le 06/12/2026). `Preuves/skeller_mastodon_photo-terrasse-bord-de-riviere_2026-09-01.png`, `Preuves/skeller_pixelfed_soiree-ete_2026-07-13.png`
[^insta]: https://www.instagram.com/cam_90/
[^osm]: OpenStreetMap (OSRM), Mundolsheim à Wolxheim : 20,6 km.
[^onion]: `qqugltfnewk5mmetrmjnsugoeh5ycsphly6jrblpg6exkivcesyovgid.onion` (adresse donnée dans `#secret`). Page consultée le 06/12/2026 (un simple lecteur de `video.mp4`, code source lu dans Tor Browser). `Preuves/onion_planche_contact.png`, `Preuves/onion_spectrogramme.png`, `Preuves/onion_video_image-1m24-oeil-g-fenetre-pins.png`
[^11b]: https://en.wikipedia.org/wiki/11B-X-1371 (consulté le 06/12/2026)
[^vacances]: Posts Mastodon d'Annabelle du 21/07/2026 (« Bientôt les vacances avec ma famille ») et du 04/08/2026, en réponse à `@apicard1` (« Ces vacances nous ont vraiment fait du bien »), https://mastodon.social/@annabelle_67. `Preuves/jeanbenoit_mastodon_reponses-garde-plantes_2026-07-21.png` (post du 21/07)
[^gps-alain]: Métadonnées de la photo du site d'Alain (https://app.alainpicard-traduction.workers.dev/alain.png) : GPS 40,08013 N / 20,1383 E (Gerhot, Gjirokastër, Albanie), altitude 120 m, 30/07/2026 11:32:45 UTC, logiciel iOS 26.1 (consulté le 06/12/2026). `Preuves/alain-picard_site_photo.png`, `Preuves/alain-picard_site_photo_metadonnees-gps_2026-12-06.txt`
[^post-supprime]: Post Mastodon d'`@apicard1` du 30/07/2026 12:48 UTC, supprimé depuis, récupéré par la Wayback Machine (capture du 30/07/2026 13:39), https://web.archive.org/web/20260730133922/https://mastodon.social/@apicard1/117009002092709312. `Preuves/alain-picard_mastodon_post-supprime-selfie-vacances_2026-07-30.png`
[^osm-albanie]: OpenStreetMap (OSRM), Mundolsheim à Gjirokastër : 1 899 km, environ 24 h de route (aller).
[^faux-comptes]: https://mastodon.social/@tatianapicard, https://mastodon.social/@marymcaly23 (comptes créés le 02/12/2026). `Preuves/marymcaly23_mastodon_photo-citroen-bleue-j-adore-conduire_2026-12-02.jpg`
