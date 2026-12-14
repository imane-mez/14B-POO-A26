# Générer une documentation avec DocFx

**DocFx** est un générateur de documentation pour l'écosystème **.NET** (il prend actuellement en charge **C#**, **VB** et **F#**). Il transforme automatiquement votre code source et vos fichiers Markdown en un **site Web HTML statique**, facile à héberger sur n'importe quel serveur Web (par exemple GitHub Pages ou GitLab Pages).

Il combine deux sources d'information :

- La **documentation de référence de l'API**: C'est en quelque sorte le « mode d'emploi » généré automatiquement à partir de vos [commentaires XML](./commentaires.md) (balises `///`) pour expliquer à un autre programmeur comment utiliser votre code, sans qu'il ait besoin d'aller lire l'intérieur de vos fichiers .cs.

- Des **articles rédigés en Markdown** (tutoriels, guides, procédures, pages d'accueil) que vous ajoutez vous-même pour compléter la documentation de référence.

> [!NOTE]
>Le terme API (Application Programming Interface) désigne simplement la liste officielle et détaillée de toutes les classes, méthodes et propriétés publiques que vous avez créées dans votre code C#. 

## Utilité

Pourquoi utiliser DocFx dans vos projets ?

- **Documentation toujours à jour** : la référence de l'API est générée directement à partir du code. Lorsque vous modifiez une classe ou une méthode et ses commentaires XML, il suffit de régénérer la documentation pour qu'elle reflète le code actuel.
- **Un seul endroit pour tout** : la documentation technique (générée) et les explications rédigées à la main (Markdown) sont réunies dans un même site.
- **Professionnalisme** : vous obtenez un site Web navigable, avec recherche intégrée, menus et liens entre les types, sans avoir à écrire de HTML.
- **Valorisation des commentaires XML** : les efforts investis dans la rédaction des balises `summary`, `param`, `returns`, etc. servent à la fois à l'**IntelliSense** dans Visual Studio **et** à la documentation publiée.
- **Personnalisable** : la mise en page et le style du site peuvent être modifiés à l'aide de **modèles (templates)**.

> [!NOTE]
> Une bonne documentation DocFx repose sur des commentaires XML bien rédigés. Révisez au besoin la page [Documenter votre code avec des commentaires XML](./commentaires.md).

## Prérequis

Avant de commencer, assurez-vous d'avoir :

- Le **SDK .NET** (version 8.0 ou plus récente) installé. Il est généralement déjà présent si vous développez avec Visual Studio.
- Un **projet C#** dont les types et membres publics sont documentés avec des **commentaires XML** (`///`).
- Un **terminal** (invite de commandes, PowerShell ou le terminal intégré de Visual Studio).

## Intégrer DocFx à un projet

### 1. Activer la génération du fichier de documentation XML

Pour que DocFx puisse lire vos commentaires XML, le projet doit produire un **fichier de documentation XML** à la compilation.

Dans Visual Studio :

1. Faites un clic droit sur le projet > **Propriétés**.
2. Onglet **Générer (Build)** > section **Sortie**.
3. Cochez **Fichier de documentation XML (XML documentation file)**.

Ou directement dans le fichier `.csproj` du projet :

```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>
```

> [!NOTE]
> **Où exécuter les commandes ? Dans le terminal intégré de Visual Studio.** 
> Les commandes des étapes 2 et 3 qui suivent s'exécutent directement dans Visual Studio, sans terminal externe :
>
> 1. Ouvrez votre solution dans Visual Studio.
> 2. Allez dans le menu **Affichage (View) > Terminal** (raccourci `Ctrl + ù` ou `Ctrl + '`).
> 3. Le terminal s'ouvre **à la racine de la solution** (le dossier qui contient le fichier `.sln`). Vous pouvez le vérifier avec la commande `pwd`.
> 4. Tapez-y les commandes ci-dessous.
>
> Si la commande `docfx` n'est pas reconnue juste après son installation, **fermez et rouvrez le terminal** (le `PATH` doit parfois être rechargé), puis réessayez.

### 2. Installer DocFx

DocFx s'installe comme **outil global .NET**. Dans le terminal, exécutez :

```bash
dotnet tool update -g docfx
```

> `dotnet tool update` installe DocFx s'il est absent, ou le met à jour vers la dernière version s'il est déjà présent.

Vous devriez voir un message indiquant que DocFx a été installé ou mis à jour avec succès.

### 3. Initialiser un projet DocFx

Comme le terminal de Visual Studio est déjà ouvert à la racine de la solution, exécutez simplement :

```bash
docfx init
```

Cette commande vous pose quelques questions dans le terminal. Voici un exemple des questions et des réponses à fournir (appuyez sur **Entrée** pour accepter la valeur par défaut affichée entre crochets) :

| Question                           | Réponse à fournir | Signification                                                                                                                      |
| ---------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `Name`                             | `MaDocumentation` | Le nom du site (utilisé comme titre de la documentation).                                                                          |
| `Generate .NET API documentation?` | `Yes`             | Répondez **oui** pour générer la documentation à partir de votre code C#.                                                          |
| `.NET projects location`           | `NomDeProjet`             | Le dossier contenant vos projets (`.csproj`). Indiquez le dossier de votre projet, par ex. `.` s'il est à la racine de la solution. |
| `Markdown docs location`           | `docs`            | Le dossier qui contiendra vos articles rédigés en Markdown.                                                                        |
| `Enable site search?`              | `y`               | Ajoute une **barre de recherche** au site généré.                                                                                  |
| `Enable PDF?`                      | `y`               | Permet aussi de générer la documentation au format **PDF**.                                                                        |

Par exemple, dans le terminal, l'échange ressemble à ceci :

```text
Name: MaDocumentation
Generate .NET API documentation? Yes
.NET projects location: NomDeProjet
Markdown docs location: docs
Enable site search? [y/n] (y): y
Enable PDF? [y/n] (y): y
```

> [!TIP]
> Pour accepter toutes les valeurs par défaut sans répondre aux questions une à une, utilisez `docfx init -y`.

Une fois les questions terminées, DocFx crée notamment :

- `docfx.json` : le **fichier de configuration** principal du projet DocFx.
- `index.md` et `toc.yml` : la page d'accueil et le menu (table des matières) du site.
- un dossier `api/` : destiné à recevoir la documentation de référence générée à partir de votre code.
- un dossier `docs/` : pour vos articles Markdown.

### 4. Configurer `docfx.json`

Le fichier `docfx.json` indique à DocFx **où trouver votre code source** et **vos fichiers Markdown**. La section `metadata` pointe vers le ou les projets C# à documenter :

```json
{
  "metadata": [
    {
      "src": [
        {
          "files": ["**/*.csproj"],
          "src": "../MonProjet"
        }
      ],
      "dest": "api"
    }
  ],
  "build": {
    "content": [
      { "files": ["api/**.yml", "api/index.md"] },
      { "files": ["*.md", "toc.yml"] }
    ],
    "output": "_site"
  }
}
```

- `metadata.src` : l'emplacement de votre projet C# (le `.csproj`).
- `metadata.dest` : le dossier (`api`) où seront écrits les fichiers de métadonnées générés à partir du code.
- `build.output` : le dossier (`_site`) où sera écrit le site HTML final.

## Générer et prévisualiser la documentation

Une fois le projet configuré, générez et prévisualisez le site avec :

```bash
docfx docfx.json --serve
```

DocFx extrait les métadonnées de votre code, construit le site HTML, puis démarre un serveur local. Ouvrez votre navigateur à l'adresse :

```
http://localhost:8080
```

Pour **mettre à jour** le site après avoir modifié votre code ou vos fichiers Markdown, enregistrez vos changements, puis relancez la génération dans un **autre terminal** :

```bash
docfx docfx.json
```

Rafraîchissez ensuite la page dans le navigateur pour voir le résultat.

> [!TIP]
> Le site généré est entièrement contenu dans le dossier `_site`. Ce sont de simples fichiers HTML statiques : vous pouvez les copier sur n'importe quel hébergement Web (GitHub Pages, GitLab Pages, un serveur IIS, etc.).


## Ajout à un dépôt Git
Si vous utilisez Git pour versionner votre projet, le fichier .gitignore par défaut de Visual Studio ne reconnaît pas les fichiers produits par DocFX. Comme tout code généré automatiquement (à l'image des dossiers bin/ et obj/), il est préférable de ne pas les inclure dans votre historique Git afin de ne pas alourdir le dépôt inutilement.
Pensez donc à ajouter les lignes suivantes à la fin de votre fichier .gitignore :

```gitignore
# DocFX
_site/
**/api/*.yml
**/api/.manifest
```


## Sources et références

- Documentation officielle de DocFx : <https://dotnet.github.io/docfx/>

## Démonstration

- Fichiers de départ de la démonstration : [Démo - DocFx](https://github.com/imane-mez/14B-POO-A26-Exercices/blob/main/bloc3/D%C3%A9mo/Cours%2029/DemoGenerateurDocumentation.zip)
