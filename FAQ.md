### 1. How to upgrade primefaces themes to 1.0.10?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/161)

### 2. How to configure phase-listener?

[Answer here.](https://github.com/joinfaces/joinfaces/issues/174)

### 3. Is it possible to configure more than one joinfaces starters?

Yes, but you **must** use **only one** servlet container and **one** jsf implementation per application.
Unfortynately, jsf component libraries are not fully compatible. That's why joinfaces have so many [starters].(https://github.com/joinfaces/joinfaces/wiki/JSF-Spring-Boot-Starters)