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
├── app-release.apk      # Derniere version de production (v1.1.0)
├── update.json          # Manifeste de version lu par l'application (auto-mise a jour)
└── README.md
```

## Manifeste update.json

L'application installee verifie automatiquement `update.json` au demarrage (puis toutes les 48 h) :

```json
{
  "version": "1.1.0",
  "version_code": 2,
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

- Version actuelle : v1.1.0 (animation d'entree logo KANGA+, detection automatique des applications installees, verification des mises a jour)
- Taille : ~49,6 Mo (51 992 619 octets)
- Empreinte SHA-256 : 77393FFEC11CB37C1D51D0CF1523241654073A66C08367F3866DE803258C6E55
- Plateforme : Android 13+ (minSdk 24, targetSdk 36)
- Application : controle parental et protection numerique
