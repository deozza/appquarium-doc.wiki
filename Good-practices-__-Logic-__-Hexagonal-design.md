# Good practices for the business logic : the hexagonal design

## Definition

## Benefits

* low dependencies to a framework : the business logic is independent of the framework and the data layer. All the specific packages relative to a framework is used in the adapters. In the eventuality of a change of framework, you would need to simply import the business logic and make some changes in the adapter to make it work again.
* low dependencies between classes : a class has only access to its lower abstraction layer
* reusability : a same service and adapter could be used by multiple use cases on multiple pages
* organization : each class has its role in the process, and they are stored in the folder according to its scope

## How it works

### Page

A Page is in the higher level of abstraction. It is where a user perform actions and their result are showed.

A Page has only access to UseCase classes.

### Use case

A UseCase represents an action performed by a user in a Page. It does not execute the logic itself, it calls Service functions t 

It must return a `Result` object to the Page.

A Page has only access to Service classes

### Service

A Service represents a small action required by a UseCase.

It must returns either an array of `Error` objects if the action is failed, either any other valid type that would means the action was successful (a boolean, a string, an Entity object, ... )

A Service could have access to an Adapter class if it needs to fetch or send data from another app (DB, API, ...).

### Adapter

An Adapter is a class that enables a connexion from the app to another one, in order to fetch or send data to it. 

It's only in the Adapter particular packages dependent of the framework could be used to perform these actions.

Adapter must be switchable if needed. For example, if the data layer switches from a custom API to Firebase, you must be able to switch to a Firebase Adapter without impacting the other layers.

An Adapter must return an `Error` object if the action failed, or another useful type (boolean, string, int, object, array) if it was successful.

### Entity

An Entity is the object representation of a ressource used in a Service. It helps to statically type check the ressources used in the app.