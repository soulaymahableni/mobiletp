# Projet Etudiants

Mini-projet complet : API REST + Base de données PostgreSQL + Application Mobile React Native

## Structure du projet

```
projet-etudiants/
├── api-spring-boot/          # API REST Spring Boot 4
│   ├── src/
│   │   └── main/java/com/example/etudiants/
│   │       ├── Etudiant.java
│   │       ├── EtudiantRepository.java
│   │       ├── EtudiantController.java
│   │       └── EtudiantsApplication.java
│   ├── src/main/resources/
│   │   └── application.properties
│   ├── Dockerfile
│   └── pom.xml
│
├── mobile-app/               # Application mobile React Native
│   ├── src/
│   │   ├── models/Etudiant.ts
│   │   ├── components/EtudiantCard.tsx
│   │   └── screens/EtudiantsScreen.tsx
│   └── package.json
│
└── docker-compose.yml
```

---

## Partie 1 : API REST Spring Boot

### Entité Etudiant

| Champ          | Type      | Description        |
|----------------|-----------|--------------------|
| id             | Long      | Auto-généré        |
| cin            | String    | Numéro CIN         |
| nom            | String    | Nom de l'étudiant  |
| dateNaissance  | LocalDate | Date de naissance  |

### Endpoint disponible

| Méthode | URL               | Description                    |
|---------|-------------------|--------------------------------|
| GET     | /api/etudiants    | Retourne la liste des étudiants|

### Données initiales (5 étudiants)

Initialisées automatiquement via `CommandLineRunner` au démarrage :
- Ahmed Benali (CIN: AB123456)
- Fatima Zara (CIN: CD789012)
- Youssef Moussaoui (CIN: EF345678)
- Khadija Alaoui (CIN: GH901234)
- Omar Chraibi (CIN: IJ567890)

---

## Partie 2 : Lancer avec Docker

### Prérequis

- Docker Desktop installé et démarré
- Port 8080 et 5432 disponibles

### Lancement

```bash
# Depuis le dossier projet-etudiants/
docker compose up --build
```

L'API sera accessible à :
```
http://localhost:8080/api/etudiants
```

### Arrêt

```bash
docker compose down
```

---

## Partie 3 : Application Mobile React Native

### Prérequis

- Node.js >= 18
- React Native CLI ou Expo CLI
- Android Studio / Xcode (selon la plateforme)

### Installation

```bash
cd mobile-app
npm install
```

### Configuration de l'URL API

Dans `src/screens/EtudiantsScreen.tsx`, remplacez `<IP_MACHINE>` par l'adresse IP de votre machine :

```typescript
const API_URL = "http://192.168.1.XX:8080/api/etudiants";
```

> Sur Android Emulator, utilisez : `http://10.0.2.2:8080/api/etudiants`

### Lancement (React Native)

```bash
# Android
npm run android

# iOS (macOS uniquement)
npm run ios
```

### Fonctionnalités de l'app mobile

- Affichage de la liste des étudiants via `FlatList`
- Chaque carte affiche : **CIN**, **Nom**, **Date de naissance**
- Gestion des états : chargement, erreur, liste vide
- Pull-to-refresh
- Bouton "Réessayer" en cas d'erreur

---

## Dépôt GitHub

Poussez ce dossier sur GitHub :

```bash
git init
git add .
git commit -m "Initial commit - Projet Étudiants"
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/projet-etudiants.git
git push -u origin main
```
