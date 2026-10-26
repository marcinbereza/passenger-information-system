# System informacji pasażerskiej oparty o agregację, wizualizację i analizę dostępności zbiorowej

## Streszczenie
Dostępność publicznego transportu zbiorowego ma istotne znaczenie dla codziennego funkcjonowania mieszkańców i możliwości realizacji ich podstawowych potrzeb życiowych. Dotychczasowe opracowania wykorzystują wskaźniki ilościowe, wartości syntetyczne oraz wyniki badań ankietowych, przedstawiając złożoną sytuację transportową i uwarunkowania danego obszaru w ramach podziału administracyjnego. Pozwala to na porównywanie poszczególnych obszarów oraz obserwowanie zachodzących w nich zmian. W pracy przyjęto natomiast podejście ukierunkowane na określenie rzeczywistych możliwości realizacji konkretnych podróży wynikających z obowiązujących rozkładów jazdy.

W ramach pracy opracowano system umożliwiający pozyskiwanie danych rozkładowych z wielu źródeł oraz ich integrację we wspólny model danych. Wykorzystano nierelacyjną bazę danych MongoDB oraz algorytm RAPTOR wraz z przygotowanymi strukturami numerycznymi, a interfejs użytkownika opracowano z wykorzystaniem biblioteki React. Opracowane rozwiązanie umożliwia eksplorację zintegrowanej sieci transportowej, wyznaczanie połączeń oraz przeprowadzenie i prezentację wyników analizy dostępności transportowej, umożliwiając przechodzenie od ogólnego obrazu dostępności do poszczególnych obszarów, rozkładów jazdy i kursów, a także do konkretnych połączeń.

Na podstawie opracowanego systemu przeprowadzono analizę możliwości podróży pomiędzy obszarami Polski, a właściwymi miastami wojewódzkimi w ramach scenariusza obejmującego poranny dojazd oraz popołudniowy powrót. Dla obu kierunków określono parametry podróży pozwalające na ich bezpośrednie porównanie. Uzyskane wyniki pokazały, że sama liczba dostępnych kursów nie przesądza o warunkach podróży. Istotne znaczenie ma również ich wzajemne skomunikowanie, a w szczególności możliwość wykorzystania kolejnych kursów do sprawnej realizacji przesiadek, co wpływa na czas oczekiwania i całkowity czas podróży. Analiza pozwoliła również wskazać przestrzenne różnice w dostępności transportowej pomiędzy poszczególnymi obszarami.

## Prezentacja
![Slide1](Slides/Slide1.PNG)
![Slide2](Slides/Slide2.PNG)
![Slide3](Slides/Slide3.PNG)
![Slide4](Slides/Slide4.PNG)
![Slide5](Slides/Slide5.PNG)
![Slide6](Slides/Slide6.PNG)
![Slide7](Slides/Slide7.PNG)
![Slide8](Slides/Slide8.PNG)
![Slide9](Slides/Slide9.PNG)
![Slide10](Slides/Slide10.PNG)
![Slide11](Slides/Slide11.PNG)
![Slide12](Slides/Slide12.PNG)
![Slide13](Slides/Slide13.PNG)
![Slide14](Slides/Slide14.PNG)
![Slide15](Slides/Slide15.PNG)
![Slide16](Slides/Slide16.PNG)
![Slide17](Slides/Slide17.PNG)
![Slide18](Slides/Slide18.PNG)
![Slide19](Slides/Slide19.PNG)
![Slide20](Slides/Slide20.PNG)
![Slide21](Slides/Slide21.PNG)
![Slide22](Slides/Slide22.PNG)
![Slide23](Slides/Slide23.PNG)
![Slide24](Slides/Slide24.PNG)


## Uruchamianie projektu
Projekt składa się z dwóch niezależnych modułów uruchomieniowych: modułu zasilania i przygotowania danych oraz modułu aplikacji internetowej. Oba korzystają z tej samej bazy danych, ale realizują odrębne zadania i mogą być uruchamiane niezależnie, w zależności od aktualnych potrzeb.

### Moduł zasilania danych
Moduł zasilania odpowiada za import danych rozkładowych, ich aktualizację i dalsze przetwarzanie. Udostępnia `interfejs wiersza poleceń (CLI)`, który pozwala uruchamiać poszczególne operacje za pomocą odpowiednich flag. Umożliwia między innymi pełne zasilenie bazy, aktualizację danych wybranych przewoźników lub określonych kategorii danych, przygotowanie struktur wykorzystywanych do wyznaczania połączeń, wykonanie analizy dostępności transportowej oraz utworzenie kopii zapasowych.

Uruchomienie i przejście do narzędzia CLI
```powershell
docker compose --profle import up -d
docker exec -it loader bash
```

Wyłączenie serwisów
```powershell
docker compose --profile import down
```


Moduł ten wykorzystuje odrębne środowisko uruchomieniowe, zawierające również biblioteki wymagane do przetwarzania danych i wykonywania obliczeń. Rozdzielenie go od aplikacji internetowej pozwala uruchamiać bardziej zasobochłonne operacje niezależnie od serwera obsługującego zapytania użytkowników.


GTFS Data Pipeline Menager
```powershell
options:
  -h, --help              show this help message and exit
  -c, --clear             Whipe the whole database
  -r, --reload            Whipe and load again database
  -u, --update CITY_ID [CITY_ID ...]    Clear given cities
  -g, --groups            Recompile stop_groups collection.
  --routes [CITY_ID ...]  Reload agency and routes
  --trips                 Reload trips
  --stats                 Recompile h3_stats collection.
  --shapes                Reload only geometry shapes collection

  --raptor                Recompile raptor cache.
  --footpath              Create numpy footpaths cache.
  --cities                Adds cities collection from configuration file.
  --capitals              Adds voivodeship capitals to h3 indexes in resolution 7.

  --analytics [VOIVODESHIP ...]   Run analysis for the specified cities or all if none are specified
  --aggregate               Aggregate h3_analysis
  --date DATE               Analysis date (format: YYYY-MM-DD or MM-DD) [defalut: today]
  --backup                  Create backup (whole databse or single collection).
  --restore FILENAME        Restore data from file .tar.gz
  --collection COLLECTION   Name of single collection (optional)
```

### Aplikacja internetowa
Drugi moduł obejmuje aplikację internetową wraz z serwerem API. Interfejs użytkownika został opracowany z wykorzystaniem biblioteki `React`, natomiast serwer obsługujący zapytania i komunikację z bazą danych wykorzystuje `Flask`. Moduł umożliwia eksplorację zintegrowanej sieci transportowej, przeglądanie rozkładów jazdy, wyznaczanie połączeń oraz prezentację wyników analizy dostępności transportowej.

Aplikacja korzysta z wcześniej przygotowanych danych i struktur, dzięki czemu nie wymaga uruchamiania procesu importu przy każdym starcie. Oddzielenie jej od modułu zasilania pozwala również ograniczyć wymagania środowiska obsługującego zapytania użytkowników i niezależnie zarządzać procesami przygotowania danych oraz działania aplikacji.

Uruchomienie aplikacji
```powershell
docker compose --profile app up -d
```

Wyłączenie aplikacji
```powershell
docker compose --profile app down
```



### Pozostałe komendy
Przejście do bazy danych MongoDB 
```powershell
docker exec -it mongo mongosh -u commuter -p Y29tbXV0ZXI= --authenticationDatabase admin
```

Inicjalizacja środowiska developerskiego
```powershell
docker run --rm -it -v %cd%:/code -w /code node:25-alpine sh -c "npm create vite@6.4 app -- --template react && cd app/ && npm install --save @vis.gl/react-maplibre maplibre-gl @tanstack/react-query"
```