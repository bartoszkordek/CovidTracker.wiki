## Punkty do zrealizowania:

+1. mikroserwisy (Java, Spring Boot)\
+2. konteneryzacja (Docker)\
-3. security enforcement and testing (Spring Security, testy jednostkowe/integracyjne czy manualne?)\
-4. performance tracking and monitoring (Prometheus?)\
-5. performance, resiliency and end2end tests (end2end soap ui/jmeter)\
6. Chaos testing (Chaos monkey, raczej się nie uda)\
-7. containers orchestration and scalability (Kubernetes, problem z Eureką/reverse proxy?)\
+8. log processing, auditing and alerting (ELK)\
?9. discoverability and runtime reconfiguration (znajdowanie w inny sposób niż IP, Docker Swarm?)\
10. stream and batch data processing (Apache Spark)

(`+` zrealizowane, `-` do zrobienia, `?` być może do zrobienia)

## Podział prac:

#### Grzegorz:
- ~~Zipkin/Sleuth (4?)~~
- ~~ELK? (8)~~
- covid19apicom-listener microservice

#### Bartosz:
- ~~ELK? (8)~~
- CRUD user
- Postman e2e (5)
- tracking-narrative microservice
- local-covid microservice ?

#### Marcin:
- Docker swarm (7 + 9?)
- Prometheus (4)
- JMeter obczaić
- Github actions (opcjonalnie)
- local-covid microservice ?