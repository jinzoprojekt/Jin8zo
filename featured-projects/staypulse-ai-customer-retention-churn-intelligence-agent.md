# StayPulse AI – Customer Retention & Churn Intelligence Agent

## Projekt: analiza ryzyka odejścia klientów → analiza AI → rekomendacje działań retencyjnych → raport e-mail

Utrzymanie obecnych klientów jest równie ważne jak pozyskiwanie nowych. Spadek częstotliwości zakupów, dłuższa przerwa od ostatniego zamówienia, zwroty, anulowania czy negatywne opinie mogą być sygnałami, że relacja z klientem wymaga uwagi.

**StayPulse AI** to demonstracyjny workflow zbudowany w n8n, który analizuje dane klientów, oblicza wskaźnik ryzyka odejścia, a następnie wykorzystuje AI do interpretacji sytuacji i przygotowania rekomendacji działań retencyjnych.

Projekt pokazuje jeden z elementów większego rozwiązania. Pełny proces mógłby obejmować również automatyczne aktualizowanie bazy klientów oraz dodatkowe workflowy uruchamiające działania na podstawie wyników analizy.

## Jak działa workflow

```text
Schedule Trigger — cykliczne uruchomienie
              ↓
Google Sheets — pobranie danych klientów
              ↓
Code — obliczenie wskaźnika ryzyka odejścia
              ↓
OpenAI — analiza sytuacji klienta i rekomendacje
              ↓
Code — przygotowanie uporządkowanego wyniku analizy
              ↓
Google Sheets — zapis wyników dla klientów
              ↓
Code — przygotowanie zbiorczego podsumowania
              ↓
Gmail — wysłanie raportu e-mail
```

## Cel projektu

- automatyzacja cyklicznej analizy aktywności klientów,
- identyfikowanie sygnałów mogących wskazywać na ryzyko odejścia klienta,
- obliczanie wskaźnika churn risk na podstawie zdefiniowanych reguł,
- wykorzystanie AI do interpretacji sytuacji poszczególnych klientów,
- generowanie rekomendacji działań retencyjnych,
- przygotowywanie przykładowych, spersonalizowanych wiadomości,
- zapisywanie wyników analiz w Google Sheets,
- agregowanie wyników dla całej bazy klientów,
- automatyczne wysyłanie zbiorczego raportu e-mailem.

---

## Krok 0 – Przygotowanie Google Sheets

Plik Google Sheets `StayPulse AI – Demo Database` zawiera dwie zakładki.

### Zakładka `Customers`

Przechowuje dane klientów wykorzystywane w analizie.

Nagłówki kolumn:

`customer_id`, `customer_name`, `customer_segment`, `last_purchase_days`, `orders_last_90d`, `orders_prev_90d`, `avg_order_value`, `cancelled_orders_90d`, `returns_90d`, `support_tickets_90d`, `loyalty_points`, `last_feedback`.

Najważniejsze pola:

- `customer_id` – unikalny identyfikator klienta,
- `customer_segment` – segment klienta,
- `last_purchase_days` – liczba dni od ostatniego zakupu,
- `orders_last_90d` – liczba zamówień z ostatnich 90 dni,
- `orders_prev_90d` – liczba zamówień z poprzednich 90 dni,
- `avg_order_value` – średnia wartość zamówienia,
- `cancelled_orders_90d` – liczba anulowanych zamówień,
- `returns_90d` – liczba zwrotów,
- `support_tickets_90d` – liczba zgłoszeń do obsługi klienta,
- `loyalty_points` – liczba punktów lojalnościowych,
- `last_feedback` – ostatnia opinia lub informacja zwrotna od klienta.

### Zakładka `Retention_Analysis`

Przechowuje wyniki kolejnych analiz.

Nagłówki kolumn:

`analysis_date`, `customer_id`, `customer_name`, `customer_segment`, `churn_score`, `churn_risk`, `risk_factors`, `primary_churn_reason`, `customer_sentiment`, `retention_strategy`, `recommended_action`, `suggested_message`, `priority`, `analysis_summary`.

Oddzielenie danych wejściowych od historii analiz pozwala zachowywać wyniki kolejnych uruchomień workflow.

### Dane demonstracyjne

Baza zawiera 12 przykładowych klientów o różnych zachowaniach zakupowych, aktywności i opiniach. Wszystkie rekordy są fikcyjne — projekt nie wykorzystuje rzeczywistych danych klientów żadnej firmy.

---

## Krok 1 – Schedule Trigger

Workflow rozpoczyna się od node'a Schedule Trigger, który odpowiada za cykliczne uruchamianie analizy.

Podczas budowy i testowania workflow można uruchamiać ręcznie. Po skonfigurowaniu harmonogramu analiza może wykonywać się automatycznie, bez konieczności ręcznego uruchamiania.

## Krok 2 – Google Sheets: Get Customers

Node Google Sheets pobiera rekordy z zakładki `Customers`.

Każdy wiersz reprezentuje jednego klienta. Dane wszystkich klientów są przekazywane do dalszego przetwarzania w ramach jednego uruchomienia workflow.

## Krok 3 – Code: Calculate Churn Risk

To pierwszy etap analityczny workflow.

Node Code analizuje dostępne dane klienta i oblicza wskaźnik ryzyka odejścia. Wykorzystuje między innymi:

- czas od ostatniego zakupu,
- liczbę zamówień w ostatnich 90 dniach,
- porównanie aktywności zakupowej z poprzednim okresem,
- anulowane zamówienia,
- zwroty,
- zgłoszenia do obsługi klienta,
- pozostałe informacje o kliencie.

Na podstawie tych sygnałów system przygotowuje wynik liczbowy oraz przypisuje poziom ryzyka:

- `LOW` – niskie ryzyko,
- `MEDIUM` – średnie ryzyko,
- `HIGH` – wysokie ryzyko.

Przygotowywane są również informacje o czynnikach ryzyka, które zostaną wykorzystane przez model AI.

**Ważne:** ocena ryzyka jest oparta na zdefiniowanych regułach. Nie jest wynikiem wytrenowanego modelu machine learning.

## Krok 4 – Retention Analyst (OpenAI)

Dane klienta wraz z obliczonym wskaźnikiem ryzyka trafiają do modelu OpenAI.

Model przygotowuje:

- interpretację sytuacji klienta,
- możliwy główny powód ryzyka odejścia,
- ocenę nastroju klienta na podstawie dostępnych informacji,
- rekomendowaną strategię retencyjną,
- konkretne sugerowane działanie,
- przykładową spersonalizowaną wiadomość,
- priorytet działania,
- krótkie podsumowanie analizy.

Wykorzystywany model: `gpt-4.1-mini`.

Odpowiedź jest zwracana w formacie JSON, co ułatwia dalsze przetwarzanie i mapowanie danych w kolejnych node'ach.

AI nie oblicza samodzielnie wskaźnika churn risk. Otrzymuje wcześniej przygotowaną ocenę i koncentruje się na interpretacji oraz rekomendacjach.

## Krok 5 – Code: Prepare Retention Report

Wynik z OpenAI jest łączony z danymi klienta i informacjami przygotowanymi na etapie obliczania ryzyka.

Node Code porządkuje dane i przygotowuje kompletny rekord analizy. Każdy klient jest przetwarzany osobno, dzięki czemu z jednego uruchomienia workflow powstaje osobny wynik dla każdego rekordu wejściowego.

## Krok 6 – Google Sheets: Save Retention Analysis

Każdy przygotowany rekord jest zapisywany w zakładce `Retention_Analysis`.

Zapisywane są między innymi:

- identyfikator i nazwa klienta,
- segment klienta,
- wskaźnik i poziom ryzyka,
- czynniki ryzyka,
- możliwy powód odejścia,
- analiza nastroju klienta,
- rekomendowana strategia,
- sugerowane działanie,
- przykładowa wiadomość,
- priorytet,
- podsumowanie analizy.

Wyniki są dopisywane do historii analiz, dzięki czemu kolejne uruchomienia mogą tworzyć następne wpisy dla tych samych klientów.

## Krok 7 – Code: Build Daily Summary

Po zapisaniu analiz workflow agreguje wyniki z bieżącego uruchomienia i przygotowuje zbiorcze podsumowanie dla wszystkich analizowanych klientów.

Zamiast wysyłać osobną wiadomość dla każdego klienta, system tworzy jeden raport obejmujący całą analizowaną grupę.

## Krok 8 – Gmail: Send Daily Report

Ostatnim etapem jest wysłanie raportu przez Gmail.

Wiadomość zawiera zbiorcze podsumowanie analizy i informacje o zidentyfikowanych poziomach ryzyka. Raport może służyć jako punkt wyjścia do ustalenia priorytetów i zaplanowania działań retencyjnych.

---

## Najważniejsze możliwości projektu

- **Customer Risk Scoring** – automatyczne obliczanie wskaźnika ryzyka odejścia klienta.
- **Customer Behavior Analysis** – analiza zmian aktywności zakupowej i innych sygnałów.
- **AI Retention Analyst** – interpretacja sytuacji klienta i wskazywanie możliwych przyczyn problemu.
- **Retention Recommendations** – propozycje konkretnych działań pomagających utrzymać klienta.
- **Personalized Messages** – generowanie przykładowych wiadomości dopasowanych do sytuacji klienta.
- **Analysis History** – zapisywanie kolejnych analiz w Google Sheets.
- **Daily Reporting** – automatyczne zbiorcze raporty e-mail.

## Wykorzystane technologie

- n8n – orkiestracja i automatyzacja workflow,
- OpenAI GPT-4.1-mini – analiza sytuacji klientów i generowanie rekomendacji,
- Google Sheets – baza demonstracyjna i historia analiz,
- Gmail – automatyczna wysyłka raportów,
- JavaScript – obliczanie ryzyka, przetwarzanie danych i agregowanie raportów.

## Ważne informacje o projekcie

StayPulse AI jest projektem demonstracyjnym przygotowanym z wykorzystaniem fikcyjnych danych.

Ocena ryzyka odejścia klienta jest obliczana na podstawie reguł i dostępnych sygnałów. Model AI nie jest trenowany na danych historycznych i nie stanowi zweryfikowanego modelu predykcyjnego.

Workflow analizuje dane dostępne w zakładce `Customers`. Nie pobiera automatycznie informacji z rzeczywistego sklepu internetowego, CRM ani systemu sprzedażowego. Aktualizacja danych wejściowych wymaga zewnętrznego źródła lub dodatkowego mechanizmu zasilającego arkusz.

Projekt pokazuje, jak połączyć klasyczną logikę analityczną, model językowy i automatyzację raportowania w jednym procesie.

---

# ENGLISH VERSION

# StayPulse AI – Customer Retention & Churn Intelligence Agent

## Project: customer churn risk analysis → AI-powered insights → retention recommendations → automated email report

Retaining existing customers is just as important as acquiring new ones. A decline in purchase frequency, a longer gap since the last order, returns, cancellations or negative feedback can indicate that a customer relationship needs attention.

**StayPulse AI** is a demo workflow built with n8n. It analyzes customer data, calculates a churn risk score and uses AI to interpret each customer's situation and prepare retention recommendations.

This project demonstrates one part of a larger solution. A complete process could also include automatic customer database updates and additional workflows that trigger actions based on the analysis results.

## How the workflow works

```text
Schedule Trigger — scheduled execution
              ↓
Google Sheets — retrieve customer data
              ↓
Code — calculate churn risk score
              ↓
OpenAI — customer analysis and recommendations
              ↓
Code — prepare structured analysis results
              ↓
Google Sheets — save customer analyses
              ↓
Code — build consolidated summary
              ↓
Gmail — send email report
```

## Project goals

- automate recurring customer activity analysis,
- identify signals that may indicate customer churn risk,
- calculate churn risk scores using predefined rules,
- use AI to interpret individual customer situations,
- generate retention recommendations,
- prepare example personalized messages,
- save analysis results in Google Sheets,
- aggregate results across the customer database,
- automatically send consolidated email reports.

---

## Step 0 – Google Sheets preparation

The Google Sheets document `StayPulse AI – Demo Database` contains two tabs.

### `Customers` tab

Stores customer data used for the analysis.

Column headers:

`customer_id`, `customer_name`, `customer_segment`, `last_purchase_days`, `orders_last_90d`, `orders_prev_90d`, `avg_order_value`, `cancelled_orders_90d`, `returns_90d`, `support_tickets_90d`, `loyalty_points`, `last_feedback`.

Selected fields:

- `customer_id` – unique customer identifier,
- `customer_segment` – customer segment,
- `last_purchase_days` – days since the last purchase,
- `orders_last_90d` – number of orders in the last 90 days,
- `orders_prev_90d` – number of orders in the previous 90 days,
- `avg_order_value` – average order value,
- `cancelled_orders_90d` – number of cancelled orders,
- `returns_90d` – number of returns,
- `support_tickets_90d` – number of customer support tickets,
- `loyalty_points` – loyalty points balance,
- `last_feedback` – latest customer feedback.

### `Retention_Analysis` tab

Stores the results of subsequent analyses.

Column headers:

`analysis_date`, `customer_id`, `customer_name`, `customer_segment`, `churn_score`, `churn_risk`, `risk_factors`, `primary_churn_reason`, `customer_sentiment`, `retention_strategy`, `recommended_action`, `suggested_message`, `priority`, `analysis_summary`.

Separating input data from analysis history makes it possible to preserve results from subsequent workflow executions.

### Demo data

The database contains 12 sample customers with different purchasing patterns, activity levels and feedback. All records are fictional. No real company customer data is used.

---

## Step 1 – Schedule Trigger

The workflow starts with a Schedule Trigger node, which is responsible for running the analysis on a recurring basis.

During development and testing, the workflow can also be started manually. Once configured, the schedule allows the analysis to run automatically.

## Step 2 – Google Sheets: Get Customers

The Google Sheets node retrieves customer records from the `Customers` tab.

Each row represents one customer. All customer records are passed to the next processing stage within a single workflow execution.

## Step 3 – Code: Calculate Churn Risk

This is the first analytical stage of the workflow.

The Code node evaluates the available customer data and calculates a churn risk score. It considers signals such as:

- time since the last purchase,
- number of orders in the last 90 days,
- comparison of purchasing activity with the previous period,
- cancelled orders,
- returns,
- customer support tickets,
- other available customer information.

Based on these signals, the system generates a numerical score and assigns a risk level:

- `LOW` – low risk,
- `MEDIUM` – medium risk,
- `HIGH` – high risk.

The node also prepares information about risk factors for the AI analysis.

**Important:** this is a rule-based assessment, not the output of a trained machine learning model.

## Step 4 – Retention Analyst (OpenAI)

Customer data and the calculated risk score are sent to the OpenAI model.

The model prepares:

- an interpretation of the customer's situation,
- a possible primary churn reason,
- an assessment of customer sentiment based on the available information,
- a recommended retention strategy,
- a specific suggested action,
- an example personalized message,
- an action priority,
- a short analysis summary.

Model used: `gpt-4.1-mini`.

The response is returned in JSON format, making it easier to process and map the results in subsequent workflow nodes.

AI does not calculate the churn risk score itself. It receives the previously calculated assessment and focuses on interpretation and recommendations.

## Step 5 – Code: Prepare Retention Report

The OpenAI output is combined with customer data and the information generated during the risk calculation stage.

The Code node structures the data and prepares a complete customer analysis record. Each customer is processed individually, so a single workflow execution produces a separate result for every input customer.

## Step 6 – Google Sheets: Save Retention Analysis

Each prepared record is saved in the `Retention_Analysis` tab.

The stored fields include:

- customer ID and name,
- customer segment,
- churn score and risk level,
- risk factors,
- possible churn reason,
- customer sentiment,
- recommended strategy,
- suggested action,
- example personalized message,
- priority,
- analysis summary.

The results are appended to the analysis history, allowing subsequent executions to create additional records for the same customers.

## Step 7 – Code: Build Daily Summary

After saving the analyses, the workflow aggregates the results from the current execution and prepares a consolidated summary for all analyzed customers.

Instead of sending a separate email for every customer, the system generates one report covering the entire analyzed group.

## Step 8 – Gmail: Send Daily Report

The final stage sends the report using Gmail.

The email contains a consolidated analysis summary and information about the identified risk levels. It can be used as a starting point for setting priorities and planning retention activities.

---

## Key project capabilities

- **Customer Risk Scoring** – automated calculation of customer churn risk scores.
- **Customer Behavior Analysis** – analysis of changes in purchasing activity and other signals.
- **AI Retention Analyst** – interpretation of customer situations and identification of possible issues.
- **Retention Recommendations** – suggested actions to help retain customers.
- **Personalized Messages** – generation of example messages tailored to each customer's situation.
- **Analysis History** – storage of subsequent analyses in Google Sheets.
- **Daily Reporting** – automated consolidated email reports.

## Technologies used

- n8n – workflow orchestration and automation,
- OpenAI GPT-4.1-mini – customer analysis and recommendation generation,
- Google Sheets – demo database and analysis history,
- Gmail – automated report delivery,
- JavaScript – risk calculation, data processing and report aggregation.

## Important project notes

StayPulse AI is a demonstration project built using fictional data.

Customer churn risk is calculated using predefined rules and available signals. The AI model is not trained on historical customer data and is not a validated predictive model.

The workflow analyzes the data available in the `Customers` tab. It does not automatically retrieve information from a real online store, CRM or sales system. Updating the input data requires an external source or an additional mechanism to populate the spreadsheet.

The project demonstrates how traditional analytical logic, a language model and automated reporting can be combined into a single workflow.
