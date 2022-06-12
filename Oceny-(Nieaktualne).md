Aby uzyskać oceny ucznia należy wysłać request'a do endpoint'a `uonetplus-uczen/grades/`
## Przykładowe dane do request'a
```json
{
    "Content-Type": "application/json"
}
```
```json
{
  "host": "fakelog.cf", // adres dziennika
  "symbol": "powiatwulkanowy", // symbol szkoły
  "school_id": "123456", // id szkoły
  "ssl": false, // Czy używać https
  "headers": {
    "Accept": "*/*",
    "Accept-Encoding": "gzip, deflate, br",
    "Connection": "keep-alive",
    "X-V-AppVersion": "18.07.0003.31856",
    "X-V-AppGuid": "2w68d2SFGn2asfa4Dq3easd",
    "X-V-RequestVerificationToken": "bEPLmxF4RrLeaAGdQev%safs5dase3"
  }, // headersy do requesta do dziennika
  "student": {
    "idBiezacyDziennik": "15",
    "idBiezacyUczen": "1",
    "idBiezacyDziennikPrzedszkole": "0",
    "biezacyRokSzkolny": "2018"
  }, // dane ucznia
  "session_data": "1A2B3C4D5E6F7G8H9I0J", // zaszyfrowane dane sesji
  "payload": {"okres": 16}, // id semestru
}
```
## Response zwracane przez api
```json
{
  "is_average": true, // czy dziennik pokazuje średnią ocen
  "is_points": true, // czy pokazuje punkty
  "subjects": [
    {
      "name": "Zajęcia z wychowawcą", // nazwa przedmiotu
      "visible_subject": false, // czy jest to widoczny przedmiot
      "position": 0, // pozycja przedmiotu
      "average": 4.13, // średnia z przedmiotu
      "proposed_grade": "4", // proponowana końcowa ocena
      "fianl_grade": null, // końcowa ocena
      "proposed_points": "1", // proponowana końcowa ocena punktowa
      "final_points": "2", // końcowa ocena punktowa
      "grades": [
        {
          "entry": "3", // ocena
          "color": "0", // kolor oceny
          "symbol": "Akt", // kod kolumny
          "description": "Aktywność", // nazwa kolumny
          "weight_value": 5, // waga oceny
          "date": "26.04.2022", // data wpisania oceny
          "teacher": "Karolina Kowalska" // nauczyciel który wpisał ocenę
        }, // ocena
      ] // oceny z przediotu
    }, // przedmiot
  ], // lista przedmiotów
  "descriptive_grades": [
    {
      "subject": "Zachowanie", // nazwa przedmiotu
      "description": "Zawsze pomaga nauczycielom, między innymi w rozwiązywaniu problemów z komputerem oraz rówieśnikom w nauce. Nie rozmawia na lekcji, zawsze odrabia zadania domowe. Uczeń zasługuje na ocene bardzo dobrą.", // opis oceny
      "is_religion_or_ethics": false // czy przedmiot to religia lub etyka
    }, // ocena opisowa
  ] // lista ocen opisowych
}
```