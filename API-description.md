## http://localhost:8011/search/countries
### Opis 
Zwraca listę dostępnych krajów jakie obsługuje aplikacja.\
### Opis działania: 
1. Wysłanie zapytania metodą GET pod url: http://localhost:8011/search/countries
1. Serwis **search ** odbiera powyższe zapytanie i wysyła zapytania do serwisów nasłuchujących na poniższe api:
   * https://api.covid19api.com/countries
   * https://api.covid19tracking.narrativa.com/api/countries
1. Serwis **search ** oczekuje na odpowiedzi. Po przekroczeniu limitu czasu ignoruje odpowiedź z danego serwisu nasłuchującego.
1. Po otrzymaniu odpowiedzi serwis **search ** łączy/scala otrzymane odpowiedz eliminując powtórzenia.
1. Wysłanie odpowiedzi do klienta

## http://localhost:8011/search/:country
### Opis 
Aplikacja zwraca dane dla podanego kraju - dla całego okresu.\
### Opis działania: 
