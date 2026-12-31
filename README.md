# CappyReadability – czy uczniowie to zrozumieją?

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyReadability na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyreadability/)

**Aplikacja: https://app.cappysoft.pl/CappyReadability/**

Narzędzie dla nauczyciela. Wklejasz polecenie, kartkówkę albo list do rodziców, a aplikacja zaznacza trudne miejsca i podpowiada prostsze słowa.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Tekst:** podświetlenie długich zdań, trudnych słów, strony biernej, podwójnych przeczeń, wtrąceń i skrótów. Zamiennik wstawia się jednym kliknięciem.
- **Odbiorcy:** klasy 1–3, 4–6, 7–8, szkoła średnia i rodzice. Każdy cel można zmienić.
- **Polecenia:** aplikacja sprawdza, czy wiadomo, co zrobić, i czy w zdaniu nie ma zbyt wielu poleceń.
- **Porównanie:** wersja przed i po, z różnicami.
- **Słownik:** własne zamienniki i słowa, które klasa już zna. Można się nimi wymieniać.
- **Raport** do druku.

Poziom tekstu wynika z długości zdań i liczby długich słów (wzór FOG, do wyboru Pisarek lub Flesch–Kincaid). To przybliżenie. Uwagi są podpowiedziami, nie błędami.

## Dane

Sprawdzany tekst znika po zamknięciu karty. Słownik i ustawienia zostają w przeglądarce na tym komputerze. Nic nie jest wysyłane.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyReadability/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
