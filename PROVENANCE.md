# GRDB.swift — variante SQLCipher

Instantané de [GRDB.swift](https://github.com/groue/GRDB.swift) publié tel quel, à une seule
différence près : la variante **SQLCipher** est activée dans `Package.swift`, afin que SwiftPM
puisse consommer GRDB avec le chiffrement de base de données.

| | |
|---|---|
| **Amont** | https://github.com/groue/GRDB.swift |
| **Version reprise** | **v7.11.1** |
| **Commit amont exact** | `b83108d10f42680d78f23fe4d4d80fc88dab3212` |
| **Licence** | MIT — celle de l'amont, inchangée (voir `LICENSE`) |

## Pourquoi ce dépôt existe

L'amont fournit déjà tout le nécessaire au chiffrement, mais laisse le câblage SQLCipher en
commentaires dans son `Package.swift` : tel quel, SwiftPM lie le SQLite du système, qui ne sait
pas chiffrer. Activer SQLCipher impose donc de modifier `Package.swift`, ce qui impose un dépôt
distinct.

## Ce qui a été modifié

**Uniquement `Package.swift`**, en appliquant les instructions `GRDB+SQLCipher` que l'amont
laisse en commentaires :

1. `SQLCipher.swift` ajouté en dépendance ; `SQLITE_HAS_CODEC` défini en `cSettings` **et**
   `swiftSettings` ; drapeau `SQLCipher` défini ;
2. bibliothèque et cible **`GRDBSQLite` supprimées** (elles lient le SQLite du système, qui ne
   sait pas chiffrer) ;
3. cible **`GRDBSQLCipher` activée** ;
4. la cible `GRDB` dépend désormais de `SQLCipher` + `GRDBSQLCipher`.

**Aucune ligne du code source de GRDB n'est touchée.** Les sources gèrent déjà le cas par
compilation conditionnelle (`#elseif SQLCipher → import SQLCipher`).

## Écarts assumés par rapport à l'amont

- **Pas d'historique git.** Ce dépôt est rempli par instantané et part d'un commit unique ; il
  n'est pas un fork GitHub de l'amont.
- **`.github/` retiré.** Aucune CI n'est attendue ici : ce dépôt n'est qu'une source de
  dépendance.

## Mettre à jour vers une version amont plus récente

1. `git archive <tag> | tar -x -C <dossier>` depuis un clone de l'amont ;
2. réappliquer les 4 modifications de `Package.swift` ci-dessus ;
3. commiter, pousser, puis **épingler la nouvelle révision** côté consommateur.

## Consommation

À consommer par **révision épinglée**, jamais par `from:` — une dépendance de chiffrement ne
doit pas bouger sans décision explicite.

```swift
.package(
    url: "https://github.com/Kizotis/GRDB.swift.git",
    revision: "<révision épinglée>"
),
```
