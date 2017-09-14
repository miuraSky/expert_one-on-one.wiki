## The .Net Challenge
  Avoid Context discredit, .Net is more clear with "metadata attributes"
  ````
  [Transaction(TransactionOption.Required)]
  public class MyComponent: ServicedComponent, MyInterface {
      
      public void myMethod(long objectIdentifier) {
      }
  }
  ````
## Web Services
  - XML-based web services
  - http(SOAP)
  - RMI

## Valuable features of lightweight container
  1. Granularity. Define objects of arbitrary granularity
  2. Encapsulation. To interfaces rather than classes, to conceal the dependencies of classes
  3. Deployment. WAR and JAR is simple than EAR
  4. Separation between contract and implementation
  5. Dependence a particular context
  6. Having no observable state

## Stateless Session Beans(SLSBs)
  > Persistence should not be tied to any container.With O/R mapping: java is java, SQL is SQL
  - Declarative Transaction Management
  - Remote
  - Cluster
  - Thread management
  - Resource Pooling(Database connection)

## Summary
  EJB has clearly failed in some areas
  - Persistence. Even Hibernate is better than EJB
  - Productivity. In practice it adds many speed humps of its own
  - Testability. EJB application are much harder test than they should be because they are to tightly coupled to 
    the EJB container

  EJB has done well in some areas
  - Stateless Session beans perform well and are highly scalable in a clustered environment
  - CMT declarative transaction management is deservedly popular and delivers real simplification
  - SLSBs with remote interfaces provide a very good solution for distributed applications build with RMI
  - EJB has provided a standard way to separate interface from implementation of business objects
  






  


