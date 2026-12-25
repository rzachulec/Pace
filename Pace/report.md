# Systemy Mobilne i Multimedia - Projekt

Jan Narożny
264243

W ramach zajęć projektowych wykonać należało aplikację prezentującą multimedia, jako projekt zawierający elementy związanie z ich przetwarzaniem i prezentowaniem. Moja aplikacja nie dotyczy bezpośrednio multimediów, jednak jest wynikiem pomysłu na rozwiązanie problemu którego nigdy do końca nie zrealizowałem.

## Logo


| Typ | Logo | Logo w kontekście ekranu |
|-----|------|--------------------------|
|Domyślny| <img src='logo_1024.png' width="300" /> | <img src='simulator_screenshot_B994F688-E139-4956-AD83-F2ED282B416A.png' width="200" />|
|Ciemny | <img src='logo_dark_1024.png' width="300" /> | <img src='simulator_screenshot_5783E0DA-E0B7-4615-BA0B-FC581E6A7ADD.png' width="200" />|

## Sylwetki osób w grupie docelowej

Docelowa grupa użytkowników prowadzi 'aktywny' tryb życia w takim sensie że ich plan dnia stale się zmienia. Aby zapanować nad czasem wolnym który rozsiany jest w ciągu dnia na różne sposoby, należy usprawnić połączenie między listą zadań typu TODO a kalendarzem. Jest to o tyle trudne, że chociażby ustalenie ilości czasu potrzebnej na dane zadanie jest umiejętnością samą w sobie, to też usunięcie elementu decyzyjnego w postaci wyznaczania konkretnej daty i godziny pracy nad danym zadaniem może być dużym ułatwieniem, lub chociaż pierwszym krokiem, w kierunku lepszego korzystania z kalendarza. Wymaga jednak sprawnego poruszania się w środowisu cyfrowym, aby samo używanie aplikacji nie było zbyt obciążające; niemniej rozwiązanie jest kierowane do osób które aktywnie korzystają z urządzeń mobilnych w codziennym funkcjonowaniu.

## Wymagania Funkcjonalne i Niefunkcjonalne

Główna funkcjonalność aplikacji polega na umożliwieniu dodawania wydarzeń do kalendarza bez ręcznego przypisywania daty i czasu dla wydarzenia, dzięki algorytmowi który podejmuje tą decyzję za użytkownika. Dzięki temu w minimalnym przypadku użytkownik może podać jedynie przewidywaną długość trwania zadania, oraz opcjonalnie jego nazwę, a algorytm sam wybierze dogodną datę i godzinę jego wykonania. W ten sposób można skutecznie i łatwo wypełnić luki w kalendarzu i przypisać zadaniom do wykonania konkretne ramy czasowe.
Aby zapewnić optymalne działanie algorytmu, użytkownik może podać więcej informacji o wydarzeniu. Przede wszystkim, wydarzenia w kalendarzu zyskują nowy atrybut, który określa czy ustalona data może być zmieniona czy nie, oraz towarzyszący atrybut określający jego priorytetowość, oraz ile razy wydarzenie było już przekładane na inny termin. Dzięki tym informacjom, algorytm może przeorganizować wydarzenia aby zadania z wyższym stopniem *pilności* zostały wykonane szybciej niż te z niższym, z poszanowaniem wydarzeń które muszą zostać wykonane w nadanych im terminach. Dzięki temu oznaczenie zadania jako *pilne* nie jest jedynie informacją od użytkownika dla użytkownika, ale też realną zmienną określającą bezpośrednio jaki termin zostanie przypisany wydarzeniu. 
Kolejnym elementem jest integracja czynnika geograficznego. W podstawowym wydaniu wydarzenia umieszczane są w kalendarzu z poszanowaniem wybranego marginesu odstępu czasu między wydarzeniami. Natomiast stosowane przez użytkowników kalendarze często korzystają z przypisanej wydarzeniom lokalizacji żeby informować użytkowników na przykład o czasie dojazdów. Tą funkcjonalność można rozszerzyć o dobieranie odpowiednich przerw między wydarzeniami, w sytuacji w której użytkownik poda lokalizację wydarzenia, oraz sąsiadujące względem wybranego terminu wydarzenia mają przypisaną lokalizację. Przykładowo, jeśli w kalendarzu widnieją wydarzenia takie jak zajęcia na uczelni, to przypisanie dodawanemu wydarzeniu lokalizacji na przykład miejsca zamieszkania będzie skutkowało wydłużeniem stałego marginesu czasowego o przewidywany czas dojazdu. Jeśli wydarzenie ma przypisaną lokalizację, to lokalizacja ta wykorzystana zostanie do obliczenia sumarycznej długości czasu wykonywania, określonej z uwzględnieniem czasu dojazdu z poprzedzającego wydarzenia oraz do następnego wydarzenia, i w ten sposób wpłynie na przypisany jej termin wykonania. 
Wydarzenia dodawane przez aplikację są natychmiast dodawane do zewnętrznego kalendarza, oraz do lokalnej bazy danych aplikacji, co umożliwia przypisanie wydarzeniom dodatkowych atrybutów, przy jednoczesnym zapewnieniu synchronizacji wydarzeń między urządzeniami użytkownika. Jeśli aplikacja miała by wersję desktop, dodatkowe metadane mogły by być synchronizowane jako notatka do wydarzenia. Dodatkowym atutem tego rozwiązania jest brak wymogu posiadania konta użytkownika i połączenia z internetem, co może być zaletą dla świadomych użytkowników, a na pewno jest wygodne i bezpieczne. 

### Wymagania Fukncjonalne

#### Zarządzanie zadaniami

1. Aplikacja umożliwia dodanie nowego zadania podając jedynie przewidywany czas trwania (30, 60, 90 lub 120 minut) — tytuł jest opcjonalny.
2. Użytkownik może nadać zadaniu nazwę opisującą jego treść.
3. Każde zadanie posiada atrybut priorytetu przyjmujący wartości: *Low*, *Regular*, *High*, który wpływa na kolejność automatycznego planowania.
4. Każde zadanie posiada atrybut typu umieszczenia: *Static* (termin jest stały i nie może być przez algorytm przesunięty) lub *Dynamic* (algorytm może swobodnie zmienić termin wykonania).
5. Użytkownik może przypisać do zadania lokalizację, wyszukując miejsce po nazwie lub adresie (integracja z MapKit).
6. Użytkownik może skorzystać z bieżącej lokalizacji GPS urządzenia jako lokalizacji zadania.
7. Użytkownik może ręcznie wskazać datę i godzinę rozpoczęcia zadania za pomocą selektora daty.
8. Użytkownik może edytować wszystkie atrybuty istniejącego zadania.
9. Użytkownik może usunąć zadanie; usunięcie jest odzwierciedlane w systemowym kalendarzu.

#### Automatyczne planowanie

10. Funkcja *Auto-Schedule* automatycznie wybiera dla zadania najbliższy dostępny termin mieszczący się w skonfigurowanych godzinach aktywności użytkownika, z zachowaniem wymaganego marginesu przerwy między wydarzeniami.
11. Algorytm respektuje zdefiniowane przez użytkownika dni robocze — nowe zadania nie są planowane w wyłączonych dniach, chyba że użytkownik wyraźnie zatwierdzi wyjątek.
12. Algorytm uwzględnia priorytet zadań: zadania o wyższym priorytecie są umieszczane wcześniej niż zadania o niższym priorytecie, z zachowaniem terminów wydarzeń *Static*.
13. Jeśli zadanie lub sąsiadujące z nim w kalendarzu wydarzenie ma przypisaną lokalizację, algorytm wydłuża przerwę między wydarzeniami o szacowany czas dojazdu, obliczany dla wybranego środka transportu.

#### Integracja z kalendarzem systemowym

14. Każde nowo dodane zadanie jest natychmiast zapisywane w systemowym kalendarzu Apple (EventKit), co zapewnia synchronizację między urządzeniami użytkownika.
15. Zmiany (edycja, usunięcie) są propagowane do systemowego kalendarza w czasie rzeczywistym.
16. Aplikacja pobiera i wyświetla istniejące wydarzenia z kalendarza systemowego, umożliwiając algorytmowi uwzględnienie wcześniej zaplanowanych pozycji.

#### Widoki i nawigacja

17. Widok *Today* prezentuje bieżące i nadchodzące zadania na dany dzień wraz z wizualnym wskaźnikiem postępu dnia i aktualnej godziny.
18. Widok *Schedule* wyświetla harmonogram tygodniowy w układzie pionowym z podziałem na dni i godziny, z obsługą trybu poziomego ekranu.
19. Aplikacja obsługuje zarówno orientację pionową, jak i poziomą na iPhone'ie oraz macOS (Catalyst), dostosowując układ interfejsu do dostępnej przestrzeni.

#### Powiadomienia

20. Aplikacja wysyła lokalne powiadomienia systemowe przed planowanym rozpoczęciem zadania z konfigurowalnym wyprzedzeniem.
21. Powiadomienia zawierają akcje szybkiej odpowiedzi: *Wyświetl szczegóły*, *Rozpocznij teraz* oraz *Oznacz jako wykonane*.

#### Ustawienia

22. Użytkownik może skonfigurować godziny granic doby: godzinę wstania i godzinę pójścia spać — algorytm nie planuje zadań poza tym przedziałem.
23. Użytkownik może określić preferowane godziny pracy (od–do) oraz aktywne dni tygodnia.
24. Użytkownik może ustawić maksymalną dzienną liczbę godzin pracy, której algorytm nie przekroczy przy planowaniu.
25. Użytkownik może skonfigurować minimalny czas przerwy między zadaniami (margines).
26. Użytkownik może wybrać domyślny środek transportu (samochód, pieszo, komunikacja miejska, rower), który jest stosowany przy obliczaniu czasu dojazdu.
27. Użytkownik może dostosować wygląd aplikacji: kolor akcentu interfejsu oraz ikonę aplikacji (wariant jasny / ciemny).
28. Aplikacja działa bez konta użytkownika i bez stałego połączenia z internetem — jedynym wyjątkiem jest obliczanie czasu dojazdu wymagające dostępu do usług mapowych.

### Wymagania Niefunkcjonalne

#### Platforma i kompatybilność

1. Aplikacja działa na urządzeniach z systemem iOS 18.2 lub nowszym.
2. Interfejs użytkownika zbudowany jest w całości w SwiftUI i dostosowuje układ do rozmiaru okna oraz orientacji urządzenia (portrait / landscape) bez osobnych widoków dla każdego przypadku.
3. Aplikacja poprawnie wyświetla się zarówno w trybie jasnym, jak i ciemnym, respektując ustawienie systemowe.

#### Wydajność

4. Funkcja *Auto-Schedule* zwraca sugestię terminu natychmiast dla zadań bez lokalizacji, ponieważ algorytm operuje wyłącznie na danych dostępnych lokalnie.
5. Obliczenia czasu dojazdu (geokodowanie i wyznaczanie tras przez MKDirections) wykonywane są na wątku pomocniczym, aby nie blokować interfejsu użytkownika w trakcie planowania zadania z lokalizacją.
6. Wyniki geokodowania i tras są obliczane jednorazowo podczas dodawania zadania i nie są ponawiane przy każdym ponownym uruchomieniu algorytmu planowania.

#### Prywatność i bezpieczeństwo

7. Wszystkie dane użytkownika (zadania, ustawienia) przechowywane są lokalnie na urządzeniu — aplikacja nie wysyła żadnych danych na zewnętrzne serwery.
8. Dostęp do kalendarza systemowego oraz lokalizacji urządzenia jest żądany tylko w momencie, gdy użytkownik aktywuje odpowiednią funkcję, zgodnie z wytycznymi Apple dotyczącymi uprawnień.
9. Dane kalendarza synchronizowane są między urządzeniami użytkownika za pośrednictwem infrastruktury iCloud (EventKit) bez pośrednictwa serwerów aplikacji.
10. Aplikacja nie wymaga założenia konta użytkownika ani podania żadnych danych osobowych.

#### Niezawodność i obsługa błędów

11. Brak uprawnień do kalendarza lub lokalizacji nie powoduje awarii aplikacji; w takiej sutyacji prezentowany jest stosowny komunikat i zachowywana jest dostępność pozostałych funkcji.
12. Brak połączenia z internetem nie uniemożliwia korzystania z podstawowych funkcji planowania; ogranicza jedynie obliczanie czasu dojazdu.

#### Używalność

13. Wizualna spójność interfejsu oparta jest na wytycznych Apple Human Interface Guidelines: natywne komponenty SwiftUI (Form, Picker, DatePicker, Sheet), systemowe ikony SF Symbols oraz dynamiczny akcent kolorystyczny wspólny dla całej aplikacji.
14. Użytkownik może wybrać spośród dziewięciu kolorów akcentu interfejsu; zmiana jest natychmiast widoczna we wszystkich widokach bez potrzeby ponownego uruchomienia aplikacji.
15. Minimalny niezbędny przepływ (dodanie zadania z automatycznym planowaniem) wymaga od użytkownika wykonania nie więcej niż czterech interakcji dotykowych.

#### Architektura i testowalność

16. Warstwa modelu odseparowana jest od warstwy widoku wzorcem MVVM z użyciem klas `ObservableObject` (`CalendarManager`, `StateManager`), co umożliwia niezależne testowanie logiki biznesowej.
17. `CalendarManager` korzysta z protokołu `CalendarProviding`, który abstrahuje dostęp do `EKEventStore`, umożliwiając podmienianie implementacji na atrapy (mock) w testach jednostkowych bez dostępu do rzeczywistego kalendarza systemowego.
18. Projekt zawiera zestaw testów jednostkowych (`PaceTests`) weryfikujących logikę planowania oraz zestaw testów interfejsu użytkownika (`PaceUITests`) pokrywający główne przepływy użytkownika w orientacji pionowej i poziomej.

## Testy z instrumentacją

Projekt zawiera dwa zestawy testów automatycznych.

### PaceTests — testy jednostkowe

Zaimplementowane w Swift Testing (`@testable import Pace`). Weryfikują logikę `StateManager` niezależnie od interfejsu użytkownika.

| Test | Weryfikowany warunek |
|------|----------------------|
| `dayLengthBasic` | `dayLength == sleepTime − wakeUpTime` dla typowego dnia |
| `dayLengthEarlyRiser` | Poprawna długość dla wczesnej pobudki |
| `dayLengthNightOwl` | Obsługa `sleepTime > 24` (pora snu po północy) |
| `percentageIsWithinBounds` | `percentageOfDay ∈ [0, 100]` |
| `workingDaysRoundTrip` | Kodowanie dni roboczych jako ciąg binarny |
| `wakeTimeChangeUpdatesLength` | Zmiana `wakeUpTime` natychmiast aktualizuje `dayLength` |

### PaceUITests — testy interfejsu z instrumentacją

Testy wchodzą w automatyczną interakcję z aplikacją poprzez XCTest (`XCUIApplication`). Systemowe alerty uprawnień (kalendarz, lokalizacja) są obsługiwane przez `addUIInterruptionMonitor`, dzięki czemu testy nie wymagają manualnej akceptacji.

| Grupa | Pokryte przypadki |
|-------|-------------------|
| Nawigacja po zakładkach | Domyślna zakładka przy uruchomieniu; przejście do każdej z trzech zakładek |
| Arkusz dodawania zadania | Otwarcie, obecność pola tytułu, wpisanie tekstu, zamknięcie |
| Widok tygodniowy | Obecność tekstu tygodnia, przyciski nawigacji |
| Orientacja pionowa | Widoczność przycisku *Add Task* i paska zakładek |
| Orientacja pozioma | Widoczność paska zakładek, arkusz dodawania zadania, zawartość widoku tygodniowego |
| Przejścia orientacji | portrait→landscape, landscape→portrait, czterokrotna zmiana orientacji z weryfikacją stanu UI |

`PaceUITestsLaunchTests` ustawia `runsForEachTargetApplicationUIConfiguration = true`, co powoduje, że Xcode powtarza każdy test dla każdej konfiguracji urządzenia zdefiniowanej w planie testów (różne modele iPhone'a, rozdzielczości, gęstości pikseli), bez powielania kodu. Każdy przebieg zapisuje zrzut ekranu jako załącznik XCTAttachment z opisem (`keepAlways`).

## Zasady UI/UX

### a) Personalizacja

Użytkownik może dostosować aplikację w zakładce *Edit*:

| Opcja | Dostępne wartości | Efekt |
|-------|-------------------|-------|
| Kolor akcentu | 9 predefiniowanych kolorów (blue, red, green, orange, purple, pink, yellow, teal, indigo) | Natychmiastowa zmiana koloru akcentu we wszystkich widokach bez restartu |
| Ikona aplikacji | Wariant jasny / ciemny | Zmiana ikony na ekranie głównym systemową metodą `setAlternateIconName` |
| Godzina wstania / snu | Suwaki liczbowe | Granice doby stosowane przez algorytm planowania i wskaźnik postępu dnia |
| Godziny pracy, dni robocze | Pola godzin, siedem przełączników | Okno czasowe planowania automatycznego |
| Margines między zadaniami | Suwak | Minimalna przerwa uwzględniana przez algorytm |
| Środek transportu | Picker (samochód / pieszo / komunikacja / rower) | Tryb obliczania czasu dojazdu w MKDirections |

### b) Autorska animacja — DayProgressBadge

Wskaźnik postępu dnia (`DayProgressBadge` w `TodayView.swift`) zawiera jedną animację programową z dwoma równoległymi efektami przejścia:

| Efekt | Opis techniczny |
|-------|-----------------|
| **Wzrost wypełnienia** | `animatedPct` animuje się od `0` do wartości docelowej (`percentageOfDay / 100`), zwiększając wysokość kolorowego prostokąta przypiętego do dolnej krawędzi odznaki |
| **Przeźroczystość** | `colorOpacity` animuje się od `0` do `0.35` równocześnie, dając efekt pojawiania się koloru |

Oba efekty uruchamiane są jednocześnie przez `withAnimation(.spring(duration: 1.0, bounce: 0.15).delay(0.3))` w `.onAppear`. Sprężyste przeregulowanie (bounce) powoduje lekkie przekroczenie docelowej wysokości przed osiadnięciem. Aktualizacje wartości w trakcie działania aplikacji animowane są osobno z `.easeInOut(duration: 0.5)` przez `.onChange(of: stateManager.percentageOfDay)`.

### c) Responsywność

Układ interfejsu przełącza się dynamicznie na podstawie środowiskowych wartości `horizontalSizeClass` i `verticalSizeClass`:

| Warunek | Układ | Zastosowanie |
|---------|-------|--------------|
| `compact` + `regular` | `compactLayout` — pionowy stos: nagłówek → bieżące zadanie → lista nadchodzących → dodaj zadanie | iPhone w orientacji pionowej |
| Pozostałe kombinacje | `regularLayout` — dwie kolumny: lewa (nagłówek + bieżące zadanie + dodaj zadanie), prawa (lista nadchodzących) | iPhone w orientacji poziomej, iPad, Mac Catalyst |

Widok tygodniowy (`ScheduleView`) stosuje analogiczny mechanizm: w układzie poziomym wiersze zdarzeń są wyższe, wskaźnik bieżącej godziny jest proporcjonalnie skalowany, a nagłówek tygodnia adaptuje rozmiar czcionki do dostępnej szerokości.

