#  Java - Fiche de Référence

>  **Objectif** : Retenir les bases de Java, comprendre la syntaxe, les méthodes, l’indentation, et comment créer des tableaux.

---

## 1. Structure de base d’un programme Java

```java
public class MonProgramme {
    public static void main(String[] args) {
        System.out.println("Bonjour, monde !");
    }
}
##  2. Règles d’indentation
Chaque bloc { ... } est indenté d’un niveau (4 espaces ou une tabulation).

Les instructions à l’intérieur d’une méthode sont indentées.

Exemple :

public class Exemple {
    public static void main(String[] args) {
        int a = 5;
        if (a > 0) {
            System.out.println("a est positif");
        }
    }
}

##  3. Déclaration de variables
int age = 16;
double prix = 9.99;
char lettre = 'A';
String nom = "Arthur";
boolean actif = true;

##  4. Les méthodes (fonctions)
public static int addition(int a, int b) {
    return a + b;
}

#  À retenir :
public = accessible partout
static = peut être appelé sans créer d’objet
int = type de retour
addition(int a, int b) = nom + paramètres

#  Utilisation dans main :
int resultat = addition(3, 5);
System.out.println(resultat);  // Affiche 8

##  5. Conditions et boucles
# Condition if / else
if (age >= 18) {
    System.out.println("Majeur");
} else {
    System.out.println("Mineur");
}

# Boucle for
for (int i = 0; i < 5; i++) {
    System.out.println("i vaut : " + i);
}

##  6. Les tableaux
# Créer un tableau :

int[] nombres = new int[5]; // tableau de 5 cases

# Ajouter des valeurs 
nombres[0] = 10;
nombres[1] = 20;

# Déclaration + initialisation :
String[] prenoms = {"Alice", "Bob", "Clara"};

# Parcourir un tableau :
for (int i = 0; i < prenoms.length; i++) {
    System.out.println(prenoms[i]);
}

# Ou avec une boucle "for-each" (plus simple) :
for (String nom : prenoms) {
    System.out.println(nom);
}
##  7. Compiler et exécuter un programme Java
1. Compiler le fichier .java :
javac MonProgramme.java
2. Exécuter le programme compilé :
java MonProgramme
  Conseils 
 Toujours mettre des noms de classes avec une majuscule (ex: MaClasse)
 Toujours tester son programme dans main
 Utiliser des commentaires :
// Ceci est un commentaire
/* Ceci est un commentaire
   sur plusieurs lignes */

## 8. La boucle while en Java


int compteur = 0;
while (compteur < 5) {
    System.out.println("Compteur : " + compteur);
    compteur++;
}
# Explication :
La condition (compteur < 5) est testée avant chaque tour.
Tant qu'elle est vraie, le bloc de code s'exécute.
Si la condition est fausse dès le début, la boucle ne s’exécute jamais.

## Différence entre while et for
type     utilisation                              quand l'utiliser

for      nombre de répétitions connu              compter, parcourir un tableau 
while    répétitions base sur une conditions      attendre une saisie surveiller un état

##  9. Types de données en Java$



