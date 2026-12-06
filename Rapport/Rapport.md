# Rapport d'enquête : le véhicule d'Annabelle PICARD

Enquêteurs : Baptiste et Charly (PI_Tech). Enquête du 24/11/2026 au 06/12/2026.

> Chaque affirmation renvoie à une source numérotée (`[^n]`), listée en section 9 avec sa capture dans `Preuves/`.
> Certitude : **établi** (source directe), **probable** (plusieurs indices concordants), **hypothèse** (indices sans preuve directe).

## 1. Résumé

- **Qui utilise la voiture ?** Camille MARTIN, frère de la cliente, au moins deux fois et sans permis valide (**établi**)[^irc-secret]. Le reste des trajets s'expliquerait par la cliente elle-même, qui conduirait en état de somnambulisme sous zolpidem (**hypothèse**)[^traitement] [^somnambulisme] [^rcp]. Autre piste : la voiture a pu rester à la disposition de Camille pendant les vacances du couple en Albanie, fin juillet (**hypothèse**)[^gps-alain] [^vacances].
- **Pourquoi ?** Camille : « j'avais besoin de bouger » (sans emploi, ambiance pesante à la maison)[^irc-secret].
- **Qui est au courant ?** Charles PICARD, fils de la cliente, qui couvre Camille (**probable**)[^irc-secret]. Le mari est témoin des crises de somnambulisme[^somnambulisme].

## 2. Demande de la cliente

Annabelle PICARD constate depuis plusieurs mois une forte hausse de sa consommation de diesel, une usure anormale des pneus, des kilomètres en trop, un siège et une radio déréglés, et une voiture une fois garée ailleurs. Le garage n'a trouvé aucune fuite. Elle vit avec plusieurs personnes et veut savoir qui utilise la voiture[^mail].

## 3. Méthode

Enquête passive en sources ouvertes : lecture de profils publics (Mastodon, Facebook, LinkedIn, Bluesky, Pixelfed), recherche de pseudonymes (maigret), lecture de dépôts GitHub publics et de leur historique, lecture du serveur IRC public de Camille, archives de la Wayback Machine, métadonnées des photos (exiftool), recherche d'adresses email (Maltego, Epieos). Démarche : partir du mail et du compte Mastodon de la cliente, suivre les comptes liés, archiver chaque preuve dans `Preuves/`, puis recouper les dates et les sources. Aucun contact, aucun message, aucune tentative d'intrusion, aucune recherche sur les auteurs réels ou l'infrastructure.

Points à justifier :
- **Salons IRC protégés** : les clés étaient publiées en clair (commentaire du fichier public `script.js`[^script], fichier `.env` dans l'historique public du dépôt `irc-ufotopia`[^repo-irc]). Lecture seule, clés non reproduites.
- **Lettre de permis** : ouverte depuis un lien partagé en clair dans `#secret`. Authenticité non vérifiée[^permis].
- **Site .onion** : adresse donnée par Camille dans `#secret`, ouvert en lecture seule avec Tor Browser[^onion].

## 4. Le foyer

| Personne | Ce qu'on sait | Lien avec la voiture |
| --- | --- | --- |
| **Annabelle PICARD**, cliente | Mastodon `@annabelle_67`[^masto-annabelle]. Traitement par zolpidem et sertraline depuis le 07/08[^traitement], crises de somnambulisme[^somnambulisme] | Hypothèse : conduit en dormant (6.2) |
| **Camille MARTIN**, frère | Vit chez elle, sans emploi[^irc-secret]. Comptes : `camille_martin_90`, `Cam-Code-90`, `Ell1maCipher`[^masto-camille] [^gh-camille] [^irc-info]. Permis invalidé depuis 2019[^permis] [^sans-permis] | Établi : au moins 2 trajets (6.1) |
| **Charles PICARD**, fils | Étudiant en informatique[^cv-charles]. Pseudonyme `driftptr`, probable (chemin `/Users/charles.picard/` dans son dépôt, « ma mère »)[^gh-driftptr] [^irc-secret] | Au courant, garde le secret |
| **Chloé PICARD**, fille | Étudiante en mode[^masto-chloe] | Aucun élément |
| **Alain PICARD**, mari (`@apicard1`) | Traducteur indépendant à Strasbourg[^site-alain]. Témoin des crises de somnambulisme[^somnambulisme] [^masto-apicard]. En vacances en Albanie fin juillet (photo géolocalisée du 30/07)[^gps-alain] [^vacances] | Aucun élément ; absent d'Alsace fin juillet (voir 8) |

Entourage : Jean Benoit, voisin, qui dit noter « TOUT depuis des mois » la nuit dans la rue[^vol-carburant] ; Sandrine Keller, qui échange avec le mari en ligne, notamment sous un post qu'il a ensuite supprimé (voir 8)[^keller] [^post-supprime].

## 5. Chronologie

| Date             | Fait                                                     | Source                         |
| ---------------- | -------------------------------------------------------- | ------------------------------ |
| 09/12/2019       | Permis de Camille invalidé                               | [^permis]                      |
| 21/07/2026       | Annabelle annonce des vacances en famille                | [^vacances]                    |
| 30/07/2026       | Alain en Albanie (photo géolocalisée) ; post de vacances supprimé ensuite | [^gps-alain] [^post-supprime] |
| 04/08/2026       | Annabelle : « Ces vacances nous ont vraiment fait du bien » | [^vacances]                 |
| 07/08/2026       | Annabelle commence un traitement (zolpidem, sertraline)  | [^traitement]                  |
| 12/08/2026       | Éclipse : Camille prend la voiture, Annabelle la cherche | [^irc-secret]                  |
| 13 et 14/08/2026 | Camille publie ses photos de l'éclipse à Wolxheim        | [^masto-camille] [^fb-eclipse] |
| 14/08/2026       | Annabelle : son frère n'a pas le permis                  | [^sans-permis]                 |
| 31/08/2026       | Annabelle « ENCORE » en crise de somnambulisme           | [^somnambulisme]               |
| 05/09/2026       | Annabelle soupçonne un vol de carburant                  | [^vol-carburant]               |
| 08/09/2026       | Camille crée son compte IRC `Cam_Code_90` (23:03) et met en ligne sa page .onion (23:54) | [^irc-info] [^onion] |
| 09 et 10/09/2026 | Conversation `#secret` : aveux de Camille                | [^irc-secret]                  |
| Date inconnue    | Camille retourne au « haunted hotel » avec la voiture    | [^irc-secret]                  |

## 6. Analyse

### 6.1 Camille a pris la voiture (établi)

Dans `#secret`, `driftptr` demande « c'est toi cam ? », réponse « yep ». Camille reconnaît : « c'est moi qui l'avait prise » le jour de l'éclipse, puis être retourné au « haunted hotel », « les 2 seules et unique fois »[^irc-secret]. `Ell1maCipher` est le compte administrateur du serveur IRC de Camille[^irc-info]. Ses posts de l'éclipse le confirment : seul sur un « spot caché » (« il n'y avait personne »)[^masto-camille], il photographie une Citroën bleue (C3 Picasso d'après la forme) sur place[^fb-eclipse]. C'est donc très probablement la voiture d'Annabelle (**probable** : plaque non visible, modèle non confirmé par une autre source). Il n'a pas de permis valide[^sans-permis] [^permis].

### 6.2 Le reste : Annabelle en état de somnambulisme (hypothèse)

- Un seul trajet connu de Camille fait environ 41 km aller-retour[^osm], loin des pleins fréquents décrits « depuis plusieurs mois »[^mail]. Charles : « c'est pas le problème principal »[^irc-secret].
- Annabelle prend du zolpidem depuis le 07/08[^traitement] et fait des crises de somnambulisme à répétition[^somnambulisme].
- La notice officielle du zolpidem cite « conduire en état de somnambulisme », « accompagnés d'amnésie au réveil »[^rcp]. La notice de la sertraline cite aussi le somnambulisme parmi ses effets indésirables (rare)[^rcp-sertraline].
- Camille évoque « les médocs et la nightwalker » (la somnambule) à la maison[^irc-secret].

Aucune source ne montre Annabelle au volant : c'est une hypothèse.

## 7. Pistes écartées

| Piste | Raison |
| --- | --- |
| Fuite de carburant | Le garage n'a rien trouvé[^mail] |
| Le mari et Sandrine Keller | Aucun lien avec la voiture trouvé, pas complètement écartée[^keller] |
| Instagram `@cam_90`, `@camille_martin` | Sans lien avec Camille[^insta] |
| La vidéo du .onion montre le « haunted hotel » | Copie de la vidéo publique « 11B-X-1371 » (2015, Pologne)[^11b] |
| Comptes `tatianapicard` et `marymcaly23` (Mary demande la voiture d'Annabelle) | Créés le 02/12/2026, ils ne dialoguent qu'entre eux ; aucune interaction d'Annabelle ou de la famille : jugés fictifs[^faux-comptes] |

## 8. Zones d'ombre

- Date du second trajet de Camille et lieu du « haunted hotel » : inconnus.
- **Camille a-t-il pris la voiture plus de 2 fois ?** Sa version change (« c'est qu'une fois », puis « les 2 seules fois »)[^irc-secret]. Le siège et la radio déréglés font penser à un autre conducteur qu'Annabelle[^mail], et 3 de ses 8 infractions passées ont eu lieu entre 0 h et 6 h[^permis]. Cela pèse contre l'hypothèse du somnambulisme comme seule explication du reste.
- Camille dit à Charles « ta soeur a emmené sa voiture au garage », alors que d'après le mail c'est Annabelle qui l'a emmenée[^irc-secret] [^mail].
- `driftptr` signe ses commits `driftptr@proton.me`, alors que le CV de Charles donne `chrlspicard@proton.me` : le lien entre les deux reste probable, pas prouvé[^gh-driftptr] [^cv-charles].
- Le pastebin cité par Camille : non trouvé[^irc-secret]. Aucune source accessible ne le donne : la vidéo est une copie identique de « 11B-X-1371 »[^11b], la page .onion n'est qu'un lecteur vidéo sans commentaire ni lien (`robots.txt` et `sitemap.xml` absents)[^onion], et le serveur IRC n'affiche que son message d'accueil, sans sujet de salon[^irc-info]. Le seul pastebin trouvé, celui d'Alain (03/08, liste d'outils de traduction), n'a pas de rapport avec l'affaire[^paste-alain].
- Les notes nocturnes du voisin Jean Benoit : non publiées à notre connaissance[^vol-carburant].
- **La voiture pendant les vacances** : le couple était en Albanie fin juillet[^gps-alain] [^vacances]. Si la voiture est restée à Mundolsheim, Camille, qui vit à la maison, l'avait à disposition pendant environ deux semaines, ce qui pourrait expliquer une partie des kilomètres. Si elle est partie avec eux, le trajet (1 899 km aller, environ 3 800 km aller-retour[^osm-albanie]) pèserait aussi dans l'usure. Aucune source ne permet de trancher.
- **Le post supprimé d'Alain** : le 30/07, il publie un selfie de vacances (« Ça fait du bien de déconnecter un peu du boulot. Mais qui est sur Mastodon fin juillet ? #vacances ») puis le supprime. Sandrine Keller y avait répondu « ça te va bien, et mes photos tu as aimé ? », et Alain « Elles sont très bien, ça m'a fait très plaisir ! » ; ces deux réponses sont toujours visibles[^post-supprime] [^keller]. La raison de la suppression est inconnue. Ils exercent le même métier (localisation) : rien ne montre un lien autre que professionnel.

**Découvertes annexes** : Camille gère un compte caché, `Ell1maCipher`, et a simulé des attaques contre son propre profil[^irc-secret] ; son CV LinkedIn affiche « permis B »[^linkedin-camille].

## 9. Sources

Consultées du 24/11/2026 au 06/12/2026. Captures dans `Preuves/`.

[^mail]: Mail d'Annabelle PICARD à PI_Tech (sujet du projet, page 1).
[^masto-annabelle]: https://mastodon.social/@annabelle_67
[^traitement]: Post Mastodon d'Annabelle du 07/08/2026, « Nouveau traitement » (boîtes de Zolpidem Biogaran 10 mg et de Sertraline). `Preuves/annabelle_mastodon_post-traitement-zolpidem-sertraline_2026-08-07.png`
[^somnambulisme]: Post Mastodon d'Annabelle du 31/08/2026 (crise de somnambulisme, citant `@apicard1`). `Preuves/annabelle_mastodon_post-somnambulisme_2026-08-31.png`
[^sans-permis]: Post Mastodon d'Annabelle du 14/08/2026 (son frère n'a pas le permis). `Preuves/annabelle_mastodon_post-frere-sans-permis_2026-08-14.png`
[^vol-carburant]: Post Mastodon d'Annabelle du 05/09/2026 et réponse de `@JeanBenoit` du 07/09/2026. `Preuves/annabelle_mastodon_post-vol-carburant-reponse-jeanbenoit_2026-09-05.png`
[^rcp]: RCP de ZOLPIDEM BIOGARAN 10 mg, rubrique 4.4 « Somnambulisme et comportements associés » (ANSM, mis à jour le 28/05/2024), https://base-donnees-publique.medicaments.gouv.fr/medicament/62969974/extrait
[^rcp-sertraline]: RCP de SERTRALINE VIATRIS 50 mg, rubrique 4.8 « Effets indésirables » (ANSM, mis à jour le 27/06/2025), https://base-donnees-publique.medicaments.gouv.fr/medicament/63417060/extrait
[^masto-camille]: https://mastodon.social/@camille_martin_90 (post du 13/08/2026)
[^fb-eclipse]: Post Facebook de Camille du 14/08/2026, Wolxheim, https://www.facebook.com/profile.php?id=61591912180973. `Preuves/camille_facebook_post-eclipse-wolxheim_2026-08-14.png`, `Preuves/camille_facebook_eclipse-voiture-bleue_2026-08-14.jpg`
[^linkedin-camille]: https://www.linkedin.com/in/camille-martin-08016b425/. `Preuves/camille_linkedin_cv-permis-b.jpeg`
[^gh-camille]: https://github.com/Cam-Code-90
[^repo-irc]: https://github.com/Cam-Code-90/irc-ufotopia (historique des commits)
[^script]: https://ufotopia.fr/script.js
[^irc-info]: irc.ufotopia.fr, NickServ INFO et ChanServ INFO (`ell1macipher`, `driftptr`, `Cam_Code_90` créé le 08/09/2026 21:03 UTC) ; `/MOTD`, `/LIST` et `/TOPIC` consultés le 06/12/2026 (message d'accueil seul, aucun sujet de salon)
[^irc-secret]: irc.ufotopia.fr, salon `#secret`, 09/09/2026 23:52 au 10/09/2026 00:29. `Preuves/irc-ufotopia_chat-cam-driftptr_2026-09-09_2-second-canal-aveu-eclipse.png`, `Preuves/irc-ufotopia_chat-cam-driftptr_2026-09-10_3-alias-ell1macipher.png`
[^permis]: Lettre de retrait de permis de Camille MARTIN (lien OneDrive partagé dans `#secret`). `Preuves/camille_onedrive-driftptr_lettre-retrait-permis_2019.jpeg`
[^gh-driftptr]: https://github.com/driftptr (dépôt dev-tools, `sync_paths.py`)
[^cv-charles]: CV DoYouBuzz de Charles Picard. `Preuves/charles_cv-doyoubuzz.png`
[^paste-alain]: https://pastebin.com/PJxJncsZ (lien publié dans les notes Substack d'Alain, https://substack.com/@apicard1/notes). `Preuves/alain-picard_pastebin_stack-outils_PJxJncsZ_2026-08-03.txt`
[^masto-chloe]: https://mastodon.social/@chloepicard/. `Preuves/chloe_mastodon_post-cursus-mode_2026-08-10.png`
[^masto-apicard]: https://mastodon.social/@apicard1
[^site-alain]: Site d'Alain Picard, qui renvoie lui-même vers `@apicard1`, https://app.alainpicard-traduction.workers.dev/. `Preuves/alain-picard_site_page-accueil_2026-12-06.html`
[^keller]: https://mastodon.social/@s_keller, https://bsky.app/profile/san-keller.bsky.social, https://gram.social/sandrine-k
[^insta]: https://www.instagram.com/cam_90/
[^osm]: OpenStreetMap (OSRM), Mundolsheim à Wolxheim : 20,6 km.
[^onion]: `qqugltfnewk5mmetrmjnsugoeh5ycsphly6jrblpg6exkivcesyovgid.onion` (adresse donnée dans `#secret`). Page de 777 octets, en ligne depuis le 08/09/2026 21:54 UTC (en-têtes `Last-Modified` et `ETag`), consultée le 06/12/2026. `Preuves/onion_*`
[^11b]: https://en.wikipedia.org/wiki/11B-X-1371
[^vacances]: Posts Mastodon d'Annabelle du 21/07/2026 (« Bientôt les vacances avec ma famille ») et du 04/08/2026, en réponse à `@apicard1` (« Ces vacances nous ont vraiment fait du bien »), https://mastodon.social/@annabelle_67
[^gps-alain]: Métadonnées de la photo du site d'Alain (https://app.alainpicard-traduction.workers.dev/alain.png) : GPS 40,08013 N / 20,1383 E (Gerhot, Gjirokastër, Albanie), altitude 120 m, 30/07/2026 11:32:45 UTC, iPhone (iOS 26.1). `Preuves/alain-picard_site_photo.png`, `Preuves/alain-picard_site_photo_metadonnees-gps_2026-12-06.txt`
[^post-supprime]: Post Mastodon d'`@apicard1` du 30/07/2026 12:48 UTC, supprimé depuis, récupéré par la Wayback Machine (capture du 30/07/2026 13:39), https://web.archive.org/web/20260730133922/https://mastodon.social/@apicard1/117009002092709312. `Preuves/alain-picard_mastodon_post-supprime-selfie-vacances_2026-07-30.png`
[^osm-albanie]: OpenStreetMap (OSRM), Mundolsheim à Gjirokastër : 1 899 km, environ 24 h de route (aller).
[^faux-comptes]: https://mastodon.social/@tatianapicard, https://mastodon.social/@marymcaly23 (comptes créés le 02/12/2026). `Preuves/marymcaly23_mastodon_photo-citroen-bleue-j-adore-conduire_2026-12-02.jpg`
