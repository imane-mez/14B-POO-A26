---
outline: deep
---



# La génération de contrôle dynamiques

La génération de contrôle dynamique en WPF permet de créer des interfaces utilisateur flexibles et réactives. Cela permet de créer des contrôles (boutons, textes, listes, etc.) pendant l'exécution du programme plutôt qu'à la conception.

## Exemple : Création Dynamique d'une galerie d'images cliquables

Imaginons que vous voulez créer **dynamiquement** une galerie d'images cliquables à partir d'une liste de personnes. Chaque image représente une personne et le clic sur une image affiche les informations d'une personne.

**Définition de la classe Personne :**

```c#
public class Personne
{
    private string _nom;
    private string _image;

    public string Nom
    {
        get { return _nom; }
        set { _nom = value; }
    }

    public string Image
    {
        get { return _image; }
        set { _image = value; }
    }

    public Personne(string nom, string image)
    {
        _nom = nom;
        _image = image;
    }
}

```

**Définition de l'Interface en XAML** :

```xml
<Window x:Class="ControlesDynamiquesExmple.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
       <ScrollViewer Height="300" VerticalScrollBarVisibility="Auto">
        <WrapPanel Name="wpImages">
            <!-- Les images seront ajoutées ici -->
        </WrapPanel>
    </ScrollViewer>
    </Grid>
</Window>
```

**Code du formulaire :**

```c#
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        AfficherImages();
    }

    private void AfficherImages()
    {
        //Liste de personnes
        List<Personne> personnes = new List<Personne>
        {
            new Personne("Alice", "chemin/vers/alice.jpg"),
            new Personne("Bob", "chemin/vers/bob.jpg")
        };

        foreach (var personne in personnes)
        {
            
             //Création du bitmap de la personne
            BitmapImage biPersonne = new BitmapImage();
            biPersonne.BeginInit();
            biPersonne.UriSource = new Uri(personne.Image);

             //Conserve en mémoire l'image pour ne pas block le fichier en écriture.
            biPersonne.CacheOption = BitmapCacheOption.OnLoad; 

            //Ignore les images en cache lors de la création.
            biPersonne.CreateOptions = BitmapCreateOptions.IgnoreImageCache;

            biPersonne.EndInit();


            //Création de la balise Image
            Image img = new Image();
            img.Stretch = Stretch.Uniform;
            img.Source = biPersonne;
            img.Margin = new Thickness(2);
            img.HorizontalAlignment = HorizontalAlignment.Center;
            img.VerticalAlignment = VerticalAlignment.Center;
            img.Width = 125;
            img.Height = 125;

            //On metl'objet personne dans le contrôle.
            img.Tag = personne;

            //Ajout de l'événement click sur l'image
            img.MouseLeftButtonUp += new MouseButtonEventHandler(Image_Click);
   
            //Ajout de l'image au WrapPanel
            wpImages.Children.Add(img);
        }
    }

    private void Image_Click(object sender, MouseButtonEventArgs e)
    {
        //Conversion de l'objet qui a généré l'événement en contrôle Image
        Image img = sender as Image;

        //Obtient l'objet Personne contenu dans la propriété tag du contrôle.
        Personne personne = img.Tag as Personne;

        if (personne is not null)
        {
            MessageBox.Show($"Nom: {personne.Nom}");
        }
    }
}



```

1) Pour chaque objet Personne, une image est créée à partir de la propriété Image
2) L'objet Personne est stocké dans la propriété **Tag** de l'image. **Tous les contrôles WPF possèdent cette propriété.**
3) Un gestionnaire d'événements **Image_Click** est attaché à chaque image. 
4) Lorsqu'une image est cliquée, le gestionnaire d'événements extrait l'objet Personne du Tag et affiche son nom.

## Démonstration

Téléchargez la démonstraton : [DemoControlesDynamique.zip](https://github.com/imane-mez/14B-POO-A26-Exercices/blob/main/bloc3/D%C3%A9mo/Cours%2026/DemoControlesDynamique.zip)

Téléchargez la solution : [DemoControlesDynamique.zip - Solution](https://github.com/imane-mez/14B-POO-A26-Exercices/blob/main/bloc3/D%C3%A9mo/Cours%2026/DemoControlesDynamique%20-%20Solution.zip)
