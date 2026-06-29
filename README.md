# Analiza Profilu Behawioralno-Finansowego Klientów Banku

![Podgląd Dashboardu Głównego](images/dashboard_main.png)

## Cel Projektu

Projekt stanowi kompleksową analizę zachowań zakupowych oraz profili ryzyka kredytowego na próbie 210 aktywnych rachunków bankowych. Celem biznesowym było zidentyfikowanie powtarzalnych wzorców konsumenckich oraz segmentacja portfela, co pozwala na optymalizację strategii przyznawania limitów kredytowych oraz minimalizację ryzyka. Wnioski z analizy ułatwiają dopasowanie podaży kapitału do najbardziej dochodowych segmentów działalności instytucji finansowej.

---

## Etap 1: Przygotowanie Danych i Budowa Modelu (ETL)

W pierwszej fazie projektu przetworzono surowe, zanonimizowane dane z płaskiego pliku CSV (7 atrybutów numerycznych), aby dostosować je do standardów analitycznych oraz wymogów silnika relacyjnego.

### Ekstrakcja i Transformacja (Power Query)

* **Standaryzacja typów danych:** Zniwelowano niespójności regionalne poprzez konwersję separatorów dziesiętnych (zamiana kropek na przecinki) oraz rzutowanie kolumn na typ dziesiętny.
* **Tworzenie kluczy:** Wygenerowano unikalny identyfikator (`ID_Klienta`) na bazie indeksu, co umożliwiło późniejsze powiązanie tabel.
* **Dyskretyzacja:** Utworzono równomierne koszyki (ze stałym krokiem 0,25) dla bieżącego salda konta (`current_balance`), aby zapobiec rozproszeniu danych na wykresach słupkowych.

### Model Relacyjny i DAX

* **Dekompozycja tabel:** Zgodnie z dobrymi praktykami normalizacji, surowe dane podzielono na dwie encje w relacji 1:N:
  * **Tabela Wymiaru (`Konto_Klienta`):** Zawiera m.in. limity kredytowe, bieżące saldo oraz prognozę spłacalności.
  * **Tabela Faktów (`Aktywnosc_Karty`):** Rejestruje wolumen wydatków, nadpłaty oraz najwyższe jednostkowe transakcje.
* **Wzbogacenie modelu:** Przy użyciu języka DAX zaimplementowano logiczną kategoryzację klientów na podstawie przyznanego limitu (kolumna `Kategoria_Limitu`: Niski, Średni, Wysoki Limit).

![Schemat Modelu Relacyjnego](images/data_model.png)

---

## Etap 2: Raportowanie i Wizualizacja

Na przygotowanym fundamencie danych zbudowano interaktywny panel menedżerski. Zastosowano mechanizmy filtrowania krzyżowego, umożliwiające wielowymiarową eksplorację portfela.

### Kluczowe Elementy Dashboardu

1. **Wskaźniki KPI (Karty):** Agregują najważniejsze metryki portfela, wskazując m.in. średni limit na poziomie 3,26 oraz wysoki ogólny wskaźnik prawdopodobieństwa pełnej spłaty (87,1%).
2. **Korelacja Limitu Kredytowego z Wydatkami (Wykres punktowy):** Dowodzi silnej, dodatniej korelacji nieliniowej. Uwidacznia moment "odbicia", w którym przekroczenie limitu 3,2 skutkuje gwałtownym przyspieszeniem generowanych obrotów.
3. **Segmentacja Portfela (Wykres pierścieniowy):** Prezentuje udział poszczególnych kategorii limitów kredytowych, służąc jednocześnie jako interaktywny filtr dla całego raportu.
4. **Zasobność a Transakcyjność (Wykres słupkowy zgrupowany):** Ilustruje zależność pomiędzy koszykami salda a średnią wartością najwyższej, jednorazowej transakcji zakupowej.

![Analiza Korelacji - Zrzut Ekranu](images/scatter_plot_correlation.png)

---

## Kluczowe Wnioski Biznesowe

* **Wysoka rentowność polityki kredytowej:** Strategiczne podnoszenie limitów jest bezpośrednim stymulatorem popytu. Klienci z limitami oscylującymi wokół wartości 4,0 generują wydatki przekraczające wolumen 20,0.
* **Niskie ryzyko portfela:** Średnie prawdopodobieństwo całkowitej spłaty zadłużenia wynoszące 87,1% świadczy o dużym bezpieczeństwie obecnego modelu biznesowego.
* **Potrzeba obsługi Premium:** Zaobserwowano, że wzrost środków na koncie lawinowo podnosi wartość pojedynczych transakcji. Klienci z najwyższych koszyków z łatwością przekraczają próg wydatku 6,5, co wymaga od systemów bankowych gotowości do szybkiej i elastycznej autoryzacji dużych kwot.

---

## Technologie i Narzędzia

* **Microsoft Power BI** (Power Query, DAX, Modelowanie Danych, Wizualizacja Danych)
* **Czyszczenie Danych / ETL**
* **Analityka Biznesowa i Finansowa**