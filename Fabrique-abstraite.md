# R3.04 : Exposé sur les modèles de conception 
### Sujet : Observateur et Fabrique abstraite

***
## Table des matières
- [Introduction](#introduction)
- [Fabrique abstraite](#b-fabrique-abstraite)
  - [1. Définition](#1-définition)
  - [2. Problème posé](#2-problème-posé)
  - [3. Implémentation](#3-implémentation)
  - [4. Utilisation](#4-utilisation)
  - [5. Exemple avec code](#5-exemple-avec-code)
    - [Schéma](#schéma)
    - [Implémentation](#implémentation)
  - [6. Limites et alternatives](#6-limites-et-alternatives)
- [Sources](#sources)

***

## Introduction
Un patron de conception est une **solution d’implémentation** permettant la réponse simplifiée à un problème posé. Il existe trois types de patrons de conception : 
Les modèles de création
Les modèles de structuration
Les modèles de comportement

# Fabrique abstraite
## 1. Définition

Fabrique abstraite est un patron de conception qui a pour but de créer différentes interfaces associé à des familles, desquels vont découler des classes appartenant à ces familles.
Et où nous avons des "fabriques" découlant d'une interface où l'ont défini la création des objets associés à sa famille.

Fabrique abstraite est un patron de conception qui permet de créer des familles d'objets apparentés sans préciser leur classe concrète.
https://refactoring.guru/fr/design-patterns/abstract-factory


## 2. Problème posé 

## 3. Implémentation

Une fabrique abstraite est une interface, elle est donc indiquée comme telle dans le code par un "interface" là où se trouve normalement l'indication "class", comme suit :  
```interface FabriqueAbstraiteExemple {}```

Les modèles des objets créés par les fabriques sont aussi des interfaces, ils sont donc indiqués de la même manière :  
```interface ObjetAbstraitExemple {}```

Par la suite, chaque fabrique concrète sera une classe implémentant l'interface FabriqueAbstraiteExemple, et les objets que ces fabriques concrètes créent implémenteront l'interface ObjetAbstraitExemple, comme suit :  
```class FabriqueConcreteExemple implements FabriqueAbstraiteExemple {}```  
  
```class ObjetConcretExemple implements ObjetAbstraitExemple {}```



## 4. Utilisation

## 5. Exemple avec code

### Schéma

![Diagramme implémentation Fabrique Abstraite](https://github.com/Xanooo/ExposeR3.04/blob/main/Diagramme.jpg "Diagramme de classes de l'implémentation d'une fabrique abstraite")

### Implémentation

#### Interface fabrique abstraite

```java
public interface GUIFactory {
    public static GUIFactory getFactory()
    {
        int sys = 1;
        if (sys == 0)
            return(new WinFactory());
        else
            return(new OSXFactory());
    }
    public abstract Button createButton();
}
```

#### Classe concrète 1 : fabrique concrète

```java
class OSXFactory implements GUIFactory
{
    public Button createButton()
    {
        return(new OSXButton());
    }
}
```

#### Classe concrète 2 : fabrique concrète

```java
class WinFactory implements GUIFactory
{
    public Button createButton()
    {
        return(new WinButton());
    }
}

```

#### Classe abstraite : produit abstrait

```java
public abstract class Button
{
    private String caption;
    public abstract void paint();

    public String getCaption()
    {
        return caption;
    }

    public void setCaption(String caption)
    {
        this.caption = caption;
    }
}
```

#### Classe concrète 1 : produit concret

```java
public class OSXButton extends Button {
    public void paint()
    {
        System.out.println("I'm a OSXButton: "+ getCaption());
    }
}
```

#### Classe concrète 2 : produit concret

```java
class WinButton extends Button {
    public void paint()
    {
        System.out.println("I'm a WinButton: "+ getCaption());
    }
}
```

#### Programme principal : client

```java
public class Application {
    public static void main(String[] args)
    {
        GUIFactory aFactory = GUIFactory.getFactory();
        Button aButton = aFactory.createButton();
        aButton.setCaption("Play");
        aButton.paint();
    }
    // affiche :
    //   I'm a WinButton: Play
    // ou :
    //   I'm a OSXButton: Play
}
```

## 6. Limites et alternatives

Bien que ce modèle soit utile pour des systèmes avec des familles de produits interdépendants, plusieurs points négatifs peuvent émerger suivant l'utilisation.

En effet, on peut citer : 
* l'augmentation de la complexité avec plusieurs fabriques et interfaces
* la rigidité structurelle : l'ajout d'un type de produit exige de changer les fabriques concrètes et les fabriques abstraites ce qui impacte le code déjà existant
* le risque de sur-architecture : pour des systèmes simples, le modèle de la fabrique abstraite peut rendre difficile la maintenance du code à cause du nombre important de classes.

Si la complexité qu'apporte la fabrique abstraite ne vaut pas le coût, il vaut mieux privilégier d'autres modèles.

Ainsi, suivant le besoin d'autres solutions peuvent être pertinentes telles que Builder pattern, Factory Method, ces deux modèles de création étant plus simples.


***

# Sources

https://refactoring.guru/fr/design-patterns/abstract-factory

https://fr.wikibooks.org/wiki/Patrons_de_conception/Fabrique_abstraite

https://medium.com/@bindubc/abstract-factory-method-4866520858a1

https://sourcemaking.com/design_patterns/abstract_factory

https://www.geeksforgeeks.org/abstract-factory-pattern/#disadvantages-of-using-abstract-factory-pattern
