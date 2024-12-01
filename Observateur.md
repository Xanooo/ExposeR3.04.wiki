# R3.04 : Exposé sur les modèles de conception 
### Sujet : Observateur et Fabrique abstraite

***
## Table des matières
- [Introduction](#introduction)
- [Observateur](#observateur)
  - [1. Définition](#1-définition)
  - [2. Problème posé](#2-problème-posé)
  - [3. Implémentation](#3-implémentation)
  - [4. Utilisation](#4-utilisation)
  - [5. Exemple avec code](#5-exemple-avec-code)
  - [6. Limites et alternatives aux Observables](#6-limites-et-alternatives-aux-observables)
- [Sources](#sources)

***

## Introduction
Un patron de conception est une **solution d’implémentation** permettant la réponse simplifiée à un problème posé. Il existe trois types de patrons de conception : 
* Les modèles de création
* Les modèles de structuration
* Les modèles de comportement

# Observateur

## 1. Définition
L’Observateur est un patron de **conception comportemental**, c'est-à-dire qu’il définit une action à exécuter lorsqu’une tâche change d’état. Un Observateur permet à certains objet d’être notifié du changement d’état d’un autre objet.

Un objet **Observable** est un objet qui peut être observé par d’autres objets. Il contient un ensemble d’Observer. Par conséquent, lorsque cet objet Observable change d’état, les Observer sont notifiés de ce changement.

Une interface **Observer** est une interface qui regroupe des objets qui observe des Observables et peut être informé des changements d’état de ces derniers.

![image](https://github.com/user-attachments/assets/009480a5-2694-43dd-8f6a-2dc89da8f71f)

_Dans cet exemple, le sujet d'observation est mis à jour et les observateurs sont notifiés du changement._


## 2. Problème posé
Les observateurs ont été créés pour les situations où un objet est **modifié pendant l'exécution du programme**. Grâce à ce patron de conception les observables notifient les observateurs lorsqu’ils subissent une modification. 

**Exemple** : Supposons qu’il existe deux objets Client et Magasin et que le client s’intéresse à un produit spécifique de la classe Magasin mais qui sera bientôt disponible. Le client n’est pas au courant de la disponibilité du produit, et devra donc faire des aller-retour jusqu’au restock du produit.

## 3. Implémentation
La classe observable étend la classe `java.util.Observable`. Cette classe contient des données à surveiller et peut indiquer un changement aux observateurs.
La classe observatrice implémente l’interface `java.util.Observer`. Elle doit redéfinir la méthode `update()` pour détecter les changements. 

## 4. Utilisation
Observable ainsi qu’Observer possèdent de **nombreuses méthodes à implémenter**, en voici quelques unes : 
### Les méthodes d’Observable : 
`addObserver(Observeur o)` permet d’enregistrer un observateur qui va être notifié des changements de l’observable.

`deleteObserver (Observeur o)` permet de supprimer un observateur de la liste.

`setChanged()` marque l’objet comme modifié.

`clearChanger()` réinitialise l’état de changement.

`notifyObservers()` notifie tous les observateurs ( la méthode peut aussi notifier avec un argument).



### Les méthodes d’Observer : 
Observer est une interface par conséquent elle doit être **implémentée par une classe**.
**void update(Observable o, Object arg)** : Cette fonction est appelée lorsque l’objet Observable est mis à jour.


## 5. Exemple avec code

Pour illustrer cette exemple avec du code, nous prendrons comme exemple un magasin qui veut envoyer un message à ses clients lors qu'il reçoivent un nouveau produit.

La Classe Client :
```java
import java.util.Observable;
import java.util.Observer;

public class Client implements Observer {

    private final String nom; // nom du client
    private boolean notifie; // si le client veut être notifié

    public Client(String nom, boolean notifie) {
        this.nom = nom; // on met à jour le nom
        this.notifie = notifie; // on met à jour la notification
    }

    public String getNom() {
        return this.nom; // on retourne le nom
    }

    public boolean isNotifie() {
        return notifie; // on retourne si le client veut être notifié
    }

    public void setNotifie(boolean notifie) {
        this.notifie = notifie; // on met à jour la notification
    }

    @Override
    public void update(Observable o, Object arg) {
        System.out.println(getNom() + " a été notifié(e) par le magasin."); // on affiche un message
    }
}
```

La Classe Magasin :
```java
import java.util.Observable;

public class Magasin extends Observable {

    private Client[] clients; // liste des clients

    public Magasin(Client[] clients) {
        setClients(clients); // on met à jour la liste des clients
    }

    public Client[] getClients() {
        return clients; // on retourne la liste des clients
    }

    public void setClients(Client[] clients) {
        deleteObservers(); // on retire tous les observateurs
        this.clients = clients; // on met à jour la liste des clients
        for (Client client : clients) { // pour chaque client
            if (client.isNotifie()) // si le client veut être notifié
                addObserver(client); // on l'ajoute à la liste des observateurs
        }
    }

    public void notifierClients() {
        System.out.println("Le magasin a reçu un nouveau téléphone."); // on affiche un message
        setChanged(); // on indique que l'état a changé
        notifyObservers(); // on notifie tous les observateurs
    }
}
```

La Classe Main : 
```java
public class Main {
    public static void main(String[] args) {
        Client alexandra = new Client("Alexandra", true); // on crée un client
        Client baptiste = new Client("Baptiste", true); // on crée un autre client
        Magasin magasin = new Magasin(new Client[] { alexandra, baptiste }); // on crée un magasin avec les clients
        magasin.notifierClients(); // on notifie les clients
        alexandra.setNotifie(false); // on met à jour la notification du premier client
        magasin.setClients(new Client[]{ alexandra, baptiste }); // on met à jour la liste des clients
        magasin.notifierClients(); // on notifie les clients
    }
}
```

L’exécution de la classe Main donne le résultat suivant :
```
Le magasin a reçu un nouveau téléphone.
Baptiste a été notifié(e) par le magasin.
Alexandra a été notifié(e) par le magasin.
Le magasin a reçu un nouveau téléphone.
Baptiste a été notifié(e) par le magasin.
```

Entre deux notifications, Alexandra s'est désabonner des notification du magasin, ce qui fait qu'elle n'a pas été notifié par le magasin lors de la seconde notification.

## 6. Limites et alternatives aux Observables

Depuis **Java 9**, la paire Observer-Observable est considérée comme dépréciée, une meilleur alternative étant les modèles d’écouteurs importées de **java.beans** : PropertyChangeEvent et PropertyChangeListener, plus complet, plus sécurisé et aussi car java.util.Observable n’est pas sérialisable.
Ils sont implémentés de cette manière : 

`import java.beans.PropertyChangeEvent`

`import java.beans.PropertyChangeListener`

Il existe aussi une autre alternative


***

# Sources
https://docs.oracle.com/javase/8/docs/api/java/util/Observable.html
https://refactoring.guru/fr/design-patterns/observer/java/example
https://www.baeldung.com/java-observer-pattern
https://stackoverflow.com/questions/13744450/when-should-we-use-observer-and-observable
https://www.geeksforgeeks.org/java-util-observable-class-java/