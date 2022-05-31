Aby zalogować się trzeba wysłać request'a do endpoint'a `/login/`
## Przykładowe dane do request'a
```json
{
    "Content-Type": "application/json",
}
```
```json
{
    "username": "jan@fakelog.cf", // email lub nazwa użytkownika
    "password": "jan123", // hasło użytkownika
    "host": "fakelog.cf", // adres dziennika
    "symbol": "powiatwulkanowy", // symbol szkoły
    "ssl": false // Czy używać https
}
```
## Response zwracane przez api
```json
{
  "students": [
    {
      "id": 4,
      "student_id": 1,
      "student_name": "Jan",
      "student_second_name": "Marek",
      "student_surname": "Kowalski",
      "is_register": true,
      "register_id": 15,
      "kindergarten_register_id": 0,
      "level": 4,
      "symbol": "A",
      "name": null,
      "year": 2018,
      "start": "2018-09-01T00:00:00",
      "end": "2019-08-31T00:00:00",
      "full_name": "4A 2018 - Jan Kowalski",
      "school_id": "123456",
      "school_name": "Publiczna szkoła Wulkanowego nr 1 w fakelog.cf",
      "school_symbol": "powiatwulkanowy",
      "cookies": {
        "idBiezacyDziennik": "15",
        "idBiezacyUczen": "1",
        "idBiezacyDziennikPrzedszkole": "0",
        "biezacyRokSzkolny": "2018"
      },
      "headers": {}
      "semesters": [
        {
          "number": 1,
          "level": 4,
          "start": "2018-09-01T00:00:00",
          "end": "2019-01-31T00:00:00",
          "class_id": 1,
          "unit_id": 6,
          "current": false,
          "id": 15
        }
      ]
    },
  ], // lista uczniów
  "session_data": "1A2B3C4D5E6F7G8H9I0J" // zaszyfrowane dane sesji
  "host": "fakelog.cf" // adres dziennika
  "ssl": false // Czu używać https
}
```