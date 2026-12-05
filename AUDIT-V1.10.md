# École du Saint-Esprit — audit de reprise V1.10

Date de reprise : 5 décembre 2026  
Dépôt : `RMLala/est`  
Branche de travail : `dev/ecole-saint-esprit-v1.10-20261205`  
Base auditée : `main` — commit `4792db04c68cbd91babd137283bcec6e21109e9f`

## 1. État constaté dans GitHub

- Le dépôt contient un HTML autonome `standalone_app.html` (109 224 caractères, 2 249 lignes).
- Le dépôt contient une application Android Kotlin/Jetpack Compose avec Room, écrans Bible, notes de sermon, journal de prière, bibliothèque théologique, assistant Gemini, recherche, plans de lecture, déclarations de foi et profil/synchronisation.
- La configuration Android indiquait `versionName=1.0`, `versionCode=1`, `minSdk=24`.
- Le workflow existant ne construisait qu'un APK Debug ; aucun APK Release API29 signé n'était produit.
- Le HTML actuel conserve une navigation et une section Bible multi-versions. Il ne contient pas de section dédiée au lexique Strong ni de section autonome « Prédication » ; les données locales utilisent les clés `es_sermons`, `es_journal`, `es_prayers`, `es_custom_plans`, `es_completed_days` et `es_teaching_media`.
- Le HTML expose une sauvegarde JSON, mais le contrôle de restauration/import n'a pas été identifié lors de cette première lecture.
- La recherche de code GitHub pour les termes `1.10`, `import Word` et `docx` n'a pas retrouvé de source V1.10 ni d'import Word dans le dépôt. L'écran Android Bibliothèque ouvre des documents PDF/EPUB ; aucun parcours DOCX n'a été trouvé.

## 2. Exigences utilisateur déjà établies à préserver

- Retirer les Bibles du HTML ; l'utilisateur les importera manuellement plus tard.
- Conserver le lexique Strong.
- Permettre l'import de documents Word français pour alimenter les fiches existantes de la Bibliothèque et de la section Prédication, avec aperçu avant création.
- Générer automatiquement un plan de prédication dans la section Prédication.
- Préserver l'utilisation locale hors ligne ; l'IA connectée doit passer par un backend sécurisé, jamais par une clé Gemini intégrée au HTML, à l'APK ou au dépôt.
- Ne pas présenter une vérification statique ou un build comme une validation fonctionnelle complète.

## 3. Anomalies et risques techniques identifiés

| Priorité | Constat | Conséquence / action requise |
|---|---|---|
| Bloquant sécurité | `GeminiAssistantService.kt` lit `BuildConfig.GEMINI_API_KEY` et appelle directement Google depuis l'application cliente. | Une clé embarquée dans un APK est extractible. Remplacer par un backend authentifié et ne pas distribuer de clé client. |
| Bloquant intégrité | `AppDatabase.kt` utilise `fallbackToDestructiveMigration()`. | Une évolution de schéma non migrée peut supprimer les données Room locales. Prévoir migrations explicites et sauvegarde avant évolution. |
| Bloquant sincérité synchronisation | `MainViewModel.triggerAutoSync()` met le profil à « synchronisé » sans transfert réseau constaté. | Le statut cloud/Google ne doit pas être simulé ; implémenter le vrai flux ou afficher clairement « local uniquement ». |
| Fonctionnel | Le HTML de GitHub contient toujours la Bible, contrairement à la demande de retrait. | Aligner la version HTML sur le cahier des charges avant d'annoncer V1.10. |
| Fonctionnel | Aucun import Word/DOCX n'a été trouvé dans le HTML ou l'écran Android Bibliothèque ; aucun onglet autonome « Prédication » ni lexique Strong n'existe dans le HTML actuel. | Ajouter les modules manquants, extraire le contenu DOCX, afficher un aperçu, puis mapper vers Bibliothèque/Prédication ; intégrer le lexique Strong sans inventer de données bibliques. |
| Livraison | Le workflow initial ne génère pas de Release API29 signé. | Ajouter une chaîne de build Release API29 avec secrets de signature côté GitHub. |

## 4. Portée de ce premier lot technique

- Paramétrage de version Android 1.10.
- Ajout de la variante Android API29.
- Vérification explicite des secrets de signature avant le packaging Release.
- Workflow GitHub pour publier l'HTML autonome et compiler l'APK Release API29.
- Conservation de `main` intacte ; modifications isolées dans une branche et soumises à PR.

## 5. Ce qui reste à réaliser avant validation V1.10

1. Reprendre le HTML selon les exigences fonctionnelles (suppression Bible, lexique Strong, import Word et génération de plan de prédication).
2. Corriger les risques de perte de données Room et de synchronisation simulée.
3. Remplacer l'appel Gemini direct par un backend sécurisé conforme au contrat réel disponible.
4. Vérifier les formulaires, recherches, sauvegardes/restaurations, audio, lecteur et navigation sur navigateur.
5. Exécuter les tests Android, contrôler la signature de l'APK, vérifier l'installation sur API29 et tester les parcours réels.
6. Vérifier les droits/licences/Cloud AppForge côté serveur ; le workflow statique V3 ne suffit pas à certifier ces parcours.

## 6. Limites de preuve

À ce stade, le code et les workflows GitHub ont été inspectés. Aucun test manuel sur appareil Android, aucun test navigateur interactif, aucune activation de licence réelle et aucun échange Cloud authentifié ne sont déclarés comme effectués.
