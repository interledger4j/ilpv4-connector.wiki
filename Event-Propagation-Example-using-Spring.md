## Overview
The Java Connector relies upon a Guava [EventBus](https://github.com/google/guava/wiki/EventBusExplained) for all "event" propagations in the runtime (i.e., events are propagated only inside of the JVM to any registered listeners). 

However, [Spring also has an event system](https://www.baeldung.com/spring-events). Though it is currently unused in the Connector, this page provides an example of how it might work:

## Example

```java
  /**
     * If an AccountManager is present in the system running this routing service, then this service can react to those
     * events by updating the routing table.
     *
     * @param accountAddedEvent
     */
    @EventListener(condition = "#event.name == T(com.sappenin.interledger.ilpv4.connector.events.AccountAddedEvent).NAME")
    public void handleAccountAdded(AccountAddedEvent accountAddedEvent) {


    }

    /**
     * If an AccountManager is present in the system running this routing service, then this service can react to those
     * events by updating the routing table.
     *
     * @param accountRemovedEvent
     */
    @EventListener(
      condition = "#event.name == T(com.sappenin.interledger.ilpv4.connector.events.AccountRemotedEvent).NAME"
    )
    public void handleAccountRemoved(AccountRemovedEvent accountRemovedEvent) {
      System.out.println("Handling generic event (conditional).");
    }
```