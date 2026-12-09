# Strych — wdrożenie krok po kroku

Domowy bank garderoby: kod QR na każdym worku, zdjęcie zawartości, dla kogo, rozmiar, sezon, miejsce na planie strychu i przypomnienia o wymianie.
Ta sama technika co ewidencje: PWA na GitHub Pages, dane w prywatnym arkuszu Google, backend w Apps Script. Koszt: 0 zł. Czas: ok. 20 minut.

## Krok 1. Arkusz i backend

1. Nowy **prywatny arkusz Google**, np. „Strych”.
2. **Rozszerzenia → Apps Script**, wklej całość `strych/apps-script/Code.gs`, zapisz.
3. Odśwież arkusz (F5), pojawi się menu **Strych**. Uruchom **Strych → Przygotuj arkusze** (zatwierdź uprawnienia, w tym Dysk i Gmail, potem uruchom jeszcze raz).
   Powstają zakładki, **kod domu**, lista domowników (imiona zmienisz w aplikacji) i folder na zdjęcia na Dysku.
4. **Wdróż → Nowe wdrożenie → Aplikacja internetowa** (Wykonaj jako: Ja, Dostęp: Każdy). Skopiuj adres `/exec`.
   Po każdej zmianie `Code.gs` wdróż **nową wersję**.

## Krok 2. Adres backendu w aplikacji

W `strych/index.html` znajdź `var API_URL = window.STRYCH_API || '';` i wklej adres `/exec` między apostrofy.

## Krok 3. Publikacja

Po zmianie na `main` workflow publikuje wszystko na GitHub Pages. Aplikacja: `https://TWOJ-LOGIN.github.io/ewidencja-rm/strych/`.
Wpisz ten adres (z ukośnikiem na końcu) w arkuszu, zakładka **Ustawienia**, wiersz `APP_URL`.

## Krok 4. Telefony domowników

**Strych → Pokaż kod domu i link** w arkuszu albo aplikacja: **Ustawienia → Dodaj telefon domownika** (kod QR do zeskanowania).
Link zawiera kod domu, więc wystarczy go otworzyć raz, potem „Dodaj do ekranu głównego”. Przy pierwszym wejściu wybierasz, kim jesteś.

## Krok 5. Plan strychu i etykiety

1. Zakładka **Strych → Edytuj plan**: przeciągnij palcem po planie, żeby narysować regały i miejsca (albo „Wstaw przykładowy układ”). Wymiary strychu ustawisz w Ustawieniach (liczą się proporcje).
2. Po dodaniu worka zakładka **Kartki → Wydrukuj** (A4, skala 100%, bez marginesów, dwie kartki A5 na arkusz). Kartkę przyklej albo przypnij do worka lub kartonu.
3. Zeskanuj kod zwykłym aparatem telefonu: otworzy się karta worka. Pusty numer otwiera formularz nowego worka.

## Kody QR: skanowanie i przenoszenie

- Zwykły aparat telefonu: skanujesz kod, otwiera się aplikacja z kartą worka. Przy pierwszym skanie na danym telefonie trzeba raz wpisać kod domu (albo wejść najpierw z linku zaproszenia z Ustawień).
- Skaner w aplikacji: na ekranie startowym „Skanuj kod na worku” działa na Androidzie i iPhonie (na iPhonie przez bibliotekę jsQR w pliku `strych/jsqr.js`, licencja Apache 2.0 w `LICENSE-jsqr.txt`). Aplikacja potrzebuje zgody na aparat.
- Pusty numer otwiera kreator „Na strych” z tym numerem, a istniejący worek jego kartę.
- Na karcie worka jest „Przenieś w inne miejsce”: wybierasz miejsce na mapce albo z listy i półkę, bez przechodzenia całego kreatora. Kartka z kodem nie wymaga wtedy ponownego wydruku, bo nie zawiera miejsca.
- Mapka ma przycisk „Powiększ mapkę” (przewijana w poziomie, ustawiona na hali), żeby napisy w małych strefach były czytelne.

## Administracja: baza na Dysku Google i edytor (CMS)

Wszystkie dane (worki, miejsca, domownicy, historia zmian) leżą w Twoim arkuszu Google na Dysku. Aplikacja tylko go czyta i zapisuje, więc zawsze masz do niego dostęp bez aplikacji.

**Jednorazowo:** w Apps Script (Rozszerzenia → Apps Script) dodaj plik HTML o nazwie dokładnie `Admin` (Plik → Nowy → Plik HTML) i wklej zawartość `strych/apps-script/Admin.html`. Wklej też nowy `Code.gs`, potem uruchom **Strych → Przygotuj arkusze** i wdróż nową wersję aplikacji internetowej.

Menu **Strych** w arkuszu:
- **Edytor worków (CMS)**: okno z listą wszystkich worków, wyszukiwaniem i filtrami. Można dodać worek ręcznie (także bez zdjęcia), zmienić dowolne pole (osoby, rozmiar, sezon, miejsce, półka, rzeczy, daty, status), dodać lub usunąć zdjęcia, oznaczyć jako zabrany albo usunąć wpis. Osoby i miejsca wybierasz z list po nazwach, bez identyfikatorów.
- **Odśwież widok „Widok”**: zakładka „Widok” to czytelna tabela całej bazy (imiona, miejsca, rzeczy, daty, uwagi typu „minął sezon”, miniatura zdjęcia i link do karty w aplikacji) z filtrami. Jest tylko do czytania.
- **Sprawdź dane**: zakładka „Kontrola” wypisuje problemy (worek bez osoby, nieznane miejsce, worek w miejscu zakazanym, pudełko wyższe niż miejsce, brak zdjęcia lub rozmiaru, powtórzony numer).
- **Kopia zapasowa teraz**: kopia arkusza w folderze „Strych — kopie zapasowe” (zostaje 12 ostatnich).
- **Włącz automatykę nocną**: co noc odświeża „Widok”, w niedzielę robi kopię zapasową.
Zakładki Worki, Strefy i Domownicy możesz też edytować bezpośrednio (mają listy rozwijane na statusie, rodzaju, pudełku i typie miejsca), ale wygodniej przez edytor, bo ten pilnuje poprawności danych.

## Zasada wyglądu: jeden ekran, krótkie polecenia

Każdy widok ma się mieścić na jednym ekranie telefonu, bez opisów i długich zdań:
- **Ekran startowy**: cztery duże kafle (Na strych, Szukam, Mapka, Przypomnienia), bez podpisów.
- **Na strych**: pełnoekranowy kreator, jedno pytanie na ekran, przyciski „Wstecz” i „Dalej” zawsze na dole. Miejsce wybierasz na małej mapce z literami stref A–J oraz półce.
- **Szukam**: jeden ekran z wyborem (czyje, co, sezon, nazwa) i przyciskiem „Pokaż”. Wynik: mapka z numerami obok pierwszego wyniku i dwie następne pozycje.
- **Mapka**: plan z literami stref, dotknięcie otwiera listę worków w strefie, „Lista miejsc” pokazuje nazwy stref.
- **Karta worka**: zdjęcie i mapka z miejscem obok siebie, cztery przyciski (Sprawdziłem, Zabrałem, Przenieś, Więcej).
Listy (Przypomnienia, Kartki) rosną z liczbą pozycji i przewijają się.

## Jak się z tego korzysta (ekran startowy)

Po otwarciu są cztery duże przyciski:

1. **Na strych**: kreator prowadzi krok po kroku (zdjęcie, co to jest, dla kogo, rozmiar, sezon, pudełko, miejsce na mapce i półka, dodatki, przypomnienie) i na końcu zapisuje worek. Potem proponuje wydruk kartki A5.
2. **Szukam**: wybierasz po kolei: czyje, co to jest, sezon, rozmiar, ewentualnie nazwę rzeczy. Na końcu dostajesz mapkę z numerowanymi miejscami, zdjęcie worka, zdjęcie tego miejsca i krótki opis, gdzie szukać (do trzech najbardziej prawdopodobnych worków).
3. **Mapka**: plan strychu. Dotknij miejsca (po najechaniu kursorem na komputerze pojawia się też podpowiedź), a pod mapką zobaczysz zdjęcie miejsca i listę worków z rzeczami, które tam leżą.
4. **Przypomnienia**: lista tego, na co trzeba zwrócić uwagę: minął sezon, a worek leży; minął termin; rozmiar już pasuje albo jest za mały; worek leży za długo. Przy każdym są przyciski „Sprawdziłem” i „Zabrałem”. Liczba na przycisku to liczba spraw do załatwienia.

Pod przyciskami jest link „Więcej”: rozmiary dzieci, kartki do druku i ustawienia (domownicy, pojemniki).
Zdjęcie miejsca dodajesz w Mapce → Zmień plan → Edytuj przy wybranym miejscu.

## Plan strychu z rysunku (jedno kliknięcie)

Mapka → Zmień plan wstawia gotowy plan z Twojego rysunku (obrys 361 × 1120 cm, skrzydło 252 cm):
- **Strefy A–J (proste, zalecane)**: A Ogród i gąsiory, B Odzież zimowa i kaski, C Sport zima i Boże Narodzenie, D Prawa ściana (dywany, namioty, walizki, wózki), E Lewa ściana (ciuchy i buty), F Niski skos (lewe skrzydło, 120 cm), G Środek (przejście, śpiwory), H Lewa ściana południe (szafki, farby, turystyka, archiwum), I Strefa moto, J Południe (futra, kuchnia, zabawki), plus zakazane: komin i wejście.
- **Plan szczegółowy (39 miejsc)**: osobne miejsca na każdą rzecz z rysunku, jeśli kiedyś będzie potrzebna większa dokładność.
Każde miejsce ma numer i legendę pod mapką, a nazwy i wysokości poprawisz przy miejscu (Edytuj). Plik planu to `strych/plan-strychu.png`. Zmiana planu odpina worki od starych miejsc, więc zrób ją przed dodawaniem rzeczy.

## Mapowanie strychu: miejsca zakazane i niskie skosy

Każde miejsce na mapce (Mapka → Zmień plan → dotknij miejsca) ma dwa ustawienia:
- **Co tu można robić?**: „Można składować” albo „Nic nie kładziemy” (komin, wejście na strych). Miejsca zakazane są na planie ciemno kreskowane, nie da się w nich zapisać worka, a serwer też to odrzuca.
- **Największa wysokość (cm)**: np. 120 pod niskim skosem albo 50 przy ścianie. Takie miejsca są na planie pomarańczowe. Gdy wybierzesz miejsce, a pudełko jest wyższe, kreator ostrzeże. Wysokości pudełek (małe, średnie, duże) ustawiasz w Więcej → Ustawienia → Standardowe pojemniki.
Poszczególne miejsca możesz też opisać zdjęciem, żeby łatwiej było je rozpoznać na strychu.

## Rodzina, rozmiary i sezony

- Arkusz startuje z listą: Jurek, Ania, Marysia, Piotr, Tosia, Julek, Misia, Gabi i pozycja **Dom (wspólne)** na firany, pościel i materiały. Imiona i **rok urodzenia** poprawisz w aplikacji (Ustawienia). Wiek liczy się sam co roku.
  Rozmiary startowe dzieci są wzięte z tabeli orientacyjnej (Tosia i Julek 158 / buty 38, Misia 146 / 36, Gabi 92 / 23): sprawdź je w zakładce **Rozmiary**.
- **Rozmiary**: raz w roku wpisujesz aktualny rozmiar ubrań i butów każdego dziecka. Aplikacja przypomina, gdy od 10 miesięcy nikt tego nie sprawdził, i sama oznacza worki jako „pasuje teraz”, „za małe” albo „pasuje od ok. 2028”.
  Worek z tagiem „czeka na” jest oceniany względem tej osoby, nie względem tej, dla której został kupiony.
- **Sezon**: zaznaczasz dowolne z Wiosna, Lato, Jesień, Zima albo „Cały rok” (np. jesień + zima, tylko lato). Przypomnienie podpowiada się na 2 tygodnie przed pierwszym sezonem, w którym worek będzie potrzebny. Filtr „Na ten sezon” pokazuje, co wyjąć teraz.
- **Pojemniki**: małe, średnie i duże. Ich opisy (np. „pudełko ok. 60 l”) edytujesz w Ustawieniach.
- **Rzut strychu**: w zakładce Strych → Edytuj plan → Wgraj rzut. Na nim rysujesz palcem strefy (regały, skosy, kąty), każdej nadajesz nazwę i liczbę półek. Przy worku wybierasz strefę i półkę (liczone od dołu), a w szczegółach pulsuje punkt w tym miejscu.

## Etykiety, wyszukiwanie i alerty

- **Kartka A5 z opisem**: po zapisaniu worka aplikacja proponuje „Wydrukuj kartkę A5”. Na kartce jest duży kod QR (ok. 70% wysokości), nad nim wielkim drukiem właściciel, sezon z rokiem (np. Lato 2026), rodzaj (ciuchy letnie) i data założenia lub edycji, a obok numer i rozmiar. Resztę widać po zeskanowaniu. Zmieniony worek dostaje znacznik „do wydruku”, żeby nowa kartka nie została zapomniana.
  Drukujesz na zwykłym papierze **A4**: na jednej kartce mieszczą się dwie kartki A5 (górna i dolna połowa), przecinasz wzdłuż linii. Aplikacja pamięta, którą połowę zacząć następnym razem (można dokończyć częściowo zużyty arkusz). Wydruk jest czarno-biały, z grubą ramką i dużym drukiem, żeby było czytelne w ciemnym strychu. Kartkę przyklej taśmą, przypnij albo włóż w folię na worku lub kartonie.
  Zakładka Kartki → „Puste (numer i linie)” drukuje kartki z samym numerem i miejscem na ręczny opis.
- **Szukanie**: pole wyszukiwania w Garderobie rozumie zwykłe zdania, np. „czarne kozaki Ani”. Rozpoznaje właściciela (Ani, Ania), rodzaj rzeczy (kozaki = obuwie na jesień i zimę) i słowa z listy pojedynczych rzeczy oraz opisu. Pokazuje do trzech najbardziej prawdopodobnych worków, powód podpowiedzi i zaznacza te miejsca na planie strychu (numery 1–3). Dalej są filtry po osobie, sezonie, rodzaju i rozmiarze.
- **Pojedyncze rzeczy**: w formularzu worka dodajesz „czarne kozaki”, „kurtka puchowa” itp. Jeśli rzecz jest zapisana, wyszukiwarka wskaże dokładny worek. Jeśli nie, podpowie najbardziej prawdopodobne.
- **Alerty**: oznaczenie „Minął sezon” pojawia się, gdy w całości minął sezon z tagów worka (np. lato), a worek nie był ruszany od wstawienia albo ostatniego przeglądu. Do tego „Do przeglądu” (termin), „Zalega” (rok bez ruchu) oraz zmiany rozmiaru. Wszystko trafia też do poniedziałkowego e-maila.

## Przypomnienia e-mail

W zakładce **Domownicy** (albo w aplikacji, Ustawienia) wpisz adresy e-mail, potem w arkuszu **Strych → Włącz przypomnienia e-mail**.
Co poniedziałek rano przyjdzie lista worków po terminie, z terminem w ciągu 14 dni i takich, w które nikt nie zaglądał od ponad 12 mies. (stałe w `CONFIG`).

## Uwagi

- Zdjęcia leżą w folderze na Twoim Dysku jako „każdy z linkiem może wyświetlić”. Adresy są nie do odgadnięcia, ale nie wrzucaj zdjęć z danymi wrażliwymi.
- Kod domu chroni dane w arkuszu. Jeśli wycieknie: **Strych → Wygeneruj nowy kod domu** i roześlij nowy link.
- Aplikacja działa bez zasięgu na strychu na ostatnio pobranych danych (zmiany wymagają internetu).
- Skaner w aplikacji (przycisk „Skanuj”) pojawia się tam, gdzie przeglądarka go wspiera (Android/Chrome). Na iPhonie skanuj aparatem telefonu.
- Nowa wersja plików: podbij `WERSJA` w `strych/sw.js`.
