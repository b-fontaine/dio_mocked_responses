# Audit Complet - dio_mocked_responses

**Date :** 2026-03-04
**Version auditee :** 1.6.5+1
**Licence :** MIT

---

## 1. Vue d'ensemble du projet

`dio_mocked_responses` est un package Flutter/Dart qui fournit un intercepteur Dio pour simuler des reponses HTTP a partir de fichiers JSON. Il est destine aux tests, permettant d'isoler les fonctionnalites applicatives sans dependance a des services externes.

**Fonctionnalites principales :**
- Interception et mock de requetes HTTP (GET, POST, etc.)
- Systeme de personas (simulation de roles/utilisateurs)
- Systeme de contextes (etats applicatifs)
- Templates dynamiques avec expressions
- Historique des requetes interceptees

---

## 2. Architecture et structure du code

### 2.1 Fichiers source de la librairie (3 fichiers)

| Fichier | Lignes | Role |
|---------|--------|------|
| `lib/dio_mocked_responses.dart` | 332 | Intercepteur principal (`MockInterceptor`) |
| `lib/mock_configuration.dart` | 100 | Configuration statique (persona, contexte, historique) |
| `lib/history_item.dart` | 18 | Modele de donnees pour l'historique |

**Constat :** La librairie est legere et bien decoupee en 3 fichiers avec des responsabilites claires. Cependant, `dio_mocked_responses.dart` contient a la fois la logique d'interception et la logique de templating, ce qui pourrait etre separe.

### 2.2 Application exemple

Le dossier `example/` contient une application Flutter complete avec :
- Architecture Clean (core/data/domain/ui)
- Injection de dependances (get_it + injectable)
- Routing (go_router)
- Tests BDD (Gherkin) et tests unitaires
- Integration Keycloak + API

---

## 3. Problemes identifies

### 3.1 Bugs et problemes de code

#### CRITIQUE - `onRequest` est `async void` (ligne 115-118 de `dio_mocked_responses.dart`)
```dart
@override
void onRequest(
  RequestOptions options,
  RequestInterceptorHandler handler,
) async {
```
La methode `onRequest` est declaree `void` mais utilise `async`. Cela signifie que les erreurs non capturees dans cette methode seront perdues silencieusement. Bien que fonctionnel dans le cas present (car tout est synchrone en realite), cela constitue un pattern dangereux. La methode devrait soit etre entierement synchrone, soit gerer explicitement les futures.

#### MOYEN - Pas de gestion de `null` pour `json[options.method]` (ligne 158)
```dart
final Map<String, dynamic> route = json[options.method];
```
Si la methode HTTP n'existe pas dans le fichier JSON, cela leve une `TypeError` au lieu du `DioException` prevu. Le check `route.isEmpty` a la ligne 160 ne sera jamais atteint en cas de `null`.

#### MOYEN - Etat statique mutable partage (`MockConfiguration`)
Toute la configuration (persona, contexte, historique) utilise des variables `static`. Cela signifie que :
- Deux instances de `MockInterceptor` partagent le meme etat
- Les tests peuvent avoir des effets de bord entre eux si `clearPersona()`/`clearContext()`/`clearHistory()` ne sont pas appeles dans `setUp`
- Pas de support pour l'utilisation concurrente

#### MINEUR - `ignore_for_file` mal formate (ligne 3)
```dart
//ignore_for_file:  prefer_interpolation_to_compose_strings,unnecessary_string_escapes
```
Il manque un espace apres `//` : devrait etre `// ignore_for_file:`.

#### MINEUR - Methode `getfilePath` ne suit pas le camelCase (ligne 61 de `mock_configuration.dart`)
Le nom devrait etre `getFilePath` (F majuscule) selon les conventions Dart.

### 3.2 Problemes de tests

#### MOYEN - Couverture de tests insuffisante
Les tests ne couvrent que :
- Chargement basique de fichiers
- Query parameters
- Personas
- Contextes
- Historique

**Cas non testes :**
- Templates dynamiques (`template`, `templates`, `vars`)
- FormData dans les requetes
- Status codes differents de 200 (rejection avec DioException)
- Fichier JSON malformate (branche `catch`)
- Route vide dans le fichier JSON
- Requetes POST/PUT/DELETE/PATCH
- `data` sans `template` (branche simple resolve)
- Templates multiples (`templates` map)
- Remplacement de variables (`_replaceVarObjs`)

#### MINEUR - Groupe de tests mal nomme
Le groupe "Without Persona" (ligne 97) teste en realite l'utilisation *avec* une persona (`setPersona('user')`).

### 3.3 Problemes de CI/CD

#### CRITIQUE - Le pipeline CI ne publie pas reellement
Le workflow `publish.yaml` ne contient pas l'etape finale `dart pub publish`. Il s'arrete a `dart pub publish --dry-run` et un scan SonarQube.

#### MOYEN - Actions GitHub obsoletes
- `actions/checkout@v3` -> la v4 est disponible
- `subosito/flutter-action@v2` -> la v2 peut ne pas supporter Flutter 3.38
- `actions/cache@v2` -> la v3/v4 est disponible

#### MOYEN - Pas de workflow de tests
Il n'y a pas de workflow CI pour executer les tests automatiquement sur les PRs. Seul le workflow de publication existe.

### 3.4 Problemes de dependencies

#### MOYEN - Dependance forkee `template_expressions_4`
Le package depend de `template_expressions_4: ^4.0.0+2`, un fork de `template_expressions`. Cela pose des risques de maintenance a long terme si le fork n'est plus maintenu.

#### MINEUR - `meta: ^1.17.0` est declare mais inutilise
Le package `meta` est dans les dependencies mais n'est importe dans aucun fichier source.

#### INFO - L'exemple a enormement de dependencies
L'application exemple contient ~40 dependencies dont beaucoup ne semblent pas directement liees a la demonstration du package (youtube_player, file_picker, fl_chart, etc.). Cela alourdit l'exemple et le rend plus difficile a maintenir.

### 3.5 Problemes de documentation

#### MINEUR - CHANGELOG duplique
La version `1.6.1` apparait deux fois dans le CHANGELOG avec des contenus differents.

#### MINEUR - Copyright inconsistant
- `LICENSE` : Copyright (c) 2023 yongxin-tech
- `README.md` : Copyright (c) 2025 Listo Paye + Copyright (c) 2023 Yong-Xin Technology Ltd.

Les deux devraient etre alignes.

#### MINEUR - Lien pub.dev dans le README
Le badge CI pointe vers `Listo-Paye/dio_mocked_responses` mais le repo est maintenant `b-fontaine/dio_mocked_responses`.

### 3.6 Problemes de configuration

#### MINEUR - SonarQube configure pour l'ancienne organisation
`sonar-project.properties` reference `sonar.organization=listo-paye` et `sonar.projectKey=Listo-Paye_dio_mocked_responses`.

#### MINEUR - Pas de `pubspec.lock` commite (voulu)
C'est conforme aux bonnes pratiques pour les packages Dart (exclu via `.gitignore`).

---

## 4. Recommandations par priorite

### Priorite haute
1. **Corriger le null-check sur `json[options.method]`** - Ajouter une verification `null` avant d'utiliser la route
2. **Ajouter un workflow CI de tests** - Creer un workflow qui execute `flutter test` sur chaque PR
3. **Completer le workflow de publication** - Ajouter l'etape `dart pub publish` ou la supprimer s'il n'est plus utilise
4. **Augmenter la couverture de tests** - En particulier les templates, les status codes non-200, et les cas d'erreur

### Priorite moyenne
5. **Considerer la suppression de l'etat statique** - Passer la configuration en parametres d'instance ou utiliser un pattern scope
6. **Mettre a jour les actions GitHub** - Passer aux versions v4 des actions
7. **Evaluer le fork `template_expressions_4`** - Determiner si un retour au package original est possible

### Priorite basse
8. **Corriger les nommages** (`getfilePath` -> `getFilePath`)
9. **Nettoyer les dependencies inutilisees** (`meta`)
10. **Aligner les copyrights** dans LICENSE et README
11. **Corriger le CHANGELOG** (version 1.6.1 dupliquee)
12. **Simplifier l'application exemple** - Reduire les dependencies au strict necessaire

---

## 5. Points positifs

- Code bien documente avec des commentaires DartDoc
- Architecture propre et legere pour un package de cette taille
- README complet avec exemples d'utilisation
- CONTRIBUTING.md detaille avec des bonnes pratiques (TDD, BDD, SOLID)
- Application exemple avec architecture Clean et tests BDD
- Licence MIT claire
- `.gitignore` bien configure

---

## 6. Metriques

| Metrique | Valeur |
|----------|--------|
| Fichiers source (lib) | 3 |
| Lignes de code (lib) | ~450 |
| Fichiers de test | 1 |
| Tests unitaires | 10 |
| Dependencies runtime | 3 (dio, template_expressions_4, meta) |
| Dependencies dev | 2 (flutter_test, flutter_lints) |
| Workflows CI | 1 (publication uniquement) |
| Couverture estimee | ~40-50% |
