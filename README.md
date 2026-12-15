# Certyfikaty rezydencji podatkowej — publiczna baza PDF

Publiczna, społecznościowa baza certyfikatów rezydencji podatkowej (Certificate of
Residence, COR) wydawanych przez organy podatkowe innych państw, przydatna przy
rozliczeniach podatku u źródła (WHT) w Polsce.

Certyfikat rezydencji pozwala płatnikowi zastosować stawkę umowną (zwykle niższą
niż 20%) zamiast stawki krajowej do świadczeń na rzecz nierezydentów — na
podstawie art. 26 ust. 1 ustawy o CIT (t.j. Dz.U. 2026 poz. 554) oraz art. 29
ustawy o PIT (stan prawny: grudzień 2026). Kopia PDF certyfikatu wystarczy, jeśli
nie budzi uzasadnionych wątpliwości.

## Struktura repozytorium

```
├── README.md            — ten plik
├── certyfikaty.csv       — indeks metadanych wszystkich certyfikatów
├── SHA256SUMS            — sumy kontrolne SHA-256 wszystkich plików PDF
├── LICENSE              — licencja (CC BY 4.0 dla opracowania)
└── <rok>/
    └── <marka>-<nazwa-prawna>/
        └── <Nazwa-Prawna>_<Kraj>_COR-<rok>.pdf
```

Foldery najwyższego poziomu to lata (od 2026), a w nich podfoldery firm w
konwencji: marka handlowa + pełna nazwa prawna spółki, np.
`emag-dante-international-sa`.

## Spis treści — 2026 (28 certyfikatów, 27 podmiotów)

| Marka | Nazwa prawna | Kraj | Organ | Data wystawienia | Data ważności |
|---|---|---|---|---|---|
| Ahrefs | Ahrefs Pte. Ltd. | Singapur | IRAS | 03.01.2026 | 31.12.2026 |
| Amazon | SASU Amazon Online France SAS | Francja | DGFiP | 12.01.2026 | 31.12.2026 |
| Amazon | Amazon Online Germany GmbH | Niemcy | Finanzamt München | 29.01.2026 | 31.12.2026 |
| bunny.net | BunnyWay, informacijske storitve d.o.o. | Słowenia | Finančna uprava RS | 05.02.2026 | 05.02.2027 |
| Contentsquare | SAS Contentsquare | Francja | DGFiP | 20.01.2026 | 31.12.2026 |
| eBay | eBay GmbH | Niemcy | Finanzamt Potsdam | 23.01.2026 | 23.01.2027 |
| eMAG | Dante International SA | Rumunia | ANAF | 15.01.2026 | 31.12.2026 |
| eMAG | eMAG Magyarország Kft. | Węgry | NAV | 13.01.2026 | 31.12.2026 |
| Envato | Envato Pty Ltd | Australia | ATO | 03.07.2025 | 30.06.2026 |
| Figma | Figma, Inc. | USA | IRS (Form 6166) | 09.02.2026 | 31.12.2026 |
| Freepik | Freepik Company SLU | Hiszpania | AEAT | 07.01.2026 | 07.01.2027 |
| Magnific (d. Freepik) | Magnific AI S.L.U. | Hiszpania | AEAT | 08.10.2026 | 08.10.2027 |
| GitHub | GitHub, Inc. | USA | IRS (Form 6166) | 30.03.2026 | 31.12.2026 |
| Google | Google Ireland Limited | Irlandia | Irish Revenue | 05.01.2026 | 31.12.2026 |
| Intercom | Intercom R&D Unlimited Company | Irlandia | Irish Revenue | 14.01.2026 | 31.12.2026 |
| LinkedIn | LinkedIn Ireland Unlimited Company | Irlandia | Irish Revenue | 05.01.2026 | 31.12.2026 |
| Meta | Meta Platforms Ireland Limited | Irlandia | Irish Revenue | 05.01.2026 | 31.12.2026 |
| Pinterest | Pinterest Europe Limited | Irlandia | Irish Revenue | 02.01.2026 | 31.12.2026 |
| Paddle | Paddle.Com Market Limited | Wielka Brytania | HMRC | 03.02.2026 | 03.02.2027 |
| Product Hero | ProductHero B.V. | Holandia | Belastingdienst | 26.01.2026 | 31.12.2026 |
| Shutterstock | Shutterstock Ireland Limited | Irlandia | Irish Revenue | 13.01.2026 | 31.12.2026 |
| Trusted Shops | Trusted Shops SE | Niemcy | Finanzamt Köln-Nord | 17.09.2026 | 26.08.2027 |
| TikTok | TikTok Information Technologies UK Limited | Wielka Brytania | HMRC | 01.01.2026 | 31.12.2026 |
| Vercel | Vercel, Inc. | USA | IRS (Form 6166) | 13.04.2026 | 31.12.2026 |
| Webflow | Webflow, Inc. | USA | IRS (Form 6166) | 23.03.2026 | 31.12.2026 |
| X (Twitter) | X Internet Unlimited Company | Irlandia | Irish Revenue | 02.01.2026 | 31.12.2026 |
| Zapier | Zapier, Inc. | USA | IRS (Form 6166) | 16.03.2026 | 31.12.2026 |

Data ważności to koniec okresu, na który certyfikat został wystawiony (rok
kalendarzowy lub podatkowy). Gdy dokument nie wskazuje okresu, przyjęto
12 miesięcy od daty wystawienia. Ostateczna ocena aktualności certyfikatu na
moment wypłaty należy do płatnika (patrz Zastrzeżenia).

Pełne metadane (numery referencyjne, identyfikatory podatkowe, okresy ważności,
źródła): plik `certyfikaty.csv`.

## Weryfikacja integralności plików

Każdy plik ma zapisane sumy kontrolne: SHA-256 (podstawowa, plik `SHA256SUMS`)
oraz SHA-1 (w `certyfikaty.csv`, dla zgodności z historycznymi zapisami
weryfikacji). Sprawdzenie lokalnej kopii:

Linux / macOS / Git Bash:

```
sha256sum -c SHA256SUMS
```

Windows (PowerShell, pojedynczy plik):

```powershell
Get-FileHash ".\2026\ahrefs-pte-ltd\Ahrefs-Pte-Ltd_Singapur_COR-2026.pdf"
```

## Zastrzeżenia

1. Certyfikaty są urzędowymi dokumentami organów podatkowych ich krajów.
   Zgodnie z art. 4 pkt 2 ustawy o prawie autorskim i prawach pokrewnych
   urzędowe dokumenty nie stanowią przedmiotu prawa autorskiego; publikacja ma
   charakter informacyjny i nie zastępuje dokumentu u źródła.
2. Publikacja nie stanowi porady prawnej ani podatkowej. Przed zastosowaniem
   stawki umownej zweryfikuj, że certyfikat dotyczy podmiotu z nagłówka faktury
   oraz że jest aktualny na okres wypłaty (co do zasady 12 miesięcy od
   wystawienia, chyba że dokument wskazuje inny okres).
3. Autentyczność certyfikatu warto potwierdzić u wystawcy (część organów
   udostępnia weryfikację online, np. ANAF: anaf.ro/VerifAdev, AEAT: kod CSV).
4. Dane firm widniejące w dokumentach (numery rejestrowe, adresy) są danymi
   publicznymi jawnych rejestrów.

## Jak dodać nowy certyfikat

1. Umieść plik PDF w folderze roku (jeśli roku nie ma, utwórz go), w podfolderze
   firmy zgodnie z konwencją nazewniczą: `marka-nazwa-prawna`.
2. Nadaj plikowi nazwę: `Nazwa-Prawna_Kraj_COR-rok.pdf`.
3. Dopisz wiersz do `certyfikaty.csv` (wszystkie kolumny) oraz sumę SHA-256 do
   `SHA256SUMS` (polecenie: `sha256sum <plik> >> SHA256SUMS`).
4. Zaktualizuj spis treści w `README.md`.
5. W opisie commita podaj markę, kraj i rok certyfikatu.

## Licencja

Opracowanie bazy (README, indeks, struktura) — licencja
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode.pl).
Sami certyfikaty są urzędowymi dokumentami ich organów wystawiających (patrz
Zastrzeżenia).

---
Stan bazy: grudzień 2026. Zbiór otwarty na rozbudowę o kolejne lata i podmioty.
