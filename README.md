# mobsf-android-security-audit
Audit de sécurité mobile d'une application Android vulnérable (InsecureBankv2) via analyse statique/dynamique avec MobSF


## Contexte

Ce projet a été réalisé dans le cadre d'un TP du cours *Sécurité Web et
Mobile* (Master 1 Sécurité Informatique, IFRI). Il documente une analyse
de sécurité statique de l'application Android volontairement vulnérable
**InsecureBankv2**, réalisée avec **MobSF (Mobile Security Framework)**.

## Méthodologie

L'APK d'InsecureBankv2 a été scanné avec MobSF. Une fois le scan terminé,
la fonctionnalité **View Source** de MobSF a été utilisée pour consulter le
code Java décompilé de l'application, fichier par fichier, à la recherche
de mauvaises pratiques de sécurité dans le code source.

## Vulnérabilité identifiée

**Exposition des identifiants utilisateur dans les logs système**

En examinant `DoLogin.java`, la classe qui gère l'authentification des
utilisateurs, le code suivant a été repéré :

```java
if (DoLogin.this.result.indexOf("Correct Credentials") != -1) {
    Log.d("Successful Login:", ", account=" + DoLogin.this.username + ":" + DoLogin.this.password);
    saveCreds(DoLogin.this.username, DoLogin.this.password);
    ...
}
```

À chaque connexion réussie, l'application écrit le nom d'utilisateur et
le mot de passe en clair dans les logs Android via `Log.d()`. Sur un
appareil non rooté (c'est-à-dire sans accès administrateur au
système), ces logs restent accessibles à toute application
disposant de la permission `READ_LOGS`, et sont directement lisibles via
`adb logcat` sur un appareil connecté en USB avec le débogage activé constituant un
vecteur d'attaque simple pour un attaquant ayant un accès physique ou une
app malveillante installée sur le téléphone.

**Observation complémentaire:stockage des identifiants**

La méthode `saveCreds()` enregistre également les identifiants dans les
`SharedPreferences` : le mot de passe est chiffré via `CryptoClass.aesEncryptedString()`,
mais le nom d'utilisateur n'est protégé que par un encodage **Base64**, qui
n'est pas un mécanisme de chiffrement et peut être décodé instantanément.

## Impact

Un attaquant capable de lire les logs de l'appareil (application
malveillante avec permission `READ_LOGS`, accès physique avec débogage USB
activé, ou appareil rooté) peut récupérer les identifiants de connexion en
clair, sans avoir besoin de contourner un quelconque mécanisme de
chiffrement.

## Recommandations

- Supprimer tout appel à `Log.d()` ou `Log.i()` contenant des données
  sensibles (identifiants, tokens, mots de passe), y compris en phase de
  développement.
- Utiliser un mécanisme de chiffrement réel (et non un simple encodage
  Base64) pour l'ensemble des données sensibles stockées localement, y
  compris le nom d'utilisateur.
- Désactiver les logs de debug dans les builds de production via
  ProGuard/R8 ou des vérifications de build type.

## Captures d'écran

| # | Description |
|---|---|
| `01-mobsf-view-source-dologin-imports.png` | Arborescence du code source décompilé, fichier `DoLogin.java` sélectionné |
| `02-mobsf-dologin-authentication-code.png` | Déclaration des champs et méthode `onCreate` de la classe `DoLogin` |
| `03-mobsf-dologin-log-credentials-exposure.png` | Preuve de l'exposition des identifiants via `Log.d()` |
| `04-mobsf-dologin-savecred-menu-methods.png` | Méthode `saveCreds()` et gestion du stockage local |

## Outils utilisés

- [MobSF (Mobile Security Framework)](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- APK cible : [InsecureBankv2](https://github.com/dineshshetty/Android-InsecureBankv2)

## Ce que ce projet démontre

Une méthodologie d'analyse statique de code Android décompilé, la capacité
à repérer une vulnérabilité réelle dans du code source, à en évaluer
l'impact concret, et à formuler des recommandations de correction
exploitables.