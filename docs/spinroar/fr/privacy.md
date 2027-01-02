---
lang: fr
title: Politique de confidentialité de Spinroar
---

# Politique de confidentialité de Spinroar

[한국어](/spinroar/ko/privacy) · [English](/spinroar/privacy) · [日本語](/spinroar/ja/privacy) · [繁體中文](/spinroar/zh-Hant/privacy) · [Español](/spinroar/es/privacy) · [Português](/spinroar/pt-BR/privacy) · [Deutsch](/spinroar/de/privacy) · **Français**

- Date d’entrée en vigueur : 12 janvier 2027
- Version : 3

Spinroar (ci-après le « Jeu ») traite uniquement les données nécessaires pour jouer. Aucune inscription n’est requise. Nous ne demandons ni adresse e-mail, ni numéro de téléphone, ni localisation, ni contacts. Si vous associez un compte Google ou Apple dans les Réglages, nous recevons l’adresse e-mail, le nom et l’adresse de la photo de profil fournis par Google ou Apple.

## 1. Données traitées et finalités

| Données | Quand | Finalité | Lieu ou destinataire |
|---|---|---|---|
| Identifiant de compte anonyme (généré automatiquement) | Au premier lancement | Distinguer les joueurs et établir les connexions pour les matchs | Supabase (authentification) |
| Informations du compte associé (identifiant de compte, adresse e-mail, nom et adresse de la photo de profil fournis par Google ou Apple) | Lorsque vous associez un compte dans les Réglages (facultatif) | Se connecter avec le compte associé, continuer sur un autre appareil. L’adresse e-mail, le nom et la photo ne sont reçus que s’ils sont fournis | Supabase (authentification) |
| Identifiant public (`#` suivi de 6 caractères, calculé à partir de l’identifiant de compte) | Au premier lancement | Étiquette visible par les autres joueurs | Appareil et adversaires |
| Pseudo, nombre, dates et heures des modifications | Lors du changement de pseudo | Afficher le pseudo sur les écrans de match et de recherche d’adversaire, limiter les modifications | Supabase (données du compte) |
| Recherche d’adversaire : identifiant de compte, identifiant public, pseudo, ligue, puissance de la toupie et fuseau horaire de l’appareil | Pendant la recherche | Trouver un adversaire de la même ligue et d’un fuseau horaire proche | Supabase Realtime et joueurs du même salon d’attente |
| Connexion : adresse IP et adresses réseau candidates (ICE) | À la connexion pour un match | Connexion directe entre appareils (WebRTC) | Adversaire et serveur relais (TURN) |
| Données de jeu (commandes et état de la toupie) | Pendant le match | Affrontement en temps réel | Adversaire (directement ou par relais) |
| Journaux d’accès (adresse IP, date et heure) | À la connexion au serveur | Exploitation et sécurité du service | Journaux des serveurs de Supabase et du fournisseur TURN |
| Progression : pièces de toupie, monnaies virtuelles, coffres, missions et numéros de transaction des achats livrés | En cours de jeu (toutes les 10 secondes et après chaque match) | Sauvegarder la progression et reprendre sur un autre appareil ou après réinstallation | Supabase |
| Journaux d’erreurs : emplacement et description de l’erreur, version de l’application, nom du système d’exploitation de l’appareil et nombre d’occurrences | En cas d’erreur | Corriger les erreurs | Supabase |
| Contrôles des abus : incohérences dans les montants de monnaie virtuelle et les chiffres d’achat | Lorsque les valeurs enregistrées sont invraisemblables | Prévenir les abus | Supabase |
| Historique des achats : produit, numéro de transaction de la boutique, montant et pays | À l’achat | Livrer les produits, éviter les doubles livraisons et traiter les remboursements | Apple / Google, Supabase |
| Statistiques d’utilisation : type de match (1 contre 1, mêlée, match amical), adversaire humain ou non, résultat et abandon, version de l’application, type d’appareil (Android, iOS), langue | En cours de jeu | Analyse de l’utilisation. Elles ne sont pas enregistrées avec votre compte ni votre adresse IP, mais avec le numéro d’installation ci-dessous | Supabase |
| Dates de première utilisation des fonctions principales : premier match, première victoire, premier match amical, premier coffre ouvert, première amélioration, premier achat | À la première utilisation | Analyse de l’utilisation. Seule la date est enregistrée, avec votre compte et le numéro d’installation | Supabase |
| Informations d’installation : numéro d’installation aléatoire, origine de l’installation (informations d’installation de Google Play, liens créés par l’exploitant), informations sur l’appareil (version du système, modèle, langue, fuseau horaire), jours d’ouverture du Jeu | Au premier lancement, puis une fois par jour d’ouverture du Jeu | Analyse de l’origine des installations et des retours. Nous ne lisons pas les identifiants publicitaires (identifiant publicitaire Android, IDFA iOS) | Supabase |
| Données de notification (facultatif) : jeton de notification (l’adresse de l’appareil qui reçoit les notifications), historique d’activation ou de désactivation des actus et des notifications de nuit, langue, fuseau horaire | Lorsque vous acceptez la publicité (actus) dans la fenêtre d’alerte de caisse ou dans Réglages > Alertes | Envoyer les actus et événements, respecter les heures de nuit, vérifier le consentement | Supabase ; Apple et Google, qui transmettent les notifications |

La progression est enregistrée sur le serveur (Supabase). Une copie reste sur l’appareil en cas de coupure. Le Jeu nécessite donc une connexion Internet. Le compte invité existe uniquement sur cet appareil. Si vous supprimez l’application, vous ne pourrez pas reprendre votre progression, même après réinstallation. Si vous associez un compte Google ou Apple dans Réglages > Compte, vous pourrez continuer sur un autre appareil ou après une réinstallation.

### Ce que voit votre adversaire

- Les appareils des joueurs se connectent directement (WebRTC) pour les matchs, sans passer par un serveur. Lors de cette connexion, **votre adresse IP peut être transmise à l’appareil de votre adversaire.** Elle peut indiquer votre zone géographique approximative ou votre fournisseur d’accès.
- Si la connexion directe échoue, les données passent par un serveur relais (TURN). Ce serveur voit l’adresse IP, mais le contenu du match est chiffré pendant la transmission (DTLS).
- Votre adversaire et les autres joueurs du salon d’attente voient votre pseudo et votre identifiant public.
- Les matchs sont calculés sur les appareils des joueurs et suivent le résultat de l’appareil de l’hôte.

## 2. Sous-traitants et transferts à l’étranger

| Destinataire | Mission | Pays | Conservation |
|---|---|---|---|
| Supabase, Inc. | Authentification anonyme, données de compte (pseudo), signaux de recherche d’adversaire (Realtime) et fonctions serveur | République de Corée (région AWS de Séoul). Du personnel aux États-Unis et à Singapour peut y accéder pour le support | Jusqu’à la suppression du compte |
| Cloudflare, Inc. | Relais des données de match en cas d’échec de la connexion directe et STUN | Pays où se trouve le serveur Cloudflare le plus proche de vous (États-Unis, etc.) | Non conservées (uniquement pendant le relais) |
| Apple, Google | Distribution de l’application, paiements et connexion avec le compte associé, transmission des notifications | États-Unis et autres pays | Selon la politique de chaque entreprise |
| Google LLC | Envoi des notifications sur Android (Firebase Cloud Messaging) : Jeton de notification de l’appareil, identifiant d’installation Firebase, titre et contenu de la notification | Pays où Google dispose d’installations (États-Unis, etc.) | Notifications : jusqu’à leur remise (28 jours au maximum). L’identifiant d’installation est supprimé dans les 180 jours après 270 jours sans utilisation ou après une demande de suppression |

Nous ne vendons pas les données. Seules les personnes ayant accepté les actus reçoivent les nouvelles et événements du Jeu (publicité) par notification. Le Jeu lui-même ne contient ni publicité ni SDK publicitaire ou d’analyse d’autres sociétés. Sur Android, les notifications sont transmises avec Google Firebase Cloud Messaging. Les statistiques d’utilisation sont enregistrées uniquement sur le serveur de l’exploitant (Supabase).

## 3. Durées de conservation et suppression

- Compte anonyme et pseudo : jusqu’à la suppression du compte.
- Informations du compte associé : jusqu’à la suppression du compte entier. Les applications de l’exploitant partagent un même compte de connexion.
- Recherche d’adversaire : les données disparaissent dès que vous quittez le salon d’attente (aucun enregistrement).
- Connexion : le Jeu ne conserve pas ces données après le match.
- Progression, journaux d’erreurs et contrôles des abus : jusqu’à la suppression du compte (effacement immédiat à la clôture).
- Journaux d’accès : 3 mois (loi coréenne sur la protection du secret des communications).
- Réclamations ou litiges de consommation : 3 ans (loi coréenne sur le commerce électronique).
- Statistiques d’utilisation, dates de première utilisation et informations d’installation : 13 mois à compter de leur enregistrement. Si vous supprimez votre compte, le lien avec celui-ci est supprimé et seules restent des statistiques qui ne vous identifient pas.
- Données de notification : le jeton est supprimé dès que vous désactivez les actus. L’historique d’activation ou de désactivation est conservé jusqu’à la suppression du compte.
- Paiements : même après la suppression du compte, nous conservons les données sous une forme qui ne permet pas de vous identifier (produit, montant, numéro de transaction de la boutique et pays) pendant 6 ans à compter de l’année suivant le paiement, pour calculer le chiffre d’affaires. Tant que le compte existe, nous gardons une trace des achats livrés afin d’éviter les doubles livraisons.
- Les justificatifs d’achat dont la conservation est obligatoire sont gardés pendant la durée légale (loi sud-coréenne sur le commerce électronique : 5 ans pour les justificatifs de paiement et de fourniture de biens).

## 4. Droits des joueurs

- Vous pouvez modifier votre pseudo dans le Jeu sous Profil > Renommer (une fois par jour après le premier changement).
- Suppression du compte : dans le Jeu, choisissez Réglages > Supprimer le compte > Supprimer le compte Spinroar. Cette action supprime définitivement le compte invité de cet appareil ainsi que toute votre progression, votre pseudo et les journaux d’erreurs et d’abus sur le serveur. Vous perdez aussi vos diamants et pièces restants. Vous pouvez également adresser votre demande au contact ci-dessous. Si vous avez associé un compte, seules vos données Spinroar sont supprimées et le compte de connexion est conservé. Pour supprimer ce compte et vos données dans toutes les applications de l’exploitant, choisissez Réglages > Supprimer le compte > Supprimer le compte entier ou rendez-vous sur https://apps.dee3.me/account/.
- Vous pouvez désactiver les actus à tout moment dans Réglages > Alertes. Les rappels de caisses sont programmés uniquement sur l’appareil et n’envoient rien au serveur.
- Envoyez vos demandes d’accès, de rectification, d’effacement ou de suspension du traitement au contact ci-dessous. Nous les traiterons sans délai.

## 5. Enfants

Nous ne recueillons pas sciemment de données concernant des enfants de moins de 14 ans. Si nous apprenons que nous avons traité des données d’enfants, nous les supprimons.

## 6. Mesures de sécurité

- Nous chiffrons les communications avec le serveur via HTTPS et les matchs entre appareils via DTLS.
- Seul le titulaire du compte peut accéder à ses données sur le serveur.

## 7. Responsable de la protection des données personnelles et coordonnées

- Responsable de la protection des données : Donghyun Kim (dirigeant)
- E-mail : contact@dee3.me
- Téléphone : 050-5070-5030 (République de Corée)
- Opérateur : DDD (502-1 Ho 37, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do, République de Corée (Dang-dong, Daelim Plaza))

Si vous souhaitez signaler une atteinte à la vie privée ou obtenir des conseils à ce sujet, vous pouvez contacter les organismes coréens suivants :

- Centre de signalement des atteintes aux données personnelles (개인정보침해신고센터) : privacy.kisa.or.kr, 118 (depuis la Corée, sans indicatif)
- Comité de médiation des litiges relatifs aux données personnelles (개인정보분쟁조정위원회) : www.kopico.go.kr, 1833-6972
- Division des enquêtes cybernétiques du Parquet suprême (대검찰청 사이버수사과) : www.spo.go.kr, 1301 (depuis la Corée, sans indicatif)
- Bureau de la cybercriminalité de l’Agence nationale de police coréenne (경찰청 사이버수사국) : ecrm.police.go.kr, 182 (depuis la Corée, sans indicatif)

## 8. Historique des modifications

Toute modification de cette politique sera annoncée sur cette page et dans le Jeu 7 jours avant son entrée en vigueur.

| Date | Description |
|---|---|
| 25 décembre 2026 | Première publication |
| 12 janvier 2027 | Ajout du fuseau horaire de l’appareil aux données de recherche d’adversaire |
| 12 janvier 2027 | Ajout des données de notification utilisées pour les actus |

Texte précédent (version 1, en anglais) : https://apps.dee3.me/spinroar/history/privacy/1
