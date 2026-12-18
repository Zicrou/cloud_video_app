# CI Flutter

Le workflow `.github/workflows/ci.yml` tourne sur les pull requests et les push vers `main`. Il analyse le code Dart et construit un APK Android release. L’APK est téléchargeable dans les artefacts de l’exécution GitHub Actions pendant 14 jours.

Il n’y a pas de secret à configurer pour cette étape. La publication sur Google Play ou l’installation automatique sur un téléphone demandera une clé de signature Android et les identifiants du compte de publication; cette étape n’est pas activée ici.
