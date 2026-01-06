# TP-28 : SonarQube Local - Analyse de Qualité de Code

## 📋 Description

Ce projet démontre l'utilisation de **SonarQube** en local pour l'analyse de qualité de code d'un projet Java Maven.

## 🚀 Installation de SonarQube

### Avec Docker

```bash
docker run -d --name sonarqube \
  -p 9000:9000 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:latest
```

### Accès

- URL: http://localhost:9000
- Login: admin / admin

## 🧪 Lancer l'Analyse

```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=mon-projet \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=votre-token
```

## 📊 Comprendre les Résultats

### Quality Gate

| Statut | Description |
|--------|-------------|
| ✅ Passed | Le code respecte les critères |
| ❌ Failed | Le code ne respecte pas les critères |

### Métriques Clés

| Métrique | Description |
|----------|-------------|
| Bugs | Erreurs potentielles |
| Vulnerabilities | Failles de sécurité |
| Code Smells | Mauvaises pratiques |
| Coverage | Couverture de tests |
| Duplications | Code dupliqué |

### Sévérités

| Niveau | Description |
|--------|-------------|
| 🔴 Blocker | Doit être corrigé immédiatement |
| 🟠 Critical | Problème grave |
| 🟡 Major | Problème significatif |
| 🔵 Minor | Problème mineur |

## ✨ Bonnes Pratiques

- ✅ Analyser le code à chaque commit
- ✅ Corriger les issues critiques en priorité
- ✅ Maintenir une couverture de tests élevée

## 👨‍💻 Auteur

**Ilyas MICHICH**

---
*Travail Pratique - Analyse de Qualité avec SonarQube*
