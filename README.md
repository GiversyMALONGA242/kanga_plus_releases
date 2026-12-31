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
├── app-release.apk      # Derniere version de production (v1.1.1)
├── update.json          # Manifeste de version lu par l'application (auto-mise a jour)
└── README.md
```

## Manifeste update.json

L'application installee verifie automatiquement `update.json` au demarrage (puis toutes les 48 h) :

```json
{
  "version": "1.1.1",
  "version_code": 3,
  "download_url": "https://kangaplus.luceflow.workers.dev/api/download?tag=latest"
}
```

Si `version` est superieure a la version installee, l'application propose la mise a jour
et ouvre le lien de telechargement de l'APK.

## Workflow de publication

1. Incrementer `version` dans `pubspec.yaml` (ex: `1.2.0+3`)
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

- Version actuelle : v1.1.1 (correction ANR au demarrage, applications chargees en arriere-plan, recherche d'application dans l'onglet Apps)
- Taille : ~49,6 Mo (51 992 699 octets)
- Empreinte SHA-256 : F8062ADB7B7C869A075629B1223D844BF9E9CE000F286B958CCC07866A6FB57E
- Plateforme : Android 13+ (minSdk 24, targetSdk 36)
- Application : controle parental et protection numerique
