# Google Play Console
1. (réactiver les lignes demandant les permissions dans `TutorialPage.vue`) si ça a été désactivé
2. Exécuter `ionic cap build android` à la racine, ce qui va lancer Android Studio (sinon, le lancer manuellement)
3. Récupérer les clefs  JKS dans le Google Docs dédié.
4. Aller dans `build.gradle (Module :app)` et augmenter `versionCode` de 1, augmenter aussi `versionName` si besoin
5. Build > Generate Signed Bundle / APK > Android App Bundle > Utiliser les clefs et mots de passe du Google Docs.
6. Déposer le fichier AAB sur le Google Play Store (en test interne ou en produciton selon le type de MàJ).

⚠️ Si l'on veut juste tester la version actuelle sur son propre téléphone (et pas faire de release), ne pas augmenter le
`versionCode` et générer un APK (pas un bundle). N'importe quel Android peut alors installer depuis cet APK.

# Apple Connect Store
1. (réactiver les lignes demandant les permissions dans `TutorialPage.vue`) si ça a été désactivé
2. Exécuter `ionic cap build android` à la racine, ce qui va lancer Xcode
3. Dans General > Identity , augmenter la version et le build
4. Dans Product , cliquer sur Archive 
5. Distribute App