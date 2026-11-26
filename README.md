# TechCampus WordPress Basic

Atelier ADB — ITGenius. Première étape : installer WordPress et créer un thème classique avec cinq fichiers PHP/CSS principaux (index.php, header.php, footer.php, functions.php, style.css).

Ce dépôt est indépendant du projet avancé : nom Compose `techcampus-basic`, volumes séparés et port 8001 par défaut. Ne copiez pas ces fichiers dans le dossier du projet avancé.

## Prérequis

Docker Desktop démarré, Git et VS Code. Sous Windows, WSL2 selon votre installation Docker.

## Installation (PowerShell)

Depuis le dossier contenant `compose.yaml` :

```powershell
Copy-Item .env.example .env
```

Modifiez les deux mots de passe de `.env` avant le premier démarrage. Ne publiez pas `.env`.

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps
```

Ouvrez http://localhost:8001 (ou le port WP_PORT choisi). MySQL peut avoir besoin d'un court délai pour s'initialiser. En cas de problème, utilisez `docker compose logs --tail=80 db wordpress`.

Installez WordPress en français, choisissez un nom de site (TechCampus) et un compte administrateur personnel. Accédez ensuite à http://localhost:8001/wp-admin.

## Configurer le premier blog

1. Apparence → Thèmes → activer **TechCampus Basic**.
2. Réglages → Lecture → choisir **Vos derniers articles**. Pour cette étape, la page d'accueil est le blog.
3. Articles → Ajouter : publier trois articles avec titre, contenu, extrait et éventuellement image mise en avant.
4. Pages → Ajouter : publier À propos et Contact (texte simple, sans formulaire).
5. Apparence → Menus : créer un menu, ajouter Accueil (lien vers l'accueil), À propos et Contact, cocher l'emplacement Menu principal et enregistrer. Sans menu assigné, un lien Accueil reste visible.
6. Réglages → Permaliens : sélectionner le titre de la publication, enregistrer.
7. Tester la liste, ouvrir un article et vérifier le responsive.

## Architecture

- `compose.yaml` : services WordPress et MySQL.
- `wp-data/themes/techcampus-basic/style.css` : déclaration et styles.
- `functions.php` : fonctionnalités et chargement CSS.
- `header.php`, `footer.php` : zones réutilisées.
- `index.php` : boucle principale et affichage des articles/pages. Pour ne pas dupliquer le code, le même template sert pour les listes et le détail.
- `assets/images/logo.png` : logo ITGenius.

Les données et médias créés dans WordPress restent dans les volumes Docker locaux. Seul le thème est synchronisé avec le dossier de développement. Aucune base préremplie, extension CF7, sidebar, recherche personnalisée, template spécialisé ou menu déroulant n'est fourni. WordPress conserve ses fonctionnalités natives. Une navigation précédente/suivante native est présente pour ne pas rendre les articles plus anciens inaccessibles.

## Arrêt et reprise

```powershell
docker compose stop
docker compose start
```

`docker compose down` conserve les volumes nommés. Ne lancez pas `docker compose down -v` si vous souhaitez conserver les données.

## Exercice

Changez le titre du blog dans Réglages → Général, modifiez les couleurs du CSS et publiez un article sans toucher aux fichiers PHP. Vérifiez qu'il apparaît automatiquement sur l'accueil.

## GitHub

Ne versionnez que les sources et `.env.example`. Avant de publier, vérifiez `git status` et `git check-ignore .env`. Le logo ITGenius est fourni pour cet atelier ; vérifiez vos droits de diffusion avant un dépôt public.
