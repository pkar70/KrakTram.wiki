
### MainPage

|||
| ---- | ---- |
| [[img/KrakTram.Guide-mainPage1.jpg]] | 1. numer wersji (widoczne 1912 oznacza grudzień 2019 roku)  <br/> 2. pokaż odjazdy z pobliskich przystanków  <br/> 3. wybierz miejsce z mapy (tylko Windows) ([skok](instrukcja#mapka))  <br/> 4. lista zapamiętanych miejsc  <br/> 5. lista przystanków tramwajowych  <br/> 6. lista przystanków autobusowych (włączana w [Ustawieniach](instrukcja#ustawienia), poz. 5)  <br/> 7. przejście do pokazywania odjazdów  <br/> 8. wyszukiwanie w liście przystanków - dowolny fragment nazwy (dla Android, konieczne jest szukanie przystanków autobusowych)  <br/> 9. rozwinięcie menu strony głównej  <br/>  <br/> Podwójne kliknięcie na ComboBox wyboru przystanku jest równoznaczne z naciśnięciem przycisku Lupki (wyszukiwania według nazwy). |
| [[img/KrakTram.Guide-mainPage-menu.jpg]] | Menu strony głównej: <br/> 1. przejście do strony Zmian tras (objazdów) ([skok](instrukcja#zmiany-tras))) <br/> 2. przejście do strony Historii sieci tramwajowej (tylko Windows) ([skok](instrukcja#historia)) <br/> 3. przejście do strony Ustawień ([skok](instrukcja#ustawienia)) |
| [[img/KrakTram.guide-MainPagePin.jpg]] | 	Po wyborze przystanku, ikonka lupki (szukania) zmienia się na pinezkę <br/> 1. Zapamiętanie przystanku jako ulubionego. |
| [[img/KrakTram.guide-mainPageUnpin.jpg]] | 	Po wyborze ulubionego, pojawia się ikonka kosza <br/> 1. usuń pozycję z listy ulubionych |

### odjazdy

|||
| ---- | ---- |
| [[img/KrakTram.guide-Odjazdy-reading.jpg]] | Wczytywanie odjazdów <br/>  1. znacznik czytania ("o" to sprawdzanie GPS, "/-\|" kolejne tabliczki przystankowe) <br/> 2. informacja jaka tabliczka jest wczytywana (nazwa przystanku oraz symbol T/B)|
| [[img/KrakTram.guide-Odjazdy2023.jpg]] | Aplikacja prezentuje odjazdy z wszystkich przystanków znajdujących się w zadanej (w [Ustawieniach](instrukcja#ustawienia), poz. 4) odległości od wskazanego miejsca. <br/><br/> 1. numer linii <br/> 2. kierunek <br/> 3. za ile jest odjazd (w minutach, gdy znany jest czas rzeczywisty, albo jako gg:mm gdy jest to czas rozkładowy) <br/> 4. przystanek (wraz z odległością, i czasem dojścia) <br/> 4. typ pojazdu (jeśli jest znany; dane pochodzą z https://mpk.jacekk.net/vehicles/) <br/> 5. symbol pojazdu niskopodłogowego (ikonka może być półprzeźroczysta, gdy "częściowo niskopodłogowy", oznaczany na tabliczkach przez "~♿" <br/> 6. przystanek (wraz z odległością, i czasem dojścia) <br/> Pola 1, 2, 3 i 6 mają przypisane menu kontekstowe. |
| [[img/KrakTram.guide-Odjazdy-AppBar.jpg]] | **Menu strony Odjazdy** <br/> 1. sortowanie według nr linii, przystanku, kierunku lub czasu <br/>  2. ponowne wczytanie danych <br/> 3. przejście do strony ustawień ([skok](instrukcja#ustawienia)) |
| [[img/KrakTram.guide-Odjazdy-MenuLinia.jpg]] | **Menu kontekstowe numeru linii** <br/> 1. sortuj według numeru linii <br/> 2. przejście do strony z listą przystanków linii ([skok](instrukcja#trasa)) <br/> 3. Otwarcie domyślnej przeglądarki na stronie z informacjami o typie pojazdu (podstrona w Prywatnej Stronie Miłośnika Komunikacji Miejskiej i Szynowej)<br/> Podwójne kliknięcie na numerze linii jest tożsame z wybraniem z menu przejścia do strony listy przystanków (dla Android, to jedyna możliwość tego przejścia). |
| [[img/KrakTram.guide-Odjazdy-MenuKierunek.jpg]] | **Menu kontekstowe kierunku** <br/> 1. sortuj według kierunku <br/> 2. ukryj dany kierunek <br/> 3. ukryj wszystkie inne kierunki  <br/> Na Android, sortowanie można wybrać z menu strony; pozostała funkcjonalność jest niedostępna. |
| [[img/KrakTram.guide-Odjazdy-MenuPrzystanek2023.jpg]] | **Menu kontekstowe przystanku** <br/> 1. sortuj według nazwy przystanku <br/> 2. pokaż statystykę opóźnień dla przystanku (konkretnej tabliczki) <br/> Na Android, sortowanie można wybrać z menu strony. |
| [[img/KrakTram.guide-Odjazdy-MenuPrzystanek_delaystat.jpg]] | **Statystyka opóźnień** <br/> itemsCount: liczba odjazdów z przystanku<br/>noRealTimeCount: bez informacji o rzeczywistym czasie odjazdu<br/>onTimeCount: liczba pojazdów które są o czasie<br/>DelayMin: minimalne opóźnienie<br/>DelayMax: maksymalne opóźnienie<br/>DelayAvg: średnie opóźnienie<br/>DelaySum: suma opóźnień<br/>DelayMedian: mediana opóźnień |
| [[img/KrakTram.guide-Odjazdy-MenuCzas2023.jpg]] | **Menu kontekstowe czasu odjazdu** <br/> 1. sortuj według czasu odjazdu <br/> 2. czas rozkładowy <br/> 3. czas rzeczywisty (lub "!ERR", jeśli jest nieznany) <br/> 2. przejście do strony z dalszą trasą pojazdu ([skok](instrukcja#scheduled)) <br/> 3. pełne dane dla danego odjazdu - takie jak udostępnia serwer <br/>Na Android, sortowanie można wybrać z menu strony; pozostała funkcjonalność jest niedostępna. |
| [[img/KrakTram.guide-Odjazdy-rawdata.jpg]] |  **Pełne dane odjazdu** <br/> Prezentowane są takie dane jak przesyła serwer, bez żadnej ingerencji / interpretacji przez KrakTram |

### trasa 

|||
| ---- | ---- |
| [[img/KrakTram.guide-trasa2023.jpg]] | Dojście do tej strony możliwe jest ze strony Odjazdy. <br/> 1. data, kiedy trasa została wczytana z serwera ZTP <br/> 2. normalnie pokazywane są tylko przystanki od poprzedniego względem wybranego, można jednak kazać pokazać pełną trasę <br/> 3. trasa w drugą stronę (z tego samego przystanku) <br/> 4. numer przystanku względem wybranego przystanku, można oszacować czas przejazdu mnożąc ten numer razy 2 minuty <br/> 5. menu kontekstowe przystanku - przejście do Odjazdów z danego przystanku <br/> 6. zamknięcie strony (powrót do poprzedniej) <br/> 7. wymuszenie ponownego odczytania trasy <br/> Trasa linii jest zapamiętywana, i przez 30 dni uznawana za aktualną. <br/> By przejść do Odjazdów z danego przystanku, można także dwa razy kliknąć na nazwie przystanku (dla Android, jest to jedyna możliwość takiego przejścia).  ​|

### scheduled

|||
| ---- | ---- |
| [[img/KrakTram.guide-scheduled.jpg]] | Dojście do tej strony możliwe jest ze strony Odjazdy. Pokazuje ona o której godzinie pojazd powinien dotrzeć na który kolejny przystanek. <br/> 1. kolejne przystanki wraz z przewidywaną godziną dotarcia <br/> 2. pogrubiona nazwa ostatniego przystanku, do którego wystarczy bilet 20 minutowy <br/> przejście do pokazywania dalszej trasy na planie Krakowa (tylko Windows) |
| [[img/KrakTram.guide-scheduledMap.jpg]] | Na mapce pokazywany jest przewidywany czas dotarcia pojazdu do konkretnego przystanku. Skala mapki zostanie automatycznie dobrana tak, by pokazać całą dalszą trasę. |



###  zmiany tras 
|||
| ---- | ---- |
| [[img/KrakTram.guide-reroutesList.jpg]] | 1. tytuły kolejnych informacji (kliknij, by przejść do pełnej informacji) <br/> 2. wyszukiwanie w treści powiadomień <br/>  3. wymuszenie ponownego wczytania listy zmian |
| [[img/KrakTram.guide-reroutesEntry.jpg]] | 	Po wybraniu pozycji, ekran dzielony jest na pół, od dołu: <br/> 1. tytuły kolejnych informacji (kliknij, by przejść do pełnej informacji) <br/> 2. treść wybranej z listy informacji o zmianach |

### historia
|||
| ---- | ---- |
| [[img/KrakTram.guide-historia.jpg]] | **Historia sieci tramwajowej Krakowa** <br/> 1. rok, dla którego prezentowana jest mapka <br/>  2. suwak zmiany roku (od 1882 do 2015) <br/> Funkcjonalność ta jest niedostępna na Android. Zamieszczam tu zrzut ekranu z komputera, jako że mapka na telefonie jest nieczytelna (za mały ekran telefonu).  |

### mapka
|||
| ---- | ---- |
| [[img/KrakTram.guide-mapka.jpg]] | Wybór lokalizacji z mapy <br/> 1. aby otrzymać listę odjazdów z pobliskich przystanków, należy dłużej przytrzymać palec na danym miejscu <br/> Funkcjonalność ta jest niedostępna na Android. |

### ustawienia
|||
| ---- | ---- |
| [[img/KrakTram.guide-settings2023.jpg]] | 	Niniejszy zrzut ekranu prezentuje wersję Ustawień przy przejściu ze strony Odjazdów <br/> 1. wymagana dokładność lokalizacji (dla Android są tylko trzy ustawienia, w praktyce: < 75 metrów, > 500 metrów, oraz pomiędzy nimi). Im większą precyzję się wymusi, tym dłużej będzie trwało znalezienie lokalizacji <br/> 2. szybkość, z jaką chodzimy (potrzebne do wyliczania czasu dojścia do przystanku - aplikacja nie pokaże odjazdu, na który nie zdążylibyśmy) <br/> 3. jeśli dwa tramwaje/autobusy tej samej linii pojawią się na przystanku w czasie mniejszym niż tu wskazany, aplikacja pokaże oba odjazdy <br/> 4. jak dalekie przystanki od aktualnej lokalizacji należy uwzględnić <br/>  6. lista przystanków, które znajdują się w zadanej odległości od aktualnej lokalizacji <br/>  7. zapisanie ustawień (wycofanie się ze strony jest równoznaczne z 'Anuluj') <br/> 8. wymuszenie wczytania listy przystanków (normalnie app wczytuje listę przystanków co miesiąc) <br/> 9. przejście do Sklepu, by można było aplikację ocenić (tylko Windows) |
| [[img/KrakTram.guide-settingsFromMain.jpg]] | 	Przejście do strony Ustawień z głównej strony dodaje jeden przycisk <br/> 1. pokaż formatkę dodawania punktu do listy ulubionych |
| [[img/KrakTram.guide-settingsFavour.jpg]] | 1. Nazwa punktu <br/> 2. szerokość geograficzna <br/> 3. długość geograficzna <br/> 4. zapisanie nowego punktu <br/> 5. anulowanie dodawania punktu <br/> Wraz ze współrzędnymi, zapisana zostanie także maksymalna odległość przystanków od punktu |

Zobacz także [politykę prywatności](privacy-policy)