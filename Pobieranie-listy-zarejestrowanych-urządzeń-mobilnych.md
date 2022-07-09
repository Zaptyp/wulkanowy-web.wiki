Do pobierania listy zarejestorwancyh urządezeń mobilnych służy endpoint `/api/v1/uonetplus-uczen/mobile-access/get-registered-devices`

## Przykładowy payload request'a
```json
{
  "host": "fakelog.cf",
  "symbol": "powiatwulkanowy",
  "school_id": "123456",
  "ssl": false,
  "headers": {
    "Accept": "*/*",
    "Accept-Encoding": "gzip, deflate, br",
    "Connection": "keep-alive",
    "X-V-AppVersion": "18.07.0003.31856",
    "X-V-AppGuid": "2w68d2SFGnvRtVhuXoLYdxL3ue4F9yqD",
    "X-V-RequestVerificationToken": "7SaCmj247xiKA4nQcTqLJ8J56UnZpxL3zLNENZjKAdFQN3xN26EwRdhAezyo5Wx3P2iWVPLTc3fpjPCNMbEPLmxF4RrLeaAGdQevu8pgbEB2TocqfBPjWzNLyHXBcqxKM"
  },
  "register_cookies": {
    "idBiezacyDziennik": "15",
    "idBiezacyUczen": "1",
    "idBiezacyDziennikPrzedszkole": "0",
    "biezacyRokSzkolny": "2018"
  },
  "session_data": "gAAAAABipa3ydA5kw3ouSJ1vLmWpFtGPgnFggsv5OsE732WEf9HjXey0r02-CICkFQvmwe7jEXWraLgI6A7M32zvt6P2BDXSDfAC7CD_sgzcLBKCYwaVtb2YTwvS8hGY0-9B0H_Ottwu3MS2jzvajtZWveIeleffRHX7__7X42hW8diiyCAm_GUkhwhXE0uCbezID4jqkfOE_7kYzBsjMoYkFjYJJYZQpCAH0zunmbWl7W_cV8BBpRlNIHqm2g2KL_kb_sLDfau7X9WMIFAXC-mm9JURWNomBRXoxthca2vcLcfhxBNQBlWrPDz0OQ3uCxy7-eseAnd8FX0f0Yi8gxRD-EuC8-6ewDgBqUHd9kMF4p8O7BoPTmxLGgMeqHNhwxy8ZiGyW7Z2Cz4pzuntcPMQUmXFchrq_kChQVNQFIYwPCmEOPluq13uUQBm3CjFoPht1sJBS6rAQARViY5b2OHjmmHq9ggxbPQaQC-wPj-LGP7ql3xQRCQ0iE7MVcNkq5Oj_dmpXunLvewkM8X_kxVRVFgfVcYKOmG8sYxCx_6vLwah79LUGWh8SMcymUqTau5u25v7CmHCRkIhF-nl4JS2GSqJlkZGrYd1y3KZTBolhznxaxybqF-8hfTC_UD9nlGXoTXZVUnoxkrnS-1OL9KY6s8N8pJ7RKKb36c8PRwgpzY0rAV0YFBGhYikakvWRiHWVTDu_Dh6PWQNTiiV91zjxW5OQ6rHaiQF3Z5bgS-G2Ui9z7OUlB5AEaGhvo45UiA-PZKWyZ8PNvr6aJ8TSAvky8RzKb5-xHgazk6HhnTQVPd9yLf_HtGF_D4vutyWSa5aeJUkyiXw",
  "payload": {}
}
```

- `host` - Adres dziennika
- `symbol` - Symbol
- `school_id` - ID szkoły
- `ssl` - Czy używać https
- `headers`- Headersy potrzebne do wysłania request'a w module `uonetplus-uczen`
- `register_cookies` - Dane dziennika potrzebne do wysłania requesta w module `uonetplus-uczen`
- `session_data` - Dane sesji danego symolu

Wszystkie te dane można zdobyć w [Logowaniu](https://github.com/Zaptyp/wulkanowy-web/wiki/Logowanie)

## Przykładowe response
```json
[
  {
    "id": 1233,
    "name": "To Be Filled By O.E.M.#To Be Filled By O.E.M. (Windows 8.1)",
    "create_date": "15.06.2015 20:00"
  }
]
```

- `id` - ID urządzenia
- `name` - Nazwa urządzenia
- `create_date` - Data zarejestrowania urządzenia

## Błędy
- `invalid_host` - Adres dziennika jest nie poprawny
- `authentication_required` - Sesja użytkownika wygasła
- `unknown_error` - Nieznany błąd dziennika