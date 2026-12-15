# Jak zaproponować certyfikat — instrukcja dla osób z zewnątrz

Dziękujemy za chęć dopisania się do bazy! Repozytorium jest publiczne, więc
nie potrzebujesz żadnych uprawnień ani zaproszenia — każdy może zaproponować
certyfikat przez fork i pull request.

## Zasady przyjęć

1. Przyjmujemy wyłącznie urzędowe certyfikaty rezydencji podatkowej
   (Certificate of Residence, COR) wydane przez organ podatkowy — plik PDF
   w oryginale, bez żadnych modyfikacji.
2. Certyfikat musi dotyczyć konkretnego podmiotu (pełna nazwa prawna spółki
   widniejąca w dokumencie) i najlepiej być aktualny na bieżący rok
   podatkowy.
3. Nie publikujemy dokumentów zawierających dane prywatne osób fizycznych
   (wyjątek: urzędnicy podpisujący dokumenty w ramach funkcji urzędowej)
   ani danych wewnętrznych firm.
4. Jeden certyfikat = jeden plik PDF. Nie przesyłamy skanów niskiej jakości
   ani plików z hasłem.

## Jak dodać certyfikat krok po kroku

1. Na stronie repozytorium kliknij **Fork** (prawy górny róg). Powstanie
   Twoja prywatna kopia bazy na Twoim koncie GitHub.
2. W swojej kopii przejdź do folderu roku (na przykład `2026`; jeśli roku
   jeszcze nie ma, utwórz go).
3. Wejdź do podfolderu firmy zgodnie z konwencją
   `marka-nazwa-prawna` (na przykład `emag-dante-international-sa`).
   Jeśli podfolderu nie ma, utwórz go według tego wzorca.
4. Wgraj plik PDF o nazwie: `Nazwa-Prawna_Kraj_COR-rok.pdf`
   (na przykład `Ahrefs-Pte-Ltd_Singapur_COR-2026.pdf`).
5. Zatwierdź zmianę (commit) w swoim forku.
6. Kliknij **Contribute** → **Open pull request**.
7. W opisie pull requesta podaj: markę, kraj, rok certyfikatu oraz skąd
   pochodzi dokument (źródło: strona dostawcy, organ, artykuł zbiorczy).

## Co dzieje się dalej

Prowadzący bazę weryfikuje treść certyfikatu (podmiot, organ, rok, numer
referencyjny), dopisuje metadane do `certyfikaty.csv`, sumę SHA-256 do
pliku `SHA256SUMS`, aktualizuje spis w `README.md`, a następnie scala
zmianę. Jeśli coś wymaga doprecyzowania, dopyta w komentarzach pull
requesta.

## Weryfikacja plików

Każdy plik w bazie ma zapisane sumy kontrolne (sekcja „Weryfikacja
integralności plików" w README). Możesz je sprawdzić samodzielnie po
pobraniu.
