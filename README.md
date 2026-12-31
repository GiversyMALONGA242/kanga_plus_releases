# Depot de Releases APK - KANGA+

Ce depot est dedie exclusivement aux fichiers APK de release de KANGA+.

## Integration avec la vitrine web

La page vitrine (`kangaplus.pages.dev`) pointe vers ce depot via l'endpoint Worker :

```
GET https://kangaplus.luceflow.workers.dev/api/download?tag=latest
```

Le Worker interroge ce depot et redirige (302) vers le fichier `.apk` le plus recent.

## Fichiers

```
kanga_plus_releases/
├── app-release.apk      # Derniere version de production (v1.2.5)
├── update.json          # Manifeste de version lu par l'application (auto-mise a jour)
└── README.md
```

## Manifeste update.json

L'application installee verifie automatiquement `update.json` au demarrage (puis toutes les 48 h) :

```json
{
  "version": "1.2.5",
  "version_code": 5,
  "download_url": "https://kangaplus.luceflow.workers.dev/api/download?tag=latest"
}
```

Si `version` est superieure a la version installee, l'application propose la mise a jour
et ouvre le lien de telechargement de l'APK.

## Workflow de publication

1. Incrementer `version` dans `pubspec.yaml` (ex: `1.2.5+5`)
2. Generer l'APK de release (`flutter build apk --release`)
3. Renommer le fichier : `app-release.apk` et le pousser a la racine de `main`
4. Mettre a jour `update.json` (version, version_code) et le pousser dans le meme commit
5. La vitrine et les applications detectent automatiquement la nouvelle version

## Telechargement direct

L'onglet "Telechargement" de la vitrine publique pointe vers :

```
https://kangaplus.luceflow.workers.dev/api/download?tag=latest
```

## Informations

- Version actuelle : v1.2.5 (minSdk 26, onboarding conditionnel, rules PIN/password)
- Taille : ~49,6 Mo
- Empreinte SHA-256 : D44A63D9BFE4A200823D38F24D7C38386BFD687D537D9EC63349F774BBE11DFF
- Plateforme : Android 8.0+ (minSdk 26, targetSdk 36)
- Application : controle parental et protection numerique
