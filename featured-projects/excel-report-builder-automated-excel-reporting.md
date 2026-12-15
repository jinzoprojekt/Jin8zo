# Excel Report Builder – Automated Excel Reporting from Different Source Files

## Projekt: plik Excel / CSV → walidacja i agregacja danych → uzupełnienie szablonu → gotowy raport Excel

### Problem, który rozwiązuje projekt

W wielu firmach raporty muszą być dostarczane w konkretnym układzie i formacie wymaganym przez klienta lub partnera biznesowego. Dane źródłowe mogą jednak pochodzić z różnych plików, mieć inne nazwy kolumn, kolejność pól albo odmienną strukturę tabel.

Ręczne wyszukiwanie danych, kopiowanie ich między arkuszami i formatowanie raportu od nowa przy każdym kolejnym zestawieniu jest czasochłonne i podatne na pomyłki.

**Excel Report Builder** rozwiązuje ten problem przez wykorzystanie wcześniej przygotowanego szablonu raportu. Szablon tworzy się raz, zgodnie z wymaganiami odbiorcy. Następnie workflow przyjmuje plik Excel lub CSV, przetwarza dane i automatycznie uzupełnia kopię szablonu. Wynikiem jest gotowy plik Excel w wymaganym układzie.

Projekt nie wykorzystuje AI. Całe przetwarzanie odbywa się na podstawie reguł, walidacji i obliczeń zapisanych w JavaScript. Nie ma kosztów tokenów.

## Jak działa workflow

```text
n8n Form Trigger — formularz przesłania pliku i adresu e-mail
              ↓
IF — rozpoznanie formatu pliku
        ↙                 ↘
Extract From File       Extract From File
(CSV)                   (XLSX)
        ↘                 ↙
Code — Build Report Data
              ↓
Google Drive — utworzenie kopii szablonu raportu
              ↓
Code — Prepare Sales Summary
              ↓
Google Sheets — zapis podsumowania sprzedaży
              ↓
Code — Prepare Product Breakdown
              ↓
Google Sheets — zapis zestawienia produktów
              ↓
Code — Prepare Customer Breakdown
              ↓
Google Sheets — zapis zestawienia klientów
              ↓
Code — Prepare Monthly Comparison
              ↓
Google Sheets — zapis porównania miesięcznego
              ↓
Google Drive — eksport gotowego raportu do XLSX
              ↓
Gmail — wysłanie raportu jako załącznika
```

## Cel projektu

- przyjmowanie plików Excel i CSV bezpośrednio przez formularz,
- obsługa różnych plików źródłowych o zgodnej semantyce danych, ale różnym formacie,
- walidacja wymaganych kolumn i podstawowych wartości,
- automatyczne obliczanie podsumowań sprzedaży,
- przygotowywanie zestawień produktów i klientów,
- porównywanie wyników miesiąc do miesiąca,
- uzupełnianie wcześniej przygotowanego szablonu raportu,
- generowanie gotowego pliku Excel,
- automatyczne wysyłanie raportu na wskazany adres e-mail.

---

## Krok 0 – Przygotowanie danych wejściowych

Workflow przyjmuje pliki `.csv` oraz `.xlsx`.

Dane źródłowe powinny zawierać następujące pola:

`order_date`, `order_id`, `customer_name`, `product`, `category`, `quantity`, `unit_price`, `discount_pct`, `region`, `sales_rep`.

Znaczenie kolumn:

- `order_date` – data zamówienia,
- `order_id` – identyfikator zamówienia,
- `customer_name` – nazwa klienta,
- `product` – nazwa produktu,
- `category` – kategoria produktu,
- `quantity` – liczba sprzedanych sztuk,
- `unit_price` – cena jednostkowa,
- `discount_pct` – rabat,
- `region` – region sprzedaży,
- `sales_rep` – osoba odpowiedzialna za sprzedaż.

Wartości rabatu mogą być zapisane jako ułamek, np. `0.05` dla 5%, albo jako liczba procentowa, np. `5`. Kod normalizuje wartości większe od 1, dzieląc je przez 100.

**Ważne:** pliki mogą różnić się formatem i kolejnością kolumn, ale muszą zawierać wymagane informacje. Workflow nie jest uniwersalnym konwerterem dowolnych tabel. Nie odgadnie znaczenia kolumn, których nie da się powiązać z wymaganymi polami.

### Pliki testowe

Do przetestowania workflow można wykorzystać przygotowane przykładowe pliki:

- `sales_demo_basic.xlsx`
- `sales_demo_basic.csv`
- `sales_demo_extended.xlsx`

Dane w plikach są syntetyczne i służą wyłącznie do demonstracji.

---

## Krok 1 – Przygotowanie szablonu raportu

Szablon jest przygotowywany jednorazowo na podstawie wymagań odbiorcy raportu.

W tym projekcie szablon jest arkuszem Google Sheets o nazwie `Excel Report Builder - Template`. Po przetworzeniu danych workflow tworzy jego kopię, uzupełnia odpowiednie zakładki, a następnie eksportuje gotowy dokument do formatu XLSX.

Szablon zawiera cztery zakładki.

### Zakładka `Sales Summary`

Nagłówki:

`report_period`, `total_orders`, `total_revenue`, `total_units`, `unique_customers`, `unique_products`, `average_order_value`.

Zawiera zbiorcze podsumowanie analizowanego okresu:
- liczbę unikalnych zamówień,
- łączny przychód netto,
- liczbę sprzedanych sztuk,
- liczbę unikalnych klientów i produktów,
- średnią wartość zamówienia.

### Zakładka `Product Breakdown`

Nagłówki:

`product`, `category`, `units_sold`, `orders`, `gross_revenue`, `discount_value`, `net_revenue`.

Zawiera zestawienie sprzedaży według produktów:
- sprzedane sztuki,
- liczba zamówień zawierających produkt,
- wartość sprzedaży przed rabatem,
- wartość rabatów,
- przychód po rabacie.

### Zakładka `Customer Breakdown`

Nagłówki:

`customer_name`, `orders`, `units_sold`, `net_revenue`, `average_order_value`.

Zawiera zestawienie wyników według klientów:
- liczba zamówień,
- liczba zakupionych sztuk,
- przychód netto,
- średnia wartość zamówienia.

### Zakładka `Monthly Comparison`

Nagłówki:

`month`, `orders`, `units_sold`, `net_revenue`, `average_order_value`, `revenue_change_pct`.

Zawiera miesięczne zestawienie wyników i zmianę przychodu względem poprzedniego miesiąca.

### Formatowanie szablonu

Formatowanie ustawia się w szablonie przed uruchomieniem workflow:

1. Zamroź pierwszy wiersz w każdej zakładce.
2. Wyróżnij nagłówki, np. ciemnym tłem, pogrubionym białym tekstem i zawijaniem tekstu.
3. Ustaw format walutowy dla wartości finansowych:
   - `Sales Summary`: kolumny C i G,
   - `Product Breakdown`: kolumny E:G,
   - `Customer Breakdown`: kolumny D:E,
   - `Monthly Comparison`: kolumny D:E.
4. W zakładce `Monthly Comparison` ustaw kolumnę F jako procentową z dwoma miejscami po przecinku.
5. Dopasuj szerokości kolumn do zawartości.

Jeśli raport ma być zgodny z konkretnym formatem klienta, właśnie na tym etapie należy odwzorować wymagane nagłówki, kolejność kolumn, formaty liczb, kolory i pozostałe elementy układu.

---

## Krok 2 – Form Trigger: Upload Sales File

Pierwszy node to **n8n Form Trigger**.

Formularz zbiera dwa elementy:
- plik źródłowy,
- adres e-mail, na który ma zostać wysłany raport.

Przykładowa konfiguracja formularza:

- Form Title: `Excel Report Builder`
- Form Description: `Upload your sales data file to generate a formatted monthly report.`
- Respond When: `Workflow Finishes`
- pole pliku:
  - Field Name: `sales_file`
  - Field Type: `File`
  - Required: włączone
  - Multiple Files: wyłączone
  - Accepted File Types: `.csv, .xlsx`
- pole adresu e-mail:
  - Field Name: `report_email`
  - Field Type: `Email`
  - Required: włączone

Po przesłaniu formularza workflow otrzymuje plik jako dane binarne oraz adres odbiorcy raportu.

Nazwy i dostępność niektórych opcji formularza mogą zależeć od wersji node'a. W razie różnic należy kierować się polami dostępnymi w używanej wersji n8n.

## Krok 3 – IF: Detect File Type

Node **IF** sprawdza rozszerzenie przesłanego pliku i kieruje go do odpowiedniego node'a Extract From File.

Warunek sprawdza rozszerzenie pliku w danych binarnych:

```javascript
{{ ($binary.sales_file.fileExtension || '').toLowerCase() }}
```

Porównanie:
- `csv` – gałąź CSV,
- w przeciwnym przypadku – gałąź XLSX.

Warto przetestować warunek na obu typach plików i upewnić się, że formularz przekazuje plik binarny pod nazwą `sales_file`.

## Krok 4 – Extract From File: odczyt pliku CSV

Na gałęzi CSV dodaj node **Extract From File**.

Jego zadaniem jest odczytanie zawartości przesłanego pliku CSV i przekazanie wierszy jako danych JSON do dalszego przetwarzania.

- Operation: `Extract From CSV`
- Input Binary Field: `sales_file`

Plik powinien zawierać wiersz nagłówków z nazwami kolumn.

## Krok 5 – Extract From File: odczyt pliku XLSX

Na drugiej gałęzi dodaj kolejny node **Extract From File**.

- Operation: `Extract From XLSX`
- Input Binary Field: `sales_file`

Oba node'y powinny przekazywać dane w strukturze, którą może obsłużyć kolejny node Code. Następnie połącz obie gałęzie z node'em `Build Report Data`.

## Krok 6 – Code: Build Report Data

To główny etap przetwarzania danych.

Node działa w trybie **Run Once for All Items**, ponieważ musi zebrać wszystkie wiersze z przesłanego pliku i na ich podstawie przygotować zbiorcze zestawienia.

Kod wykonuje następujące operacje:

1. Odczytuje wszystkie wiersze z pliku.
2. Normalizuje nazwy kolumn, m.in. usuwa zbędne spacje i zamienia spacje lub myślniki na podkreślenia.
3. Sprawdza obecność wymaganych kolumn.
4. Konwertuje wartości liczbowe i daty.
5. Oblicza wartość sprzedaży przed rabatem, wartość rabatu i przychód netto.
6. Grupuje dane według produktów i klientów.
7. Przygotowuje podsumowanie całej sprzedaży.
8. Grupuje wyniki według miesięcy i oblicza zmianę przychodu względem poprzedniego miesiąca.

Wynik node'a zawiera cztery zestawy danych:
- `salesSummary`,
- `productBreakdown`,
- `customerBreakdown`,
- `monthlyComparison`.

Dodatkowo zwracany jest okres raportu (`reportPeriod`) i liczba przetworzonych wierszy (`sourceRows`).

### Ważne zasady obliczeń

- Liczba zamówień jest liczona na podstawie unikalnych wartości `order_id`.
- Przychód netto to wartość sprzedaży pomniejszona o rabat.
- Średnia wartość zamówienia jest liczona jako przychód netto podzielony przez liczbę unikalnych zamówień.
- Zmiana miesięczna jest zapisywana jako wartość dziesiętna, np. `0.125` oznacza `12.50%`. Dzięki temu format procentowy w arkuszu wyświetla poprawny wynik.
- Dla pierwszego miesiąca, dla którego nie ma poprzedniego okresu do porównania, zmiana wynosi `0`.

**Ważne:** jeżeli wymagane kolumny nie występują w pliku albo dane zawierają nieprawidłową datę, ilość lub cenę, node przerywa przetwarzanie i zwraca błąd zamiast tworzyć raport z niekompletnych danych.

## Krok 7 – Google Drive: Copy Report Template

Node Google Drive tworzy kopię pliku `Excel Report Builder - Template`.

Dzięki temu oryginalny szablon pozostaje niezmieniony, a każde uruchomienie workflow może pracować na osobnym raporcie.

W ustawieniach node'a należy:
- wybrać operację kopiowania pliku,
- wskazać dokument szablonu,
- nadać kopii nazwę zawierającą okres raportu lub inną unikalną wartość,
- zapisać identyfikator utworzonej kopii, ponieważ będzie potrzebny w kolejnych node'ach Google Sheets.

## Krok 8 – Przygotowanie danych do zakładki Sales Summary

Node **Code: Prepare Sales Summary** pobiera tablicę `salesSummary` z node'a `Build Report Data` i zwraca jej rekordy jako osobne elementy.

Wynik trafia do node'a Google Sheets, który zapisuje dane w zakładce `Sales Summary` skopiowanego raportu.

W tym przypadku powstaje jeden wiersz podsumowania.

## Krok 9 – Google Sheets: Save Sales Summary

Node Google Sheets zapisuje przygotowany rekord w zakładce `Sales Summary`.

Należy wskazać:
- skopiowany dokument raportu,
- zakładkę `Sales Summary`,
- mapowanie pól odpowiadające nagłówkom w szablonie.

## Krok 10 – Przygotowanie i zapis Product Breakdown

Node **Code: Prepare Product Breakdown** pobiera tablicę `productBreakdown` z `Build Report Data` i zwraca każdy produkt jako osobny element.

Następnie node **Google Sheets: Save Product Breakdown** zapisuje rekordy w zakładce `Product Breakdown`.

Każdy produkt otrzymuje osobny wiersz z liczbą sprzedanych sztuk, liczbą zamówień oraz wartościami sprzedaży.

## Krok 11 – Przygotowanie i zapis Customer Breakdown

Node **Code: Prepare Customer Breakdown** pobiera tablicę `customerBreakdown` z `Build Report Data` i zwraca każdy rekord klienta jako osobny element.

Node **Google Sheets: Save Customer Breakdown** zapisuje wyniki w zakładce `Customer Breakdown`.

Każdy klient otrzymuje osobny wiersz z liczbą zamówień, liczbą sztuk, przychodem netto i średnią wartością zamówienia.

## Krok 12 – Przygotowanie i zapis Monthly Comparison

Node **Code: Prepare Monthly Comparison** pobiera tablicę `monthlyComparison` z `Build Report Data` i zwraca każdy miesiąc jako osobny element.

Node **Google Sheets: Save Monthly Comparison** zapisuje wyniki w zakładce `Monthly Comparison`.

Kolumna `revenue_change_pct` zawiera wartość dziesiętną, którą arkusz wyświetla jako procent dzięki formatowaniu ustawionemu wcześniej w szablonie.

## Krok 13 – Google Drive: Download Excel Report

Po uzupełnieniu wszystkich zakładek node Google Drive pobiera skopiowany dokument jako plik Excel (`.xlsx`).

To ważny etap: użytkownik końcowy otrzymuje plik Excel, a nie link do roboczego arkusza Google Sheets.

Należy upewnić się, że node pobiera kopię raportu, a nie oryginalny szablon, oraz że wynik jest dostępny jako dane binarne dla node'a Gmail.

## Krok 14 – Gmail: Send Report

Ostatni node wysyła gotowy raport na adres podany w formularzu.

Wiadomość zawiera:
- adres odbiorcy pobrany z pola `report_email`,
- temat informujący o wygenerowanym raporcie,
- krótką treść wiadomości,
- plik XLSX jako załącznik.

W ustawieniach załącznika należy wskazać nazwę właściwości binarnej zwróconej przez node pobierający raport z Google Drive. Jej nazwę trzeba sprawdzić w zakładce OUTPUT po wykonaniu node'a, zamiast zakładać ją z góry.

---

## Test workflow

Do testów warto wykorzystać kilka plików wejściowych:

1. `sales_demo_basic.csv` – test ścieżki CSV.
2. `sales_demo_basic.xlsx` – test ścieżki XLSX na tych samych danych.
3. `sales_demo_extended.xlsx` – test większego zestawu danych i kilku miesięcy.

Dla każdego pliku sprawdzam:

- czy formularz poprawnie przyjmuje plik i adres e-mail,
- czy IF kieruje plik do właściwej gałęzi,
- czy Extract From File odczytuje wszystkie wiersze,
- czy `Build Report Data` zwraca cztery zestawy danych,
- czy kopia szablonu została utworzona,
- czy wszystkie cztery zakładki zostały uzupełnione,
- czy wartości finansowe i procentowe są poprawnie wyświetlane,
- czy raport został wyeksportowany do XLSX,
- czy wiadomość e-mail dotarła z poprawnym załącznikiem.

Warto również sprawdzić, czy pliki CSV i XLSX zawierające te same dane generują takie same wyniki raportu.

---

## Pełny schemat workflowa

```text
Upload Sales File (n8n Form Trigger)
        │
        ▼
Detect File Type (IF)
        │
        ├── CSV ──► Extract CSV ──┐
        │                        │
        └── XLSX ─► Extract XLSX ─┤
                                 ▼
                         Build Report Data
                                 │
                                 ▼
                         Copy Report Template
                                 │
                                 ▼
                         Prepare Sales Summary
                                 │
                                 ▼
                         Save Sales Summary
                                 │
                                 ▼
                         Prepare Product Breakdown
                                 │
                                 ▼
                         Save Product Breakdown
                                 │
                                 ▼
                         Prepare Customer Breakdown
                                 │
                                 ▼
                         Save Customer Breakdown
                                 │
                                 ▼
                         Prepare Monthly Comparison
                                 │
                                 ▼
                         Save Monthly Comparison
                                 │
                                 ▼
                         Download Excel Report
                                 │
                                 ▼
                         Send Report (Gmail)
```

---

## Ograniczenia tej wersji i możliwe rozszerzenia

- **Wymagany zestaw danych.** Plik wejściowy musi zawierać informacje odpowiadające wymaganym polom. Różna kolejność kolumn i format CSV/XLSX nie stanowią problemu, ale dowolne, niepowiązane struktury wymagają dodatkowego mapowania.
- **Szablon przygotowuje człowiek.** Workflow uzupełnia wcześniej przygotowany układ. Nie odtwarza automatycznie dowolnego projektu raportu na podstawie samego pliku.
- **Reguły walidacji.** Obecna wersja sprawdza wymagane kolumny i podstawowe wartości. W rozwiązaniu produkcyjnym warto rozszerzyć obsługę błędów, np. o duplikaty, brakujące wartości, nietypowe formaty dat i lokalne formaty liczb.
- **Formatowanie.** Wygląd raportu jest definiowany w szablonie. Przy zmianie wymagań odbiorcy wystarczy odpowiednio zmodyfikować szablon i mapowanie.
- **Rozszerzenie: więcej formatów źródłowych.** Można dodać kolejne ścieżki wejściowe, np. pliki z systemów ERP lub eksporty z CRM.
- **Rozszerzenie: walidacja i raport błędów.** Można przygotować osobną wiadomość z informacją o brakujących kolumnach lub nieprawidłowych rekordach.
- **Rozszerzenie: wiele szablonów.** Dla różnych odbiorców można utrzymywać osobne szablony i wybierać właściwy na podstawie formularza lub reguł biznesowych.

---

## Wykorzystane technologie

- n8n – orkiestracja i automatyzacja workflow,
- Google Drive – przechowywanie szablonu, kopiowanie i eksport raportu,
- Google Sheets – przygotowanie i uzupełnianie zakładek raportu,
- Gmail – automatyczna wysyłka gotowego raportu,
- JavaScript – walidacja, przetwarzanie i agregowanie danych,
- CSV / XLSX – formaty plików wejściowych i wyjściowych.

## Ważne informacje o projekcie

Excel Report Builder jest projektem demonstracyjnym. Dane używane w przykładowych plikach są syntetyczne.

Workflow nie wykorzystuje AI ani zewnętrznych modeli językowych. Przetwarzanie danych odbywa się lokalnie w logice node'ów n8n oraz za pomocą zintegrowanych usług Google. Nie ma opłat za tokeny AI.

Projekt pokazuje, jak przygotować szablon raportu raz, a następnie automatycznie uzupełniać go danymi z kolejnych plików Excel lub CSV, ograniczając ręczne wyszukiwanie, kopiowanie i formatowanie danych.

---

# ENGLISH VERSION

# Excel Report Builder – Automated Excel Reporting from Different Source Files

## Project: Excel / CSV file → data validation and aggregation → template population → ready-to-use Excel report

### The problem this project solves

Many businesses need to deliver reports in a specific layout and format required by a client or business partner. However, source data may come from different files, use different column names or ordering, or have different table structures.

Manually locating data, copying it between spreadsheets and formatting the report from scratch every time is time-consuming and prone to errors.

**Excel Report Builder** addresses this problem by using a predefined report template. The template is created once to match the recipient's requirements. The workflow then accepts an Excel or CSV file, processes the data and automatically fills in a copy of the template. The result is a ready-to-use Excel file in the required layout.

This project does not use AI. All data processing is performed using predefined rules, validation and JavaScript calculations. There are no AI token costs.

## How the workflow works

```text
n8n Form Trigger — upload form for the source file and email address
              ↓
IF — detect the file format
        ↙                 ↘
Extract From File       Extract From File
(CSV)                   (XLSX)
        ↘                 ↙
Code — Build Report Data
              ↓
Google Drive — create a copy of the report template
              ↓
Code — Prepare Sales Summary
              ↓
Google Sheets — save sales summary
              ↓
Code — Prepare Product Breakdown
              ↓
Google Sheets — save product breakdown
              ↓
Code — Prepare Customer Breakdown
              ↓
Google Sheets — save customer breakdown
              ↓
Code — Prepare Monthly Comparison
              ↓
Google Sheets — save monthly comparison
              ↓
Google Drive — export the completed report to XLSX
              ↓
Gmail — send the report as an attachment
```

## Project goals

- accept Excel and CSV files directly through a form,
- process source files with different formats but compatible data fields,
- validate required columns and basic values,
- automatically calculate sales summaries,
- prepare product and customer breakdowns,
- compare results month over month,
- populate a predefined report template,
- generate a ready-to-use Excel file,
- automatically email the report to the specified recipient.

---

## Step 0 – Prepare the input data

The workflow accepts `.csv` and `.xlsx` files.

The source data should contain the following fields:

`order_date`, `order_id`, `customer_name`, `product`, `category`, `quantity`, `unit_price`, `discount_pct`, `region`, `sales_rep`.

Column descriptions:

- `order_date` – order date,
- `order_id` – order identifier,
- `customer_name` – customer name,
- `product` – product name,
- `category` – product category,
- `quantity` – number of units sold,
- `unit_price` – unit price,
- `discount_pct` – discount,
- `region` – sales region,
- `sales_rep` – sales representative.

Discount values can be provided as a fraction, e.g. `0.05` for 5%, or as a percentage number, e.g. `5`. The code normalizes values greater than 1 by dividing them by 100.

**Important:** input files may use different formats and column ordering, but they must contain the required information. This workflow is not a universal converter for arbitrary tables. It cannot infer the meaning of unrelated or unmappable columns.

### Test files

The following sample files can be used to test the workflow:

- `sales_demo_basic.xlsx`
- `sales_demo_basic.csv`
- `sales_demo_extended.xlsx`

All sample data is synthetic and intended for demonstration purposes only.

---

## Step 1 – Prepare the report template

The template is created once, based on the recipient's reporting requirements.

In this project, the template is a Google Sheets spreadsheet named `Excel Report Builder - Template`. After processing the input data, the workflow creates a copy of the template, fills in the relevant tabs and exports the completed document to XLSX.

The template contains four tabs.

### `Sales Summary` tab

Headers:

`report_period`, `total_orders`, `total_revenue`, `total_units`, `unique_customers`, `unique_products`, `average_order_value`.

Contains a summary of the reporting period:
- number of unique orders,
- total net revenue,
- units sold,
- number of unique customers and products,
- average order value.

### `Product Breakdown` tab

Headers:

`product`, `category`, `units_sold`, `orders`, `gross_revenue`, `discount_value`, `net_revenue`.

Contains sales results grouped by product:
- units sold,
- number of orders containing the product,
- gross revenue before discounts,
- discount value,
- net revenue after discounts.

### `Customer Breakdown` tab

Headers:

`customer_name`, `orders`, `units_sold`, `net_revenue`, `average_order_value`.

Contains results grouped by customer:
- number of orders,
- units purchased,
- net revenue,
- average order value.

### `Monthly Comparison` tab

Headers:

`month`, `orders`, `units_sold`, `net_revenue`, `average_order_value`, `revenue_change_pct`.

Contains monthly results and revenue change compared with the previous month.

### Template formatting

Formatting is configured in the template before running the workflow:

1. Freeze the first row in each tab.
2. Style the headers, e.g. dark background, bold white text and text wrapping.
3. Apply currency formatting to financial values:
   - `Sales Summary`: columns C and G,
   - `Product Breakdown`: columns E:G,
   - `Customer Breakdown`: columns D:E,
   - `Monthly Comparison`: columns D:E.
4. In `Monthly Comparison`, format column F as a percentage with two decimal places.
5. Adjust column widths to fit the content.

If the report must match a specific client's requirements, this is where the required headers, column order, number formats, colors and other layout elements should be defined.

---

## Step 2 – Form Trigger: Upload Sales File

The first node is **n8n Form Trigger**.

The form collects two pieces of information:
- the source file,
- the email address where the report should be sent.

Example form configuration:

- Form Title: `Excel Report Builder`
- Form Description: `Upload your sales data file to generate a formatted monthly report.`
- Respond When: `Workflow Finishes`
- file field:
  - Field Name: `sales_file`
  - Field Type: `File`
  - Required: enabled
  - Multiple Files: disabled
  - Accepted File Types: `.csv, .xlsx`
- email field:
  - Field Name: `report_email`
  - Field Type: `Email`
  - Required: enabled

After submission, the workflow receives the file as binary data and the recipient's email address.

Some form options and labels may vary depending on the node version. If the interface differs, use the options available in the installed n8n version.

## Step 3 – IF: Detect File Type

The **IF** node checks the uploaded file extension and routes it to the appropriate Extract From File node.

The condition checks the extension in the binary file metadata:

```javascript
{{ ($binary.sales_file.fileExtension || '').toLowerCase() }}
```

Comparison:
- `csv` – CSV branch,
- otherwise – XLSX branch.

Test this condition with both file types and make sure the form passes the binary file under the `sales_file` property.

## Step 4 – Extract From File: read the CSV file

Add an **Extract From File** node to the CSV branch.

Its purpose is to read the uploaded CSV file and pass its rows as JSON data to the next processing step.

- Operation: `Extract From CSV`
- Input Binary Field: `sales_file`

The file should contain a header row with column names.

## Step 5 – Extract From File: read the XLSX file

Add another **Extract From File** node to the second branch.

- Operation: `Extract From XLSX`
- Input Binary Field: `sales_file`

Both nodes should pass data in a structure that can be handled by the next Code node. Connect both branches to `Build Report Data`.

## Step 6 – Code: Build Report Data

This is the main data-processing stage.

The node runs in **Run Once for All Items** mode because it needs to collect all rows from the uploaded file and prepare aggregated results.

The code performs the following operations:

1. Reads all rows from the file.
2. Normalizes column names, including trimming whitespace and replacing spaces or hyphens with underscores.
3. Checks that all required columns are present.
4. Converts numeric values and dates.
5. Calculates gross sales, discount value and net revenue.
6. Groups data by product and customer.
7. Prepares an overall sales summary.
8. Groups results by month and calculates revenue change compared with the previous month.

The node returns four datasets:
- `salesSummary`,
- `productBreakdown`,
- `customerBreakdown`,
- `monthlyComparison`.

It also returns the reporting period (`reportPeriod`) and the number of processed rows (`sourceRows`).

### Important calculation rules

- The number of orders is calculated using unique `order_id` values.
- Net revenue is gross sales minus discounts.
- Average order value is net revenue divided by the number of unique orders.
- Monthly change is stored as a decimal value, e.g. `0.125` represents `12.50%`. This allows the spreadsheet's percentage formatting to display the correct result.
- For the first month, where there is no previous period to compare against, the change is set to `0`.

**Important:** if required columns are missing or the data contains an invalid date, quantity or price, the node stops processing and returns an error instead of generating a report from incomplete data.

## Step 7 – Google Drive: Copy Report Template

The Google Drive node creates a copy of `Excel Report Builder - Template`.

This keeps the original template unchanged and allows each workflow execution to work on a separate report.

Configure the node to:
- use the file-copy operation,
- select the template document,
- assign a copy name containing the reporting period or another unique value,
- retain the ID of the copied file, which is needed by the following Google Sheets nodes.

## Step 8 – Prepare data for the Sales Summary tab

The **Code: Prepare Sales Summary** node retrieves the `salesSummary` array from `Build Report Data` and returns its records as separate items.

The output is passed to a Google Sheets node, which writes the data to the `Sales Summary` tab of the copied report.

This tab contains one summary row.

## Step 9 – Google Sheets: Save Sales Summary

The Google Sheets node writes the prepared record to the `Sales Summary` tab.

Select:
- the copied report document,
- the `Sales Summary` tab,
- field mapping matching the template headers.

## Step 10 – Prepare and save Product Breakdown

The **Code: Prepare Product Breakdown** node retrieves the `productBreakdown` array from `Build Report Data` and returns each product as a separate item.

The **Google Sheets: Save Product Breakdown** node then writes the records to the `Product Breakdown` tab.

Each product gets its own row with units sold, order count and sales values.

## Step 11 – Prepare and save Customer Breakdown

The **Code: Prepare Customer Breakdown** node retrieves the `customerBreakdown` array from `Build Report Data` and returns each customer record as a separate item.

The **Google Sheets: Save Customer Breakdown** node writes the results to the `Customer Breakdown` tab.

Each customer gets a separate row with order count, units purchased, net revenue and average order value.

## Step 12 – Prepare and save Monthly Comparison

The **Code: Prepare Monthly Comparison** node retrieves the `monthlyComparison` array from `Build Report Data` and returns each month as a separate item.

The **Google Sheets: Save Monthly Comparison** node writes the results to the `Monthly Comparison` tab.

The `revenue_change_pct` column contains a decimal value, which is displayed as a percentage using the formatting already configured in the template.

## Step 13 – Google Drive: Download Excel Report

After all tabs have been populated, the Google Drive node downloads the copied document as an Excel file (`.xlsx`).

This is an important step: the end user receives an Excel file, not a link to the working Google Sheets document.

Make sure the node downloads the copied report rather than the original template, and that its output is available as binary data for the Gmail node.

## Step 14 – Gmail: Send Report

The final node sends the completed report to the email address provided in the form.

The email includes:
- recipient address from the `report_email` field,
- a subject identifying the generated report,
- a short message,
- the XLSX file as an attachment.

In the attachment settings, select the binary property returned by the Google Drive download node. Check its exact name in the node's OUTPUT after execution instead of assuming it in advance.

---

## Workflow testing

Use several input files for testing:

1. `sales_demo_basic.csv` – test the CSV branch.
2. `sales_demo_basic.xlsx` – test the XLSX branch using the same data.
3. `sales_demo_extended.xlsx` – test a larger dataset covering multiple months.

For each file, check:

- whether the form accepts the file and email address,
- whether IF routes the file to the correct branch,
- whether Extract From File reads all rows,
- whether `Build Report Data` returns all four datasets,
- whether a copy of the template is created,
- whether all four tabs are populated,
- whether currency and percentage values are displayed correctly,
- whether the report is exported to XLSX,
- whether the email arrives with the correct attachment.

It is also worth checking that CSV and XLSX files containing the same data generate identical report results.

---

## Full workflow diagram

```text
Upload Sales File (n8n Form Trigger)
        │
        ▼
Detect File Type (IF)
        │
        ├── CSV ──► Extract CSV ──┐
        │                        │
        └── XLSX ─► Extract XLSX ─┤
                                 ▼
                         Build Report Data
                                 │
                                 ▼
                         Copy Report Template
                                 │
                                 ▼
                         Prepare Sales Summary
                                 │
                                 ▼
                         Save Sales Summary
                                 │
                                 ▼
                         Prepare Product Breakdown
                                 │
                                 ▼
                         Save Product Breakdown
                                 │
                                 ▼
                         Prepare Customer Breakdown
                                 │
                                 ▼
                         Save Customer Breakdown
                                 │
                                 ▼
                         Prepare Monthly Comparison
                                 │
                                 ▼
                         Save Monthly Comparison
                                 │
                                 ▼
                         Download Excel Report
                                 │
                                 ▼
                         Send Report (Gmail)
```

---

## Limitations of this version and possible extensions

- **Required data fields.** The input file must contain information matching the required fields. Different column ordering and CSV/XLSX formats are supported, but arbitrary structures require additional mapping.
- **The template is human-designed.** The workflow fills in a predefined layout. It does not automatically recreate an arbitrary report design from an input file.
- **Validation rules.** The current version checks required columns and basic values. A production implementation should extend error handling to cover duplicates, missing values, unusual date formats and locale-specific number formats.
- **Formatting.** The report's appearance is defined in the template. If the recipient's requirements change, the template and field mapping can be updated.
- **Extension: more input formats.** Additional input paths could be added, e.g. exports from ERP or CRM systems.
- **Extension: validation and error reports.** A separate notification could report missing columns or invalid records.
- **Extension: multiple templates.** Separate templates could be maintained for different recipients and selected through the form or business rules.

---

## Technologies used

- n8n – workflow orchestration and automation,
- Google Drive – template storage, copying and report export,
- Google Sheets – report tab preparation and population,
- Gmail – automated delivery of the completed report,
- JavaScript – data validation, processing and aggregation,
- CSV / XLSX – input and output file formats.

## Important project notes

Excel Report Builder is a demonstration project. The sample files contain synthetic data.

The workflow does not use AI or external language models. Data processing is handled by n8n node logic and integrated Google services. There are no AI token costs.

The project demonstrates how a report template can be prepared once and then automatically populated with data from subsequent Excel or CSV files, reducing manual data lookup, copying and formatting.
