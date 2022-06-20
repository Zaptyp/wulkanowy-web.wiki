Do logowania służy endpoint `/api/v1/auth/signin`

## Przykładowy payload request'a
```json
{
  "username": "jan@fakelog.cf",
  "password": "jan123",
  "host": "fakelog.cf",
  "ssl": false
}
```
- `username` - Adres e-mail/Nazwa użytkownika
- `password` - Hasło użytkownika
- `host` - Adres dziennika
- `ssl` - Czy używać https

## Przykładowe response
```json
[
  {
    "name": "powiatwulkanowy",
    "session_data": "gAAAAABipa3ydA5kw3ouSJ1vLmWpFtGPgnFggsv5OsE732WEf9HjXey0r02-CICkFQvmwe7jEXWraLgI6A7M32zvt6P2BDXSDfAC7CD_sgzcLBKCYwaVtb2YTwvS8hGY0-9B0H_Ottwu3MS2jzvajtZWveIeleffRHX7__7X42hW8diiyCAm_GUkhwhXE0uCbezID4jqkfOE_7kYzBsjMoYkFjYJJYZQpCAH0zunmbWl7W_cV8BBpRlNIHqm2g2KL_kb_sLDfau7X9WMIFAXC-mm9JURWNomBRXoxthca2vcLcfhxBNQBlWrPDz0OQ3uCxy7-eseAnd8FX0f0Yi8gxRD-EuC8-6ewDgBqUHd9kMF4p8O7BoPTmxLGgMeqHNhwxy8ZiGyW7Z2Cz4pzuntcPMQUmXFchrq_kChQVNQFIYwPCmEOPluq13uUQBm3CjFoPht1sJBS6rAQARViY5b2OHjmmHq9ggxbPQaQC-wPj-LGP7ql3xQRCQ0iE7MVcNkq5Oj_dmpXunLvewkM8X_kxVRVFgfVcYKOmG8sYxCx_6vLwah79LUGWh8SMcymUqTau5u25v7CmHCRkIhF-nl4JS2GSqJlkZGrYd1y3KZTBolhznxaxybqF-8hfTC_UD9nlGXoTXZVUnoxkrnS-1OL9KY6s8N8pJ7RKKb36c8PRwgpzY0rAV0YFBGhYikakvWRiHWVTDu_Dh6PWQNTiiV91zjxW5OQ6rHaiQF3Z5bgS-G2Ui9z7OUlB5AEaGhvo45UiA-PZKWyZ8PNvr6aJ8TSAvky8RzKb5-xHgazk6HhnTQVPd9yLf_HtGF_D4vutyWSa5aeJUkyiXw",
    "schools": [
      {
        "name": "Publiczna szkoła Wulkanowego nr 1 w fakelog.cf",
        "id": "123456",
        "headers": {
          "Accept": "*/*",
          "Accept-Encoding": "gzip, deflate, br",
          "Connection": "keep-alive",
          "X-V-AppVersion": "18.07.0003.31856",
          "X-V-AppGuid": "2w68d2SFGnvRtVhuXoLYdxL3ue4F9yqD",
          "X-V-RequestVerificationToken": "7SaCmj247xiKA4nQcTqLJ8J56UnZpxL3zLNENZjKAdFQN3xN26EwRdhAezyo5Wx3P2iWVPLTc3fpjPCNMbEPLmxF4RrLeaAGdQevu8pgbEB2TocqfBPjWzNLyHXBcqxKM"
        },
        "students": [
          {
            "student_id": 1,
            "student_name": "Jan",
            "student_second_name": "Marek",
            "student_surname": "Kowalski",
            "registers": [
              {
                "is_register": true,
                "register_id": 15,
                "kindergarten_register_id": 0,
                "level": 4,
                "symbol": "A",
                "year": 2018,
                "start": "2018-09-01T00:00:00",
                "end": "2019-08-31T00:00:00",
                "cookies": {
                  "idBiezacyDziennik": "15",
                  "idBiezacyUczen": "1",
                  "idBiezacyDziennikPrzedszkole": "0",
                  "biezacyRokSzkolny": "2018"
                },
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
                  },
                  {
                    "number": 2,
                    "level": 4,
                    "start": "2019-02-01T00:00:00",
                    "end": "2019-08-31T00:00:00",
                    "class_id": 1,
                    "unit_id": 6,
                    "current": true,
                    "id": 16
                  }
                ]
              }
            ]
          }
        ]
      }
    ]
  }
]
```

- `name` - Nazwa symbolu
- `session_data` - Zaszyfrowane dane sesji danego symbolu
- `schools` - Szkoły w danym symbolu do których został przydzielony dostęp dla użytkownika
  - `name` - Nazwa szkoły
  - `id` - Id szkoły
  - `headers` - Headers'y potrzebne do wysłania requesta w module `uonetplus-uczen`
  - `students` - Uczniowie danej szkoły do których został przydzielony dostęp dla użytkownika
    - `student_id` - ID ucznia w danej szkole
    - `student_name` - Imię ucznia
    - `student_second_name` - Drugie imię ucznia
    - `student_surname` - Nazwisko ucznia
    - `registers` - lista dzienników
      - `register_id` - ID dziennika
      - `kindergarten_register_id` - ID dziennika przedszkolnego
      - `level` - Poziom klasy do której uczęszcza uczeń
      - `symbol` - Symbol klasy do której ucząszcza uczeń
      - `year` - Rok szkolny
      - `start` - Data rozpoczącia roku szkonego
      - `end` - Data zakończenia roku szkolnego
      - `cookies` - Dane ucznia potrzebne do wysłania requesta w module `uonetplus-uczen`
      - `semesters` - Semestry w danym roku szkolnym
        - `number` - Numer semestru
        - `level` - Poziom klasy w danym semestrze
        - `start` - Data rozpoczęcia semestru
        - `end` - Data zakończenia semestru
        - `class_id` - ID klasy
        - `unit_id` - ID jednostki sprawozdawczej
        - `current` - Czy semestr jest aktualny
        - `id` - ID semestru

## Błędy
- `incorrect_username_or_password` - Adres e-mail/Nazwa użytkownika lub hasło jest nie poprawne
- `invalid_host` - Adres Dziennika jest nie poprawny
- `no_students_account`- W certyfikacie logowania nie było żadnych symboli