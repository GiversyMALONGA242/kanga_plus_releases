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
├── app-release.apk      # Derniere version de production (v1.0)
└── README.md
```

## Workflow de publication

1. Generer l'APK de release (`flutter build apk --release`)
2. Renommer le fichier : `app-release.apk`
3. Pousser sur la branche `main` avec un tag (ex: `v1.0`, `v1.1`)
4. La vitrine detecte automatiquement la nouvelle version

## Telechargement direct

L'onglet "Telechargement" de la vitrine publique pointe vers :

```
https://kangaplus.luceflow.workers.dev/api/download?tag=latest
```

## Informations

- Version actuelle : v1.0 (build correctif : demarrage MaterialApp + splash noir)
- Taille : ~48,9 Mo
- Empreinte SHA-256 : 17DFDD4EF44505CE711ACF484C198C7FB6FAB6C5081EB1DB42C66D05B1502D3B
- Plateforme : Android 13+
- Application : controle parental et protection numerique
