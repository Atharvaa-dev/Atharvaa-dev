# Hi, I’m Atharv Halam

I’m an IT student in Mumbai looking for my first **Java backend developer** role. I build REST APIs with Spring Boot and test what happens when people use them at the same time.

[LinkedIn](https://www.linkedin.com/in/atharv-halam-618b17366/) · [Portfolio](https://portfolio-atharvaa1.vercel.app/) · [Java code samples](#java-code-samples)

## Featured project · [Kova Roasters](https://github.com/Atharvaa-dev/kova-roasters)

<a href="https://kova-roasters.onrender.com/"><img align="right" width="38%" src="https://raw.githubusercontent.com/Atharvaa-dev/kova-roasters/main/docs/screenshots/storefront.jpg" alt="Kova Roasters café storefront. Open the live demo."></a>

I built a café app where customers customize drinks in 3D, place orders and reserve tables. Baristas follow incoming orders on a live kitchen display.

**Java 21 · Spring Boot · Spring Data JPA · MySQL · React · Three.js**

[Try the live demo](https://kova-roasters.onrender.com/) · [Explore the architecture](https://github.com/Atharvaa-dev/kova-roasters#architecture) · [View the source](https://github.com/Atharvaa-dev/kova-roasters)

The demo uses an in-memory H2 database and can take a few minutes to wake up. Use sample details.

<br clear="right">

### Java code samples

**What happens when two customers order the last cortado?** I wrote a [JUnit integration test](https://github.com/Atharvaa-dev/kova-roasters/blob/a4dfbf869ba9a228cf758f5c0c2f64ab9e8c0d13/src/test/java/com/kovaroasters/cafe/integration/ConcurrencyIntegrationTest.java#L107-L137) that starts both checkouts together. One order succeeds. The other customer gets `409 Conflict` and keeps the item in their cart. The test then tries to cancel the winning order twice and checks that only one unit returns to stock.

| Problem | How I handled it |
| --- | --- |
| Overselling stock | [Checkout](https://github.com/Atharvaa-dev/kova-roasters/blob/a4dfbf869ba9a228cf758f5c0c2f64ab9e8c0d13/src/main/java/com/kovaroasters/cafe/service/OrderService.java#L66-L126) locks products in a consistent order and recalculates prices inside the transaction. |
| Double bookings | [Reservations](https://github.com/Atharvaa-dev/kova-roasters/blob/a4dfbf869ba9a228cf758f5c0c2f64ab9e8c0d13/src/main/java/com/kovaroasters/cafe/service/ReservationService.java#L74-L108) lock the time slot before checking table availability, even for the first booking of the day. |
| Kitchen tickets for failed orders | [The event listener](https://github.com/Atharvaa-dev/kova-roasters/blob/a4dfbf869ba9a228cf758f5c0c2f64ab9e8c0d13/src/main/java/com/kovaroasters/cafe/service/OrderEventPublisher.java#L69) sends updates only after the database commits. [The rollback test](https://github.com/Atharvaa-dev/kova-roasters/blob/a4dfbf869ba9a228cf758f5c0c2f64ab9e8c0d13/src/test/java/com/kovaroasters/cafe/integration/OrderEventIntegrationTest.java#L30) checks what customers receive. |

I use Docker and [GitHub Actions](https://github.com/Atharvaa-dev/kova-roasters/actions) to build the app and run tests against MySQL and Redis.

## Also built · [Smart Campus](https://github.com/Atharvaa-dev/smart-campus-management)

I used Node.js, Express and SQL to build a student portal that matches assignments to each student’s course and semester. Administrators can record attendance and publish campus-wide updates.
