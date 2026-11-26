# Stapsgewijze inleiding tot het webframework [Spring MVC]

**De cursus: https://stahe.github.io/nl-springmvc-sept-2026/**

Auteur van alle code en van de cursus: **Claude** (AI van Anthropic), in opdracht van **Serge Tahé**—september 2026.

## Overzicht

Deze cursus is een stapsgewijze gids voor het bouwen van webapplicaties met **Spring MVC** (Spring Boot 4), waarbij de server de HTML-pagina's genereert (**Thymeleaf**-views). Er wordt alleen basiskennis van HTTP, HTML en de programmeertaal Java verondersteld.

Ze bestaat uit twee delen:

- **28 korte voorbeelden**, elk gericht op één enkel concept, ingedeeld in hoofdstukken:

| Hoofdstuk | Inhoud | Voorbeelden |
|---|---|---|
| Controllers, acties, routing | Van de browser naar de actie: routes, antwoorden, redirects, services en dependency injection | 01–06 |
| Het model van de actie | Verzoekparameters: binding, conversie, validatie, POST-verzoeken, eigen binding | 07–12 |
| De view en zijn model | Thymeleaf, templates en fragmenten, helpers, formulieren, validatie, Post/Redirect/Get | 13–21 |
| Internationalisering | een tweetalige applicatie (MessageSource, LocaleResolver) | 22 |
| Gegevensbereiken | singleton-, request- en prototype-beans; cookies | 23 |
| De levenscyclus van een verzoek | servletfilters, interceptors, `@ControllerAdvice`, foutpagina | 24 |
| Authenticatie en autorisatie | Spring Security, JWT-token in een cookie, rollen, CAPTCHA, rate limiting | 25–27 |
| Gelaagde architectuur en gegevenstoegang | Web-/bedrijfs-/DAO-lagen, Spring Data JPA, Hibernate, MySQL, transacties | 28 |

- **Een complete casus**: de applicatie **RdvMedecins** voor het plannen van afspraken bij een medische praktijk. Ze kent drie rollen (beheerder, artsen, patiënten), een agenda, functies voor het boeken en annuleren van afspraken, beheer van artsen en cliënten, het aanmaken van patiëntaccounts, bescherming tegen bots en een interface in het Frans en het Engels. Elk bestand ervan wordt in de cursus toegelicht.

## Broncode

De broncode kan via de cursus worden gedownload. Ze bevat:

- `exemples/`: de 28 voorbeelden, één Maven-module per map;
- `rdvmedecins2-spring-mvc/`: de casus.

## Technologieën

Java 21 · Spring Boot 4.1 (Spring MVC, Spring Security, Spring Data JPA) · Thymeleaf · Hibernate · MySQL 8 (of MariaDB) · Maven (Maven Wrapper) · Bootstrap 5.

## Vereisten

- een JDK 21 (bijv. Eclipse Temurin);
- Visual Studio Code, met de extensies „Extension Pack for Java" en „Spring Boot Extension Pack";
- MySQL 8 (Laragon onder Windows) of MariaDB, voor voorbeeld 28 en de casus;
- curl.

Installatie-instructies voor deze hulpmiddelen staan in de bijlagen van de cursus.

## Een voorbeeld of de casus uitvoeren

```bash
# een voorbeeld (poort 5000), vanuit zijn map
cd examples/01-structure
../mvnw spring-boot:run          # Windows: ..\mvnw spring-boot:run

# de casus (poort 8081), nadat de database is aangemaakt met database/dbrdvmedecins2.sql
cd rdvmedecins2-spring-mvc
./mvnw spring-boot:run           # Windows: mvnw spring-boot:run
```

De eerste keer dat u dit uitvoert, downloadt de Maven Wrapper Maven en vervolgens de bibliotheken: u moet dus verbinding hebben met internet.
