# Xcs

Ouvreur de fichiers `.xcs` : une page HTML autonome (aucune dépendance, aucun envoi de données) qui détecte automatiquement le format du fichier — XML, JSON, archive ZIP, texte ou binaire — et l'affiche de façon lisible.

## Utilisation

Ouvrir `index.html` dans un navigateur, puis glisser-déposer un fichier `.xcs` (ou cliquer pour le choisir).

- **Dessin XCS (xTool Creative Space)** : rendu graphique SVG du contenu — chaque forme vectorielle (`dPath`) est dessinée à sa position, avec ses couleurs, sur un ou plusieurs plans, avec zoom et déplacement à la souris ; les types non gérés apparaissent en rectangle pointillé avec leur nom au survol
- **XML / JSON** : arborescence dépliable
- **Archive ZIP** : liste des entrées et aperçu de chaque fichier
- **Binaire** : identification par signature + vidage hexadécimal
- Export du contenu formaté (copie ou téléchargement)

Tout le traitement est 100 % local : le fichier n'est jamais envoyé sur Internet.
