Welcome to the CovidTracker wiki!

Lista dostępnych API
| Metoda | URL | Opis | Opis szczegółowy | Status | Priorytet |
| --- | --- | --- | --- | --- | --- |
|`POST` | `localhost:8011/account/users` | Stwórz nowego użytkownika| --- |Zrealizowano w podstawowym zakresie | 1 |
|`GET` | `localhost:8011/account/users/:id` | Zwróć użytkownika o podanym ID | --- | _**Do zrobienia**_ | 1 |
|`PUT` | `localhost:8011/account/users/:id` | Edytuj użytkownika o podanym ID | --- | _**Do zrobienia**_ | 1 |
|`DELETE` | `localhost:8011/account/users/:id` | Usuń użytkownika o podanym ID | --- | _**Do zrobienia**_ | 1 |
|`POST` | `localhost:8011/account/login` | Zaloguj się | --- |Zrealizowano w podstawowym zakresie | 1 |
|`GET` | `localhost:8011/search/countries` | Zwraca listę dostępnych krajów jakie obsługuje aplikacja | [Link](https://github.com/bartoszkordek/CovidTracker/wiki/search-countries) |_**Do zrobienia**_ | 1 |
|`GET` | `localhost:8011/search/:country` | Aplikacja zwraca listę z danymi dla podanego kraju dla całego okresu. | [Link](https://github.com/bartoszkordek/CovidTracker/wiki/search-:country) |_**Do zrobienia**_ | 3 |
|`GET` | `localhost:8011/search/:country/total` | Aplikacja zwraca całkowitą liczbę przypadków zachorowań dla podanego kraju dla całego okresu | [Link](https://github.com/bartoszkordek/CovidTracker/wiki/-search-:country-total) |_**Do zrobienia**_ | 1 |
|`GET` | `localhost:8011/search/:country/total?from=date1&to=date2` | Aplikacja zwraca całkowitą liczbę przypadków zachorowań dla podanego kraju z podanego okresu | --- |_**Do zrobienia**_ | 1 |
|`GET` | `localhost:8011/search/:country/deaths` | Aplikacja zwraca całkowitą liczbę zgonów dla podanego kraju dla całego okresu | --- |_**Do zrobienia**_ | 2 |
|`GET` | `localhost:8011/search/:country/deaths?from=date1&to=date2` | Aplikacja zwraca całkowitą liczbę zgonów dla podanego kraju z podanego okresu | --- |_**Do zrobienia**_ | 2 |
|`GET` | `localhost:8011/search/:country/recovered` | Aplikacja zwraca całkowitą liczbę wyzdrowień dla podanego kraju dla całego okresu | --- |_**Do zrobienia**_ | 2 |
|`GET` | `localhost:8011/search/:country/recovered?from=date1&to=date2` | Aplikacja zwraca całkowitą liczbę wyzdrowień dla podanego kraju z podanego okresu | --- |_**Do zrobienia**_ | 2 |


1. Data podana w formacie yyyy-MM-dd (np. 2020-12-31).
1. Państwo podane w kodzie trzyliterowym (np. pol dla Polski, patrz [link](https://abbreviations.yourdictionary.com/articles/country-abbreviations.html?fbclid=IwAR0BPOxHdyA3N1LMzNfPxSOtop4KHPuYal-GYOLUIEmxB7cwW18iM5w_R1w)).
1. API dla poszczególnych mikroserwisów nasłuchujących na zewnętrznych API jest identyczne jak powyższe (z pominięciem ścieżek zaczynających się od `account`).
1. Odpowiedzi zwracane przez poszczególne mikroserwisy nasłuchujące powinny podążać za jednym schematem.