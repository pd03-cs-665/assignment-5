
| CS-665       | Software Design & Patterns |
|--------------|----------------------------|
| Name         | Laya Dang                  |
| Date         | 12/01/2026                 |
| Course       | Fall 2026                  |
| Assignment # | 5                          |

# Assignment Overview

This assignment identifies a design pattern that can be found in the [Spring framework](https://github.com/spring-projects/spring-framework/tree/main) source code.

# GitHub Repository Link

https://github.com/pd03-cs-665/assignment-5

# Examining the Code

> Identify the class or interface that plays a specific role in the design pattern. For example, if the design pattern is the "Strategy" pattern, identify which class plays the role of the context, which class plays the role of the strategy, etc.

In the `spring-context` package, the application context contains an example of the **Observer design pattern** through the application event publisher and application listener. This design is allows different application events within the framework to get broadcasted to various components, without concern of how other components would react and affect each other.

- **Subject**: The [`ApplicationEventPublisher.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/ApplicationEventPublisher.java) is the subject interface. It is a functional interface, meaning this interface contains exactly one abstract method, `publishEvent(ApplicationEvent event)`, used to notify observers.

- **Concrete subject**: The concrete subject is expected to be implemented by users using the Spring framework for custom components that needs to notify observers of an event.
  - An example found in Spring's unit tests is this [`TestBrokerMessageHandler`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-messaging/src/test/java/org/springframework/messaging/simp/broker/BrokerMessageHandlerTests.java#L147) class that mocks a message broker that would notify message consumers.

- **Observer**: The [`ApplicationListener.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/ApplicationListener.java) interface is the observer. It is also a functional interface with one abstract method, `onApplicationEvent(ApplicationEvent event)` to define what the observer would do on receiving a message from the subject.

- **Concrete observer**: One example of a concrete observer is the [`ResourceUrlProvider.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/resource/ResourceUrlProvider.java#L143) in Spring MVC, which handles how a Spring web application displays static resources. Here, the observer expects a `ContextRefreshedEvent` event type and updates the resource handlers once notified.
  - This event is published in the abstract base class [`AbstractApplicationContext`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L1006) when the application performs a refresh.

> Describe the collaboration between the roles as found in the source code. For example, if the "Strategy" pattern is used, describe how the context class delegates the actual implementation of an algorithm to the strategy class.

The observer pattern that the Spring framework here diverges slightly from the traditional observer pattern -- the subject is not responsible for maintaining the list of observers (and the methods to add/remove them), but that responsibility is further abstracted to the [`SimpleApplicationEventMulticaster`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/event/SimpleApplicationEventMulticaster.java) class to handle. This design choice is mostly because the application event class is already abstracted, and observers should only be notified on events that it is interested (ex. concrete observer `ResourceUrlProvider` is only interested in the `ContextRefreshedEvent` events).

The main benefits of the observer pattern still stands even with this abstraction, however, as the event listeners (observers) are still decoupled both from how other listeners react to the events and how the events are published. The concrete observer `ResourceUrlProvider` has no concern on when and how `ContextRefreshedEvent` occurs, but only listens when a Spring component publishes this type of event.

> Identify where another class can be easily added and describe why it is useful to do so. For example, if the design pattern is the "Observer" pattern, identify where another observer class can be added and explain why it is easy and useful to add another observer class to the project.

Additional observers can easily be added with no effect to the existing subject and observers, since it will only need to extend from the existing `ApplicationListener` interface. Because event subscription is automatically handled based on what event type `onApplicationEvent` method requires. For example, if we want a special log for when `ContextRefreshedEvent` occurs, we can add a new class:

```java
public class AnotherContextRefreshListener implements ApplicationListener<ContextRefreshedEvent> {

    @Override
    public void onApplicationEvent(ContextRefreshedEvent event) {
        logger.info("CONTEXT REFRESHED!!!")
    }

}
```

# UML Diagram

![uml](./uml/uml.svg)
