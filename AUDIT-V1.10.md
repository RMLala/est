# École du Saint-Esprit — audit de reprise V1.10 / AppForge V3.1

Date de mise à jour : 6 décembre 2026  
Dépôt : `RMLala/est`  
Branche : `dev/ecole-saint-esprit-v1.10-20261205`  
PR : [#2](https://github.com/RMLala/est/pull/2) — non fusionnée  
Base de travail : `main` — commit `4792db04c68cbd91babd137283bcec6e21109e9f`

## 1. Modifications implémentées dans cette branche

### HTML autonome
- Suppression de l’onglet, de l’écran et des handlers de lecture Bible. Les données bibliques de démonstration associées ont également été retirées du HTML.
- Ajout d’un atelier « Prédication » : thème, passage fourni par l’utilisateur, objectif, public, durée, approche homilétique, génération d’une trame, aperçu et sauvegarde locale ; le plan sauvegardé est aussi ajouté aux notes de sermon.
- Ajout d’un espace « Lexique Strong » : recherche, import JSON/CSV, normalisation des champs, remplacement des doublons par code, export JSON et suppression avec confirmation. Aucun lexique propriétaire n’est inclus artificiellement.
- Ajout dans Android d’un import Strong CSV/JSON avec aperçu, validation des champs et exclusion des codes déjà présents avant insertion dans Room.
- Ajout d’un import DOCX hors ligne : lecture du ZIP DOCX et extraction du XML avec les API natives du navigateur (DOMParser/DecompressionStream), limite de taille décompressée, aperçu modifiable, puis classement local en Bibliothèque et/ou Prédication. Le document n’est pas envoyé à un serveur.
- Correction du faux import PDF/EPUB : le PDF est ouvert avec le lecteur natif du navigateur ; l’EPUB n’est plus présenté comme importé dans un lecteur qui n’en extrait pas le contenu.
- Ajout de la restauration JSON avec validation, confirmation avant remplacement et rechargement.
- Extension de la sauvegarde aux clés locales `es_*`, ajout de la mémorisation du thème.
- Échappement HTML dans le rendu Markdown et dans les listes des nouveaux modules.

### Android
- Version 1.10 et variante API29 conservées.
- Retrait de `fallbackToDestructiveMigration()` : Room ne doit plus effacer silencieusement les données lorsqu’une migration est absente. Une migration future non définie provoquera une erreur explicite à traiter ; aucune migration de schéma n’a été ajoutée ici puisque le schéma n’a pas changé.
- Le profil initial n’annonce plus une synchronisation Google déjà réussie ; les coordonnées et statistiques de démonstration ont été remplacées par un état local neutre dans `StudentProfile` et `AppRepository`, sans badge « vérifié » fictif.
- Les méthodes de synchronisation locale n’affichent plus « synchronisé » sans échange réseau confirmé ; elles indiquent que les données sont enregistrées localement et que le Cloud n’est pas configuré.
- L’écran Profil & Cloud ne simule plus une attente de synchronisation ni un toast de succès Google ; le bouton indique l’état Cloud non configuré et le contrôle d’activation est désactivé tant que la connexion réelle n’existe pas.
- Suppression de l’appel Gemini direct depuis l’APK, de la lecture de `BuildConfig.GEMINI_API_KEY` et du plugin Gradle qui injectait des secrets dans le client. L’assistant utilise un fallback local transparent jusqu’à la mise en service d’un proxy IA authentifié.

## 2. Améliorations recommandées encore à réaliser

| Priorité | Amélioration | Pourquoi |
|---|---|---|
| Bloquante avant IA connectée | Déployer un backend IA avec authentification d’application, limitation de débit, validation de taille, journalisation minimale et secret Gemini uniquement côté serveur. | Le client ne doit jamais contenir de clé fournisseur. Aucun contrat de proxy IA n’est actuellement configuré ou déployé. |
| Bloquante avant Cloud | Implémenter une vraie synchronisation chiffrée et vérifiée, avec conflits, horodatage serveur, restauration et état de transfert réel. | Le statut local ne doit pas être confondu avec une sauvegarde distante. |
| Haute | Étendre le flux DOCX Android vers Prédication et améliorer le mapping structuré. | L’import Android vers Bibliothèque avec aperçu est implémenté ; le classement direct en Prédication reste à ajouter. |
| Haute | Persistance IndexedDB des enregistrements audio HTML. | Les URL Blob enregistrées dans localStorage ne survivent pas à un redémarrage du navigateur. |
| Haute | Tests de restauration, corruption JSON, quota local, documents DOCX complexes et gros volumes Strong. | Les nouveaux parcours doivent être vérifiés sur des fichiers réels et limites réalistes. |
| Haute | Ajouter des migrations Room explicites à chaque évolution future du schéma, avec tests de migration. | La suppression du fallback destructif protège les données mais ne remplace pas les migrations. |
| Moyenne | Améliorer le mapping DOCX : résumé éditable, points clés, illustrations, références, bibliographie et métadonnées. | L’extraction automatique actuelle fournit des propositions heuristiques à valider par l’utilisateur. |
| Moyenne | Ajouter favoris, tags, filtres, pagination et export de fiches pour Bibliothèque/Prédication. | Facilite l’usage quotidien et le travail sur de grands corpus. |

## 3. Limites fonctionnelles à ne pas masquer

- Le lexique Strong HTML est vide tant que l’utilisateur n’a pas importé son fichier de données ; l’application Android conserve son dictionnaire intégré existant. Cela évite de redistribuer une base externe non vérifiée ou soumise à licence.
- Le lecteur EPUB intégré n’est pas encore opérationnel ; l’application ne doit pas prétendre avoir importé le contenu d’un EPUB lorsqu’elle ne sait pas l’extraire.
- L’enregistrement audio HTML utilise encore des URL Blob qui ne sont pas persistantes après fermeture ; une migration vers IndexedDB est recommandée.
- L’import DOCX HTML utilise les API natives de Chrome/Edge récents ; les archives DOCX ZIP64 ou les navigateurs sans DecompressionStream deflate-raw peuvent ne pas être pris en charge.
- L’import Strong Android, comme le HTML, ne distribue pas de corpus externe : il nécessite un fichier CSV/JSON que l’utilisateur est autorisé à importer.
- L’IA connectée est volontairement désactivée côté client jusqu’au déploiement d’un backend sécurisé. Aucun endpoint IA ni schéma de jeton AppForge n’a été fourni/validé dans cette branche.
- La synchronisation Cloud réelle n’est pas disponible ; l’application affiche désormais cet état honnêtement. L’intégration licence/jeton/Cloud AppForge V3 n’est pas encore réalisée : les routes sont connues, mais le contrat des corps de requête/réponse et le déploiement Worker doivent être vérifiés avant d’écrire le client.
- Le contenu extrait d’un document Word est proposé à l’utilisateur, mais la qualité des champs structurés doit être contrôlée avant validation. Le HTML propose Bibliothèque et/ou Prédication ; Android enregistre actuellement la fiche dans Bibliothèque uniquement. Le HTML propose Bibliothèque et/ou Prédication ; Android enregistre actuellement la fiche dans Bibliothèque.

## 4. Mode individuel — mise à jour AppForge V3.1

### Comportement produit retenu
- Mode individuel par défaut : un espace personnel sur un seul appareil, sans compte métier, organisation partagée, invitation ni RBAC multi-utilisateur.
- Offline-first : les données métier restent stockées localement et les fonctions locales ne dépendent pas de la disponibilité du Worker.
- Cloud facultatif : aucune synchronisation distante ne doit être annoncée tant que le contrôle serveur, le jeton Cloud et le transfert n'ont pas réellement réussi.
- La sauvegarde/export utilisateur reste distincte de la synchronisation AppForge Cloud.
- L'écran Profil affiche désormais une carte « Mode individuel » et précise explicitement que le contrôle de licence serveur et le Cloud V3 ne sont pas encore connectés. Le statut ne prétend donc pas que l'application est certifiée V3 runtime.

### Écart technique bloquant avant activation V3
Le contrat public du Worker (corps des requêtes, champs de réponse, signature/validation des réponses, format du jeton, erreurs et mécanisme d'identification d'installation) n'est pas disponible dans le dépôt et l'endpoint `/v1/config` n'a pas pu être consulté depuis l'environnement de vérification. Les routes seules ne suffisent pas à écrire un client sûr. L'intégration réseau n'est donc pas inventée : il faut récupérer le contrat Worker officiel ou un exemple réel de requêtes/réponses avant d'implémenter l'activation, le contrôle périodique et le Cloud.

### Référence normative
Le standard `APPFORGE-STANDARD-V3.md` est maintenant en révision V3.1 : l'essai standard est de 7 jours (168 heures), et non 72 heures. La durée et l'expiration doivent être décidées côté serveur ; le client ne doit jamais prolonger ou simuler une licence.

## 5. Conformité AppForge V3.1 — écarts restants

Le standard transversal AppForge V3.1 s’applique aussi à cette application. Les éléments suivants ne sont pas encore livrés et ne doivent pas être considérés comme acquis :

- Activation et contrôle de licence via le Worker central, y compris vérification `POST /v1/status` au lancement, au retour au premier plan et après reconnexion.
- Émission/renouvellement du jeton Cloud lié à la licence et à l’installation, puis synchronisation Cloudflare D1 réelle avec gestion de révision/conflits, quotas, révocation et reprise réseau.
- Le Worker retenu est `https://appforge-license-api.lalainaadclick.workers.dev`. Le standard donne les routes, mais le schéma complet des requêtes/réponses, la validation du jeton et l'identification de l'installation ne sont pas présents dans le dépôt. Il faut confirmer le contrat officiel avant d’écrire une intégration client non spéculative.
- PIN obligatoire, biométrie prioritaire et stockage sécurisé des secrets côté Android.
- Page « À propos & Support » conforme : identité AppForge Studio, Made in Madagascar, support, édition, version, état réel de licence/cloud, FAQ, diagnostic avec consentement, confidentialité et CGU.
- Sauvegarde/restauration locale et partage natif Android vers Google Drive, avec confirmation, intégrité et chiffrement facultatif. Drive ne doit pas être présenté comme une synchronisation automatique.
- Tests d’intégration licence, jeton, appareil non autorisé, révocation, isolation des données, hors ligne et reprise réseau.

Le premier appel au workflow réutilisable externe a échoué sans job. Il a été remplacé par un contrôle statique local aligné sur `APPFORGE-STANDARD-V3.md`. Le run `47615845840` a réussi : 50 fichiers scannés, zéro secret bloquant, deux alertes consultatives dues aux motifs de recherche présents dans le fichier de contrôle lui-même. Le rapport JSON est disponible dans l’artefact `appforge-v3-static-audit`. `runtime_verified` reste `false` : ce contrôle ne certifie pas les parcours runtime.

## 5. Vérifications et preuves

| Contrôle | État |
|---|---|
| HTML : présence des nouveaux modules et suppression de la Bible | Marqueurs vérifiés ; `node --check` sur l’artefact HTML réussi ; test navigateur interactif restant |
| JavaScript : validation syntaxique après les derniers changements | `node --check` sur l’artefact HTML réussi ; job HTML GitHub Actions réussi sur le commit applicatif contrôlé |
| APK Release API29 signé | Build API29 Release réussi sur le dernier commit `80b6aef7` dans le run `47616399069`; secrets de signature présents et étape `Build API29 Release` réussie. Installation physique et vérification indépendante de la signature non réalisées. |
| Migration Room | Fallback destructif retiré ; tests de migration à exécuter |
| IA | Appel client direct supprimé ; proxy distant non déployé |
| Cloud | Faux statut de synchronisation supprimé ; vrai transfert non implémenté |
| Installation Android API29 réelle | Non testée sur appareil |
| Signature APK téléchargée et vérifiée indépendamment | Non vérifiée |

## 6. Historique de livraison antérieur

Le run GitHub Actions `47560636324` a produit avant les derniers changements :
- HTML autonome : artefact `ecole-saint-esprit-html-standalone`, SHA-256 `245b3b7a9d27c8c7bf0629f2c0087441fa811c749924f62ea5052f3809957adb`.
- APK Android Release API29 : artefact `ecole-saint-esprit-android-api29-release`, SHA-256 `ef12f71cdd420f92b8f8c9a83ad858be0c2a8aa640ee4577e89b395bd1424779`.

Ces artefacts sont antérieurs aux changements fonctionnels et de sécurité décrits ci-dessus ; ils ne doivent pas être considérés comme la livraison finale V1.10.

## 7. Conclusion

La branche contient désormais un lot fonctionnel HTML significatif et plusieurs corrections de sécurité/intégrité Android. Les jobs CI HTML et Android API29 Release sont réussis sur le dernier commit. La V1.10 ne doit toutefois pas être déclarée entièrement terminée avant les tests interactifs HTML, l’installation Android API29 réelle, la vérification indépendante de la signature, et la livraison des fonctions AppForge V3 runtime. Le backend IA, la synchronisation Cloud réelle et les tests appareil restent des dépendances explicitement ouvertes.


## 8. Dernière évolution du mode individuel et livraison CI

- Commit vérifié : `c6a935e25d360c1b5738d566c997dbcac70a0b77`.
- Écran Profil : carte « Mode individuel » (local, Offline-First) et avertissement explicite : licence serveur et Cloud V3 en attente du contrat Worker officiel.
- Workflow `50117593237` : HTML autonome et Android Release API29 terminés avec succès sur ce commit.
- Artefact APK : `ecole-saint-esprit-android-api29-release`, SHA-256 `80d228e355e5dcba1259abcd6fb1234fd528970cf5730fc01cb04f588b64fe04`.
- Artefact HTML : `ecole-saint-esprit-html-standalone`, SHA-256 `7ff3c0978f768cdd84e2226b8209a172c2a3329db61494b74d38a44076fb46c5`.
- Le build CI réussi ne prouve ni l'installation sur un appareil, ni la vérification indépendante de la signature, ni le fonctionnement du Worker.
- Défaut HTML restant confirmé à corriger : les enregistrements audio utilisent des Blob URL stockées dans localStorage ; ces URL ne sont pas persistantes après rechargement. Il faut stocker les Blob dans IndexedDB et les intégrer aux sauvegardes/restaurations.
- La PR #2 reste ouverte et en brouillon ; aucune fusion. La branche `main` n'a pas été modifiée.
