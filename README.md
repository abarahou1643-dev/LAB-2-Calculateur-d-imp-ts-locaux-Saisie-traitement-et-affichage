#  Calculateur d'Impôts Locaux - Application Android

##  Téléchargement
<!-- 
 LIEN_DRIVE_PROJET 
-->

**[https://drive.google.com/file/d/152NinnVodOJe3xYZR1kntiWpSLKnR6-_/view?usp=sharing]** 

## Objectif du TP
Créer une application Android qui calcule le montant total des impôts locaux basé sur :
- La surface de la maison (en m²)
- Le nombre de pièces
- La présence ou non d'une piscine

##  Structure du Projet

```
CalculateurImpot/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/calculateurimpot/
│   │   │   └── MainActivity.java
│   │   ├── res/layout/
│   │   │   └── activity_main.xml
│   │   └── AndroidManifest.xml
```

###  Démonstration :



https://github.com/user-attachments/assets/1023fbf8-303a-4420-8493-20a46071012c



##  Interface Utilisateur

### Composants utilisés :
- **EditText** : Saisie de la surface et du nombre de pièces
- **CheckBox** : Indication de la présence d'une piscine
- **Button** : Déclenchement du calcul
- **TextView** : Affichage du résultat

### Layout principal (`activity_main.xml`) :
```xml
<LinearLayout>
    <EditText android:id="@+id/input_surface" android:hint="Surface (m²)"/>
    <EditText android:id="@+id/input_pieces" android:hint="Nombre de pièces"/>
    <CheckBox android:id="@+id/checkbox_piscine" android:text="Piscine"/>
    <Button android:id="@+id/button_calcul" android:text="Calculer"/>
    <TextView android:id="@+id/result" android:textSize="18sp"/>
</LinearLayout>
```

##  Logique Métier

### Code principal (`MainActivity.java`) :

```java
public class MainActivity extends AppCompatActivity {
    private EditText surfaceInput, piecesInput;
    private CheckBox piscineCheckbox;
    private TextView resultView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        // Initialisation des composants
        surfaceInput = findViewById(R.id.input_surface);
        piecesInput = findViewById(R.id.input_pieces);
        piscineCheckbox = findViewById(R.id.checkbox_piscine);
        resultView = findViewById(R.id.result);
        
        // Gestion du clic sur le bouton Calculer
        findViewById(R.id.button_calcul).setOnClickListener(v -> calculer());
    }

    private void calculer() {
        // Lecture et validation des données
        // Calcul selon la formule
        // Affichage du résultat
    }
}
```

##  Formule de Calcul

### Algorithme utilisé :
```
Impôt total = (Surface × 2) + (Nombre de pièces × 50) + (Piscine ? 100 : 0)
```

### Détail des composants :
- **Impôt de base** : 2 DH par m² de surface
- **Supplément pièces** : 50 DH par pièce
- **Supplément piscine** : 100 DH si présente

##  Exemples de Calcul

### Exemple 1 :
- **Surface** : 100 m² → 100 × 2 = 200 DH
- **Pièces** : 4 → 4 × 50 = 200 DH  
- **Piscine** : Oui → 100 DH
- **Total** = 200 + 200 + 100 = **500 DH**

### Exemple 2 :
- **Surface** : 75 m² → 75 × 2 = 150 DH
- **Pièces** : 3 → 3 × 50 = 150 DH
- **Piscine** : Non → 0 DH
- **Total** = 150 + 150 + 0 = **300 DH**

##  Fonctionnalités Implémentées

###  Saisie des données :
- Champs numériques pour la surface et les pièces
- Case à cocher pour la piscine
- Validation des entrées utilisateur

###  Calcul automatique :
- Application de la formule fiscale
- Gestion des différentes composantes
- Formatage du résultat

###  Gestion des erreurs :
- Champs obligatoires
- Valeurs numériques valides
- Nombres positifs

###  Affichage des résultats :
- Montant total formaté
- Détail du calcul
- Interface claire et responsive

##  Installation et Exécution

### Prérequis :
- **Android Studio** (version récente)
- **SDK Android** API 24+
- **Émulateur** ou appareil physique

### Étapes d'installation :
1. **Cloner le projet**
2. **Ouvrir avec Android Studio**
3. **Synchroniser les dépendances Gradle**
4. **Compiler et exécuter** (Bouton )

### Tests recommandés :
1. **Cas nominal** : Valeurs standards
2. **Avec piscine** : Impact du supplément
3. **Validation** : Champs vides et valeurs invalides

##  Techniques Android Maîtrisées

### Développement UI :
- Création de layouts XML
- Utilisation de LinearLayout
- Gestion des propriétés de composants
- Responsive design

### Programmation Java :
- Liaison XML/Java avec findViewById
- Gestion des événements (setOnClickListener)
- Parsing de données (Double.parseDouble)
- Validation des entrées utilisateur

### Bonnes pratiques :
- Séparation interface/logique
- Gestion des exceptions
- Messages utilisateur clairs
- Code structuré et commenté


##  Liens Utiles

###  Projet complet :
- **Google Drive** : https://drive.google.com/file/d/152NinnVodOJe3xYZR1kntiWpSLKnR6-_/view?usp=sharing






