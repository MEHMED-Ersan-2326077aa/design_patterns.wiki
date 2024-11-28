# Bienvenue sur notre Wiki Design Patterns

Ce site explore les patterns de conception logiciels, avec des explications claires et des exemples concrets. Plongez dans les détails des patterns tels que l'Observateur et le Décorateur, et découvrez comment ils améliorent la flexibilité et la modularité de vos projets.

[Commencer](#)

---

## **Design Patterns : Observateur et Décorateur**

Bienvenue sur ce wiki consacré aux deux patterns de conception essentiels : **Observateur** et **Décorateur**. Ces outils puissants permettent d’améliorer la modularité et la flexibilité de vos applications logicielles.

---

## **Observateur**

### Qu’est-ce que le pattern Observateur ?

Le **pattern Observateur** est un patron comportemental permettant de créer une relation "un-à-plusieurs". Lorsqu’un objet principal (le Sujet) subit une modification d’état, il en informe automatiquement tous les objets dépendants (les Observateurs).

## Illustration
![Diagramme Observateur](https://www.ionos.fr/digitalguide/fileadmin/_processed_/8/c/csm_representation-graphique-de-observer-pattern-uml_540069b438.webp)

### Description

Ce pattern est souvent utilisé dans :
- Les systèmes de notifications (e-mails, alertes push).
- Les interfaces graphiques où des éléments visuels dépendent d’un même état.
- Les applications météo, où un changement de prévision est propagé automatiquement à différents dispositifs.

Le Sujet central gère l’état principal et notifie les Observateurs dès qu’un changement se produit.

### Fonctionnement

1. **Le Sujet** : Maintient un état et une liste d’Observateurs à informer.
2. **L’Observateur** : Définit comment réagir lorsqu’un changement est détecté.
3. **Les Observateurs Concrets** : Effectuent des actions spécifiques, comme afficher une notification ou actualiser une interface.

### Avantages
- Synchronisation automatique entre le Sujet et les Observateurs.
- Faible couplage entre les composants.
- Modularité : les Observateurs peuvent être ajoutés ou retirés à tout moment.

### Inconvénients
- Risque de surcharge en cas de modifications fréquentes dans le Sujet.
- La gestion d’un grand nombre d’Observateurs peut compliquer le système.

### Exemple avec du Java
```// La classe de base EventManager gère les abonnements et les notifications.
class EventManager {
    private Map<String, List<EventListener>> listeners = new HashMap<>();

    public void subscribe(String eventType, EventListener listener) {
        listeners.putIfAbsent(eventType, new ArrayList<>());
        listeners.get(eventType).add(listener);
    }

    public void unsubscribe(String eventType, EventListener listener) {
        List<EventListener> users = listeners.get(eventType);
        if (users != null) {
            users.remove(listener);
        }
    }

    public void notify(String eventType, String data) {
        List<EventListener> users = listeners.get(eventType);
        if (users != null) {
            for (EventListener listener : users) {
                listener.update(data);
            }
        }
    }
}

// La classe Shop gère la logique métier d'une boutique.
class Shop {
    public EventManager events;
    private List<String> cart = new ArrayList<>();

    public Shop() {
        events = new EventManager();
    }

    public void addItemToCart(String item) {
        cart.add(item);
        events.notify("itemAdded", item);
    }

    public void checkout() {
        events.notify("checkout", "Checkout initiated with " + cart.size() + " items.");
        cart.clear();
    }
}

// Interface pour les souscripteurs (listeners).
interface EventListener {
    void update(String eventData);
}

// Souscripteur pour enregistrer les événements dans un fichier de journal.
class LogEventListener implements EventListener {
    private String logFile;

    public LogEventListener(String logFile) {
        this.logFile = logFile;
    }

    @Override
    public void update(String eventData) {
        System.out.println("Logging to " + logFile + ": " + eventData);
        // Simulation d'écriture dans un fichier.
    }
}

// Souscripteur pour envoyer des alertes par e-mail.
class EmailNotificationListener implements EventListener {
    private String email;

    public EmailNotificationListener(String email) {
        this.email = email;
    }

    @Override
    public void update(String eventData) {
        System.out.println("Sending email to " + email + ": " + eventData);
        // Simulation d'envoi d'e-mail.
    }
}

// Classe principale pour configurer la boutique et les abonnements.
public class Main {
    public static void main(String[] args) {
        Shop shop = new Shop();

        // Ajout d'un souscripteur pour enregistrer les événements.
        LogEventListener logListener = new LogEventListener("shop.log");
        shop.events.subscribe("itemAdded", logListener);
        shop.events.subscribe("checkout", logListener);

        // Ajout d'un souscripteur pour les notifications par e-mail.
        EmailNotificationListener emailListener = new EmailNotificationListener("admin@shop.com");
        shop.events.subscribe("checkout", emailListener);

        // Exemple d'utilisation de la boutique.
        shop.addItemToCart("Laptop");
        shop.addItemToCart("Smartphone");
        shop.checkout();
    }
}
```

---

## **Décorateur**

### Qu’est-ce que le pattern Décorateur ?

Le **pattern Décorateur** est un patron structurel permettant d’ajouter dynamiquement des fonctionnalités à un objet existant, tout en respectant son interface. Chaque fonctionnalité supplémentaire est encapsulée dans un "décorateur" qui enveloppe l’objet d’origine.

## Illustration
![Diagramme Observateur](https://blog.cellenza.com/wp-content/uploads/2014/07/schema-heritage2.jpg)

### Description

Ce pattern est particulièrement utile pour :
- Étendre les fonctionnalités d’un objet sans modifier son code.
- Combiner dynamiquement plusieurs options ou comportements.

Exemple : un système de commandes où un café de base peut être enrichi de lait, de sucre ou d’arômes supplémentaires.

### Fonctionnement

1. **Composant** : Définit les opérations de base d’un objet.
2. **Composant Concret** : L’objet d’origine auquel on ajoute des fonctionnalités.
3. **Décorateur** : Enveloppe l’objet pour ajouter de nouvelles fonctionnalités.
4. **Décorateurs Concrets** : Ajoutent des comportements spécifiques, comme un supplément ou une option.

Chaque décorateur peut être empilé dynamiquement pour modifier ou enrichir les fonctionnalités d’un objet.

### Avantages
- Flexibilité pour ajouter des fonctionnalités à la volée.
- Réduit la prolifération de sous-classes.
- Respecte le principe de responsabilité unique.

### Inconvénients
- Augmentation du nombre de classes dans le projet.
- Peut devenir complexe à gérer si les décorateurs s’empilent de manière excessive.

---

## **Liens et Références**

- [Observer](https://refactoring.guru/design-patterns/observer)
- [Décorateur](https://refactoring.guru/design-patterns/decorator)

### **Groupe**
- ALLASIO Maxime
- EGEA Allan
- MEHMED Ersan
- SEBAA Ayrton
- THÉLU Nathan
