## http://localhost:8011/search/:country
### Opis 
Aplikacja zwraca listę z danymi dla podanego kraju dla całego okresu.
### Opis działania: 

Odpowiedź:
```
[
   {
        "Country": "theCountry",
        "CountryCode": "theCountryCode",
        "Confirmed": numberOfConfirmed,
        "Deaths": numberOfDeaths,
        "Recovered": numberOfRecovered,
        "Active": NumberOfActive,
        "Date": "theDate"
    }
]
```