JSF and CDI annotations are automatically supported.

## Scope Annotations

The following annotations can be used to mark the scope of the used Spring beans:

### Spring's default annotations

- [`@org.springframework.web.context.annotation.ApplicationScope`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/context/annotation/ApplicationScope.html) or [`@org.springframework.context.annotation.Scope("application")`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Scope.html)
- [`@org.springframework.web.context.annotation.RequestScope`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/context/annotation/RequestScope.html) or [`@org.springframework.context.annotation.Scope("request")`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Scope.html)
- [`@org.springframework.web.context.annotation.SessionScope`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/context/annotation/SessionScope.html) or [`@org.springframework.context.annotation.Scope("session")`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Scope.html)
- [`@org.springframework.context.annotation.Scope("view")`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/annotation/Scope.html)

### Old JSF Scope annotations (JSF <= 2.1)

- [`@javax.faces.bean.ApplicationScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/bean/ApplicationScoped.html) (mapped to Spring's `application` scope)
- [`@javax.faces.bean.NoneScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/bean/NoneScoped.html) (mapped to Spring's `prototype` scope)
- [`@javax.faces.bean.RequestScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/bean/RequestScoped.html) (mapped to Spring's `request` scope)
- [`@javax.faces.bean.SessionScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/bean/SessionScoped.html) (mapped to Spring's `session` scope)
- [`@javax.faces.bean.ViewScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/bean/ViewScoped.html) (mapped to Joinfaces' `view` scope)

### New JSF Scope annotation (JSF >= 2.2)

-  [`@javax.faces.view.ViewScoped`](https://docs.oracle.com/javaee/7/api/javax/faces/view/ViewScoped.html) (mapped to Joinfaces' `view` scope)

### CDI Annotations

- [`@javax.enterprise.context.ApplicationScoped`](https://docs.oracle.com/javaee/7/api/javax/enterprise/context/ApplicationScoped.html) (mapped to Spring's `application` scope)
- [`@javax.enterprise.context.ConversationScoped`](https://docs.oracle.com/javaee/7/api/javax/enterprise/context/ConversationScoped.html) (mapped to Spring's `session` scope)
- [`@javax.enterprise.context.RequestScoped`](https://docs.oracle.com/javaee/7/api/javax/enterprise/context/RequestScoped.html) (mapped to Spring's `request` scope)
- [`@javax.enterprise.context.SessionScoped`](https://docs.oracle.com/javaee/7/api/javax/enterprise/context/SessionScoped.html) (mapped to Spring's `session` scope)