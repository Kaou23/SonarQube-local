# TP 28: SonarQube Local Analysis

## 📋 Description

Ce projet démontre l'analyse de code statique avec **SonarQube** pour un projet Java Spring Boot. L'objectif est de vérifier la qualité du code en utilisant les métriques SonarQube (Quality Gate, Bugs, Vulnerabilities, Code Smells, etc.).

---
<img width="1366" height="685" alt="Capture d’écran 2025-12-31 193212" src="https://github.com/user-attachments/assets/32df2717-334e-472b-8731-161d329d6376" />
<img width="732" height="426" alt="Capture d’écran 2025-12-31 193922" src="https://github.com/user-attachments/assets/46317aca-3cce-4ead-860b-c032bf5d2cee" />
<img width="1366" height="693" alt="Capture d’écran 2025-12-31 194020" src="https://github.com/user-attachments/assets/d3f7b463-2c82-4c1e-959d-ab421b916225" />

## 🚀 Démarrage Rapide

### Prérequis

- **Docker** et **Docker Compose** installés
- **Java 17+** installé
- **Maven** ou **Maven Wrapper** (`./mvnw`)

### 1. Lancer SonarQube

```bash
# Démarrer SonarQube avec Docker Compose
docker-compose up -d

# Vérifier que le conteneur est en cours d'exécution
docker ps

# Voir les logs (pour vérifier que SonarQube est opérationnel)
docker logs -f sonarqube
```

> ⏳ Attendre que vous voyiez `SonarQube is operational` dans les logs (environ 1-2 minutes).

### 2. Accéder à SonarQube

- **URL:** [http://localhost:9000](http://localhost:9000)
- **Identifiants par défaut:**
  - Username: `admin`
  - Password: `admin`
  - *(Vous serez invité à changer le mot de passe à la première connexion)*

### 3. Créer un Projet

1. Connectez-vous à SonarQube
2. Cliquez sur **"Create project"** → **"Manually"**
3. Remplissez:
   - **Project display name:** `SafeSite_Backend`
   - **Project key:** `SafeSite_Backend`
4. Cliquez sur **"Set up"**
5. Sélectionnez **"Locally"**
6. Générez un token:
   - **Token name:** `TP_Token`
   - Cliquez sur **"Generate"**
7. **Copiez le token généré**

### 4. Exécuter l'Analyse

Utilisez la commande Maven suivante (remplacez `YOUR_TOKEN` par le token généré):

```bash
# Avec Maven Wrapper
./mvnw clean verify sonar:sonar \
  -Dsonar.projectKey=SafeSite_Backend \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=YOUR_TOKEN

# Ou avec Maven global
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=SafeSite_Backend \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=YOUR_TOKEN
```

### 5. Consulter les Résultats

Après `BUILD SUCCESS`, retournez sur [http://localhost:9000](http://localhost:9000) et consultez:

| Métrique | Description |
|----------|-------------|
| **Quality Gate** | Statut global (Passed/Failed) |
| **Bugs** | Erreurs potentielles dans le code |
| **Vulnerabilities** | Failles de sécurité |
| **Code Smells** | Mauvaises pratiques de codage |
| **Coverage** | Pourcentage de couverture de tests |
| **Duplications** | Pourcentage de code dupliqué |

---

## 🛑 Arrêter SonarQube

```bash
# Arrêter le conteneur
docker-compose down

# Arrêter et supprimer les volumes (données perdues)
docker-compose down -v
```

---

## 📁 Structure des Fichiers

```
tpsonar/
├── docker-compose.yml    # Configuration Docker pour SonarQube
├── README.md             # Ce fichier
├── pom.xml               # Configuration Maven du projet
└── src/                  # Code source du projet
```

---

## 🔧 Configuration Maven (pom.xml)

Assurez-vous que votre `pom.xml` contient le plugin SonarQube:

```xml
<plugin>
    <groupId>org.sonarsource.scanner.maven</groupId>
    <artifactId>sonar-maven-plugin</artifactId>
    <version>3.9.1.2184</version>
</plugin>
```

---

## 📝 Auteur

- **TP 28 - SonarQube Local Analysis**
- Date: Décembre 2025
