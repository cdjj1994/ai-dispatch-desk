[中文](README.md) · [English](README.en.md)

⚠ Cette traduction reflète en partie une version antérieure. État actuel : v1.1, en développement actif — voir le README en chinois simplifié.


<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk

**Transformez un groupe d'IA en votre équipe.**

AI Dispatch Desk est un « intégrateur d'espaces de travail » : il rassemble les grands modèles de différents fournisseurs dans un même espace, où vous leur distribuez des tâches, fixez les règles, consultez le registre et examinez les synthèses — comme à la tête d'une équipe. Vous dites simplement le résultat que vous voulez ; la distribution, la coordination, les relais et la validation sont pris en charge par le bureau.

- **Neutre** : lié à aucun fournisseur de modèles — utilisez le plus fort, ou le moins cher
- **Simple** : un seul point d'entrée pour tous les modèles, sans jongler entre plusieurs produits
- **Vos données restent sur votre machine** : toutes les données sont stockées uniquement en local, jamais dans le cloud

## Comment l'ouvrir

Ce dépôt publie un **front-end en un seul fichier** : téléchargez [`index.html`](index.html) et ouvrez-le directement dans un navigateur.

- Sans inscription, sans activation, sans cloud
- Aucune installation, aucune compilation, aucun serveur requis
- Toutes les données sont conservées dans le stockage local du navigateur (localStorage / IndexedDB), avec export et import d'archives

## Fonctionnalités réalisées (édition de démonstration)

- **Espaces et membres** : plusieurs espaces totalement indépendants ; membres et administrateurs configurés par espace ; chaque membre a un nom de compte, un rôle et un état d'activité
- **Trois modes de distribution** : parallèle, relais et arène sur une même tâche ; Entrée pour distribuer ; les cartes de tâche affichent la progression, la relance après échec et l'arrêt
- **Règles de coordination** : assignation + confirmation, priorité au taux de réussite, coupe-circuit de discussion, verrou de prise en charge, et la décision de l'administrateur fait foi ; les règles peuvent être activées, désactivées et ajoutées
- **Bascule automatique en cas de quota** : lorsqu'un membre atteint une limite de quota ou de débit en pleine tâche, le travail passe automatiquement au membre suivant de la chaîne de secours, avec la tâche d'origine et la partie déjà accomplie
- **Registre et journaux** : chaque appel est comptabilisé ; journaux d'appels et fiches de performance des membres consultables
- **Mémoire et règles** : une couche de mémoire partagée synchronisée entre tous les membres ; une vue d'ensemble des règles, plus les lignes rouges du bureau (signaler les échecs honnêtement, approbation préalable pour les actions sensibles, données uniquement en local)
- **Compétences et connecteurs** : un catalogue de compétences avec recherche, catégories, installation et désactivation ; un catalogue de connecteurs pour gérer les connexions aux services externes
- **Centre d'information** (le panneau de recherche de la barre supérieure) : classements de modèles (cinq classements + un graphique de tendances multi-lignes), actualités des fournisseurs, offres officielles, suggestions de compétences, suggestions de règles et recommandations de connecteurs
- **Bandeau d'information en direct** : une bande défilante dans la barre de sous-titre, avec un modèle au choix (valeurs suivies / actualités en direct / désactivé)
- **Page visuelle** : une carte stellaire des membres et une ligne de données en temps réel
- **Fonctions d'appui** : centre de tâches à faire, boîte à suggestions, modèles de tâches, panneau d'aperçu à droite, recommandations et liaison d'ordinateurs cloud, alertes sonores pour quatre types d'événements
- **Assistant de premier lancement** : connecter votre premier modèle → test de connexion → recommandations de premier lancement → choisir un administrateur → créer votre premier espace ; plus un mode visite entièrement étiqueté

## À propos de la démo (à lire d'abord)

Ce dépôt est une **édition de démonstration front-end**, présentée en toute transparence :

- Les réponses des modèles, l'exécution des distributions, les scores des classements, les offres, les cours, les états de connexion et autres sont des **données de démonstration**, signalées comme « démo » dans toute l'interface
- Aucune API de modèle n'est encore réellement connectée ; la forme de connexion prévue est l'« intégration » — le bureau sert d'hôte et lance le CLI officiel ou la version web de chaque fournisseur, avec le compte propre du client ; la plateforme ne relaie pas le trafic et ne stocke pas les clés dans le cloud
- La fonction « Vérifier les mises à jour » dans les réglages est une vérification de démonstration, non connectée à une source de mise à jour réelle

La frontière entre fonctionnalités finalisées et comportement de démonstration est celle indiquée dans l'interface ; ce README ne présente pas des capacités non réalisées comme si elles l'étaient.

## Notes techniques

- Un seul fichier HTML contenant tout le CSS et le JavaScript, zéro dépendance, zéro compilation
- Interface sombre ; le langage de design est « Whispering Radiance » : la lumière suit la souris, la sélection se marque uniquement par un éclaircissement, sans cadres ni blocs de couleur
- L'édition bureau prévoit d'empaqueter le même HTML avec Electron pour Windows / macOS

## Logo

<p>
  <img src="logo-icon.png" alt="Logo AI Dispatch Desk" width="160">
</p>

Un logo d'un seul trait : une ligne arrive horizontalement de la gauche, fait un tour complet de cercle, puis repart vers la droite — dispatcher, c'est faire circuler toutes les capacités le long d'une seule ligne.

---

AI Dispatch Desk est en développement continu, et ce dépôt est mis à jour au fil des versions.
