# Mail vers dossier — proposition d’outil

## Objectif

Détecter automatiquement les mails envoyés à une adresse donnée avec pièce jointe, puis récupérer la ou les pièces jointes et les enregistrer dans un dossier sur disque.

## Hypothèses retenues

- Messagerie cible : Outlook
- Plateforme d’exécution : Mac ou PC
- Filtrage initial : aucun filtre sur le type de pièce jointe
- Destination : un dossier unique
- Déclenchement : traitement périodique, par exemple toutes les 15 minutes
- Préférence technique : Java / Spring Boot
- Souhait complémentaire : expérimenter Gradle au lieu de Maven

## Pistes évoquées au départ

### 1) Script IMAP + polling
Principe :
- un script interroge la boîte mail à intervalle régulier,
- il cherche les nouveaux messages correspondant à l’adresse cible,
- il extrait les pièces jointes,
- il les sauvegarde localement.

Avantages :
- simple à comprendre,
- rapide à prototyper,
- fonctionne dans beaucoup d’environnements.

Limites :
- plus fragile si on veut une synchronisation propre,
- gestion du “déjà traité” à construire soi-même,
- moins élégant qu’une intégration API dédiée.

### 2) Intégration API / webhook
Principe :
- utiliser l’API de la messagerie,
- récupérer les mails de façon structurée,
- éventuellement recevoir des notifications plutôt que de faire du polling.

Avantages :
- plus propre,
- meilleur contrôle,
- plus robuste pour une solution durable.

Limites :
- demande un peu plus de mise en place,
- configuration OAuth et permissions.

## Proposition retenue

### Stack recommandée
- **Spring Boot**
- **Gradle**
- **Microsoft Graph** pour Outlook
- **Job planifié toutes les 15 minutes**
- **Stockage local des pièces jointes dans un dossier unique**

### Pourquoi cette option
- elle reste dans ton langage de prédilection,
- elle permet une base propre et maintenable,
- elle évite de repartir d’un IMAP “brut” plus artisanal,
- elle est compatible avec une évolution future vers des notifications plus réactives.

## Fonctionnement proposé

1. Le service tourne en tâche de fond sur le Mac ou le PC.
2. Toutes les 15 minutes, un job se déclenche.
3. Le job interroge Outlook via Microsoft Graph.
4. Il récupère les nouveaux messages concernés.
5. Il vérifie la présence de pièces jointes.
6. Il télécharge toutes les pièces jointes.
7. Il écrit les fichiers dans un dossier unique.
8. Il mémorise ce qui a déjà été traité pour éviter les doublons.

## Choix technique détaillé

### Déclenchement périodique
- un `@Scheduled` Spring Boot,
- fréquence : toutes les 15 minutes,
- comportement simple et prévisible.

### Authentification
- OAuth Microsoft,
- permissions de lecture de mails,
- configuration une seule fois, puis exécution automatique.

### Suivi des mails déjà traités
Deux options :
- conserver les identifiants des messages déjà traités,
- ou mieux, s’appuyer sur une logique de synchronisation incrémentale type delta.

La deuxième option est préférable si tu veux un traitement plus propre à terme.

## Version 1 : MVP simple

Objectif : faire fonctionner le flux de bout en bout.

Fonctions :
- connexion à Outlook,
- recherche des nouveaux mails,
- extraction de toutes les pièces jointes,
- stockage dans un dossier unique,
- évitement des doublons.

Livrable attendu :
- un service Spring Boot exécutable en local,
- une configuration simple,
- un dossier de sortie paramétrable.

## Version 2 : version plus robuste

Évolutions possibles :
- meilleure gestion des erreurs,
- journalisation plus détaillée,
- renommage intelligent des fichiers,
- séparation par date ou par expéditeur,
- notifications en cas d’échec,
- passage du polling à des notifications si besoin.

## Ce que je construirais en premier

### Option choisie
Je partirais sur :
- **Spring Boot**
- **Gradle**
- **Microsoft Graph**
- **polling toutes les 15 minutes**
- **dossier unique**
- **toutes les pièces jointes**
- **Mac ou PC**

### Pourquoi
C’est le meilleur compromis entre :
- simplicité,
- robustesse,
- compatibilité avec ton niveau actuel,
- marge de progression technique.

## Structure de projet suggérée

```text
mail-to-folder/
├─ build.gradle
├─ settings.gradle
├─ src/
│  ├─ main/
│  │  ├─ java/
│  │  │  └─ com/example/mailfolder/
│  │  │     ├─ MailFolderApplication.java
│  │  │     ├─ scheduler/
│  │  │     │  └─ MailPollingJob.java
│  │  │     ├─ graph/
│  │  │     │  └─ GraphMailService.java
│  │  │     ├─ storage/
│  │  │     │  └─ AttachmentStorageService.java
│  │  │     └─ config/
│  │  │        └─ AppProperties.java
│  │  └─ resources/
│  │     └─ application.yml
└─ attachments/
```

## Prochaine étape logique

Écrire le squelette du projet avec :
- `build.gradle`,
- configuration Spring,
- job planifié,
- service Microsoft Graph,
- sauvegarde locale des fichiers.

## Résumé
La meilleure base pour ton besoin est un petit service **Spring Boot + Gradle** qui interroge **Outlook via Microsoft Graph** toutes les 15 minutes, récupère les nouveaux mails concernés, extrait toutes les pièces jointes et les range dans un dossier unique sur disque.
