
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

# Observer Pattern

## Examining the Code

> Identify the class or interface that plays a specific role in the design pattern. For example, if the design pattern is the "Strategy" pattern, identify which class plays the role of the context, which class plays the role of the strategy, etc.

In the `spring-context` package, the application context contains an example of the **Observer design pattern** through the application event publisher and application listener. This design is allows different application events within the framework to get broadcasted to various components, without concern of how other components would react and affect each other.

- **Subject**: The [`ApplicationEventPublisher.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/ApplicationEventPublisher.java) is the subject interface. It is a functional interface, meaning this interface contains exactly one abstract method, `publishEvent(ApplicationEvent event)`, used to notify observers.

- **Concrete subject**: The concrete subject is expected to be implemented by users using the Spring framework for custom components that needs to notify observers of an event.
  - An example found in Spring's unit tests is this [`TestBrokerMessageHandler`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-messaging/src/test/java/org/springframework/messaging/simp/broker/BrokerMessageHandlerTests.java#L147) class that mocks a message broker that would notify message consumers.

- **Observer**: The [`ApplicationListener.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/ApplicationListener.java) interface is the observer. It is also a functional interface with one abstract method, `onApplicationEvent(ApplicationEvent event)` to define what the observer would do on receiving a message from the subject.

- **Concrete observer**: One example of a concrete observer is the [`ResourceUrlProvider.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/resource/ResourceUrlProvider.java#L143) in Spring MVC, which handles how a Spring web application displays static resources. Here, the observer expects a `ContextRefreshedEvent` event type and updates the resource handlers once notified.
  - This event is published in the abstract base class [`AbstractApplicationContext`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L1006) when the application performs a refresh.

> Describe the collaboration between the roles as found in the source code. For example, if the "Strategy" pattern is used, describe how the context class delegates the actual implementation of an algorithm to the strategy class.

The observer pattern that the Spring framework here diverges slightly from the traditional observer pattern -- the subject is not responsible for maintaining the list of observers (and the methods to add/remove them), but that responsibility is further abstracted to the [`SimpleApplicationEventMulticaster`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/event/SimpleApplicationEventMulticaster.java) class to handle. This design choice is mostly because the application event class is already abstracted, and observers should only be notified on events that it is interested (ex. concrete observer `ResourceUrlProvider` is only interested in the `ContextRefreshedEvent` events. See the [Template pattern](#template-pattern) write-up for an example of when this event happens.).

The main benefits of the observer pattern still stands even with this abstraction, however, as the event listeners (observers) are still decoupled both from how other listeners react to the events and how the events are published. The concrete observer `ResourceUrlProvider` has no concern on when and how `ContextRefreshedEvent` occurs, but only listens when a Spring component publishes this type of event.

> Identify where another class can be easily added and describe why it is useful to do so. For example, if the design pattern is the "Observer" pattern, identify where another observer class can be added and explain why it is easy and useful to add another observer class to the project.

Additional observers can easily be added with no effect to the existing subject and observers, since it will only need to extend from the existing `ApplicationListener` interface. Further, event subscription is automatically handled based on what event type `onApplicationEvent` method requires. For example, if we want a special log for when `ContextRefreshedEvent` occurs, we can add a new class:

```java
public class AnotherContextRefreshListener implements ApplicationListener<ContextRefreshedEvent> {

    @Override
    public void onApplicationEvent(ContextRefreshedEvent event) {
        logger.info("CONTEXT REFRESHED!!!")
    }

}
```

## UML Diagram

![uml](./uml/observer/uml.svg)

# Decorator Pattern

## Examining the Code

> Identify the class or interface that plays a specific role in the design pattern. For example, if the design pattern is the "Strategy" pattern, identify which class plays the role of the context, which class plays the role of the strategy, etc.

In the `spring-web` package, the web server uses the **Decorator design pattern** to extend functionalities for handling web requests.

- **Component Interface**: The common interface that both the decorator and the base object is the [`WebHandler.java`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/server/WebHandler.java#L24) interface. It defines only one function `handle()` for handling the web server exchange.

- **Concrete Component**: There are a couple of concrete implementations of the `WebHandler` interface. One example is the [`ResourceWebHandler`](https://github.com/spring-projects/spring-framework/blob/main/spring-webflux/src/main/java/org/springframework/web/reactive/resource/ResourceWebHandler.java), which in its implementation of `handle()`, reads the request headers and media type.

- **Decorator**: The decorator class is the [`WebHandlerDecorator`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/server/handler/WebHandlerDecorator.java), which implements from the `WebHandler` interface. Further, it is initalized with a `WebHandler`object. Both these details are key parts of this design pattern, as the decorator should add new behavior and not modify current ones. In the source code, the `handle()` function directly calls the delegate.

- **Concrete Decorator**: One example of a concrete class that extends from `WebHandlerDecorator` is the [`ExceptionHandlingWebHandler`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/server/handler/ExceptionHandlingWebHandler.java). This decorator adds additional exception management to the exisiting web-handling functionality. In it's implementation, it calls the parent's handle function `super.handle()`, but it is wrapped around a try-catch block.

> Describe the collaboration between the roles as found in the source code. For example, if the "Strategy" pattern is used, describe how the context class delegates the actual implementation of an algorithm to the strategy class.

The main intent of using the decorator pattern in this context is to add additional behavior to `WebHandler` without having to modify the original code. Because both the decorator and the component share the same interface, the decorator can keep a reference of what the original `handle()` function can be -- we can see that in the concrete decorator, it still calls `super.handle()` to make sure the actual handling behavior does not change.

This relationship also means the decorator is only responsible for the additional behavior it is adding, and it does not matter how the concrete component behaviors (i.e. `ExceptionHandlingWebHandler` can work with `ResourceWebHandler` or any other `WebHandler` types). This allows for chaining, meaning one original concrete WebHandler object can have multiple decorators added, such as in here in [`WebHttpHandlerBuilder`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-web/src/main/java/org/springframework/web/server/adapter/WebHttpHandlerBuilder.java#L417) where one handler has two decorators added, while still maintained as the same object.

> Identify where another class can be easily added and describe why it is useful to do so. For example, if the design pattern is the "Observer" pattern, identify where another observer class can be added and explain why it is easy and useful to add another observer class to the project.

Any future decorators can be extended from the `WebHandlerDecorator` class without impacting the `WebHandler` source code nor other existing decorators. For example, we can create a decorator that logs whenever a request is handled:

```java
public class SomeLoggingWebHandler extends WebHandlerDecorator {
	public SomeLoggingWebHandler(WebHandler delegate) {
		super(delegate);
	}

	@Override
	public Mono<Void> handle(ServerWebExchange exchange) {
        logger.info("HANDLING THE EXCHANGE!!!");
        return super.handle(exchange);
	}
}
```

We would want to create this decorator instead of modifying the `WebHandler` source code directly, as it could create unintentional side-effects, and we might not want to have this behavior exist in all `WebHandler`s. We could create another concrete class with the `WebHandler` interface, but that would require changing the type of all existing `WebHandler`s. This design pattern allows us to extend the original functionality without impacting existing code, following the open/closed principle.

## UML Diagram

![uml](./uml/decorator/uml.svg)

# Template Pattern

## Examining the Code

> Identify the class or interface that plays a specific role in the design pattern. For example, if the design pattern is the "Strategy" pattern, identify which class plays the role of the context, which class plays the role of the strategy, etc.

The abstract base class `AbstractApplicationContext` defines a template for the [`refresh()`](https://github.com/spring-projects/spring-framework/blob/fe4f1859749febef72762b4b86e1ffff5d2d989c/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L571) method using the **Template design pattern**.

- **Abstract Class**: The abstract class that contains a template is the [`AbstractApplicationContext`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java) class. Specifically, the `refresh()` method contains a template with the steps:
  - `prepareRefresh()`
  - `prepareBeanFactory(beanFactory)`
  - (Optional) `postProcessBeanFactory(beanFactory)`
  - `initMessageSource()`
  - `initApplicationEventMulticaster()`
  - (Optional) `onRefresh()`
  - `registerListeners()`
  - `finishBeanFactoryInitialization(beanFactory)`
  - `finishRefresh()`
    - Sidenote: This method calls `publishEvent()` to notify listeners, discussed in the [Observer pattern](#observer-pattern) section of this assignment.

  The optional steps are defined in the class, but does nothing by default. This allows the subclasses to implement these steps to execute in the order it is called. Further, the template method also defines shared error handling steps:
  - `destroyBeans()`
  - `cancelRefresh(ex)`

- **Concrete Class**: The `AbstractApplicationContext` class is extended by concrete class [`GenericApplicationContext`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/support/GenericApplicationContext.java), which is able to call `refresh()` to run through the pre-defined steps (in order).
  - The abstract class is also further abstracted a couple times (to `AbstractRefreshableApplicationContext`,then `AbstractRefreshableConfigApplicationContext`, then `AbstractXmlApplicationContext`) and finally to concrete class [`ClassPathXmlApplicationContext`](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/support/ClassPathXmlApplicationContext.java), which does call [`refresh()` on initalization](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/support/ClassPathXmlApplicationContext.java#L191).

> Describe the collaboration between the roles as found in the source code. For example, if the "Strategy" pattern is used, describe how the context class delegates the actual implementation of an algorithm to the strategy class.

The concrete classes and the abstract base class `AbstractApplicationContext` interact by allowing subclasses to call the `refresh()` method to run through the already fixed algorithm required for performing a refresh, while also allowing flexibility to define optional steps if needed. This interaction is somewhat reminiscent of the Facade design pattern, as concrete classes are able to call `refresh()` without concern over what the exact details of what refreshing does.

> Identify where another class can be easily added and describe why it is useful to do so. For example, if the design pattern is the "Observer" pattern, identify where another observer class can be added and explain why it is easy and useful to add another observer class to the project.

Another concrete class of `AbstractApplicationContext` can be added and therefore can call the `refresh()` template method. This allows all application contexts to standardized how refresh happens, but the optional steps can still be implemented for flexibility. For example, we could implement a new context:

```java

public class LoggingApplicationContext extends AbstractApplicationContext {
	@Override
	protected void onRefresh() {
		logger.info("I AM REFRESHING!!!")
	}
}

```

The above class could still call refresh, with the custom `onRefresh()` method happening between `initApplicationEventMulticaster()` and `registerListeners()` -- both steps that this subclass has no concern over.

## UML Diagram

![uml](./uml/template/template.svg)

