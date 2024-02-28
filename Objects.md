
# Editable.class

Plik EDITABLE.class definiuje interfejs Editable, który zawiera zestaw metod służących do edycji obiektów w aplikacji. Oto krótki opis każdej metody:
* **openObjectEdit()**: Metoda otwierająca edycję obiektu. Wywołuje się, gdy użytkownik chce edytować dany obiekt.
* **closeObjectEdit()**: Metoda zamykająca edycję obiektu. Wywołuje się, gdy użytkownik zakończył edycję lub opuścił edycję obiektu.
* **setHasBeenClicked(boolean var1)**: Metoda ustawiająca informację o tym, czy obiekt został kliknięty przez użytkownika.
* **delete()**: Metoda usuwająca obiekt. Wywołuje się, gdy użytkownik chce usunąć dany obiekt z aplikacji.
* **copy()**: Metoda tworząca kopię obiektu. Wywołuje się, gdy użytkownik chce skopiować dany obiekt.
* **moveBy(double var1, double var3)**: Metoda przesuwająca obiekt o określone wartości współrzędnych. Wywołuje się, gdy użytkownik przesuwa obiekt.
* **getHasBeenClicked()**: Metoda zwracająca informację o tym, czy obiekt został kliknięty przez użytkownika.
* **intersectsMouseHitbox()**: Metoda sprawdzająca, czy obiekt przecina obszar kliknięty przez mysz. Wywołuje się podczas obsługi zdarzeń myszy w aplikacji.

Ten interfejs jest używany do implementacji edytowalnych obiektów w aplikacji. Każda klasa, która chce być edytowalna, musi implementować ten interfejs i dostosować się do jego metod.

# Light sources

## Beamsource.class

Plik BeamSource.class zawiera definicję klasy BeamSource, która reprezentuje źródło pojedynczego promienia światła w aplikacji. Oto krótki opis klasy i jej metod:
### Pola:
* **originRays**: Lista promieni pochodzących z źródła.
* **objectEditPoints**: Lista punktów edycji obiektu.
* **rotate**: Obiekt do rotacji źródła światła.
* **group**: Grupa węzłów zawierających obiekt źródła i jego promienie.
* **hasBeenClicked**: Flaga określająca, czy obiekt został kliknięty.
* **isEdited**: Flaga określająca, czy obiekt jest edytowany.
* **wavelength**: Długość fali światła emitowanego przez źródło.
* **brightness**: Jasność emitowanego światła.
### Metody:
* **BeamSource(double centerX, double centerY)**: Konstruktor inicjujący obiekt źródła światła na podanej pozycji.
* **create()**: Tworzy promienie pochodzące z źródła światła.
* **delete()**: Usuwa obiekt źródła światła z aplikacji.
* **copy()**: Tworzy kopię obiektu źródła światła.
* **update()**: Aktualizuje stan promieni pochodzących z źródła.
* **openObjectEdit()**: Otwiera tryb edycji obiektu.
* **moveBy(double x, double y)**: Przesuwa obiekt o określone przesunięcie.
* **move()**: Metoda obsługująca przesuwanie obiektu.
* **rotate()**: Metoda obsługująca obracanie obiektu.
* **closeObjectEdit()**: Zamyka tryb edycji obiektu.
* **setWavelength(double wavelength)**: Ustawia długość fali światła emitowanego przez źródło.
* **setWhiteLight(boolean whiteLight)**: Ustawia tryb emitowania światła białego przez źródło.
* **getWavelength()**: Zwraca aktualną długość fali światła emitowanego przez źródło.
* **setHasBeenClicked(boolean hasBeenClicked)**: Ustawia flagę informującą o kliknięciu na obiekt.
* **getHasBeenClicked()**: Zwraca wartość flagi informującej o kliknięciu na obiekt.
* **intersectsMouseHitbox()**: Sprawdza, czy obiekt źródła światła przecina obszar kliknięty przez mysz.

Ta klasa jest odpowiedzialna za zarządzanie wiązkowymi źródłami światła w aplikacji i umożliwia ich tworzenie, edycję, usuwanie oraz manipulację nimi.

## PanelSource.class
### Pola:
* **originRays**: Lista promieni pochodzących z źródła.
* **objectEditPoints**: Lista punktów edycji obiektu.
* **rotate**: Obiekt do rotacji źródła światła.
* **group**: Grupa węzłów zawierających obiekt źródła i jego promienie.
* **hasBeenClicked**: Flaga określająca, czy obiekt został kliknięty.
* **isEdited**: Flaga określająca, czy obiekt jest edytowany.
* **wavelength**: Długość fali światła emitowanego przez źródło.
* **brightness**: Jasność emitowanego światła.

Plik PanelSource.class zawiera definicję klasy PanelSource, która reprezentuje źródło wiązki światła, składającej się z większej ilości równoległych do siebie promieni. Oto krótki opis klasy i jej metod:

# Ray.class

Klasa Ray reprezentuje promień świetlny w aplikacji. Oto jej główne elementy:
### Atrybuty:
**brightness**: Jasność promienia, domyślnie ustawiona na 1.0.
**wavelength**: Długość fali promienia.
### Konstruktor:
Inicjuje promień świetlny pomiędzy dwoma punktami (startX, startY) i (endX, endY). Ustawia również tryb mieszania kolorów na BlendMode.LIGHTEN, co oznacza, że promienie będą nakładane na siebie, dodając jasność.
### Metody:
* **setWavelength(double wavelength)**: Ustawia długość fali promienia i odpowiada za ustalenie koloru promienia na podstawie długości fali. Wykorzystuje algorytm przypisujący kolor w zależności od zakresu długości fali.
* **setBrightness(double brightness)**: Ustawia jasność promienia. Modyfikuje przezroczystość koloru promienia na podstawie jasności.
* **getMinimalDistanceToBounds(Bounds bounds)**: Oblicza minimalną odległość promienia od granic określonych przez obiekt Bounds, który definiuje prostokątny obszar w przestrzeni.

Klasa Ray umożliwia tworzenie i manipulację promieniami świetlnymi w aplikacji, co jest kluczowe dla symulacji optyki i efektów świetlnych.

# BrickwallFilter.class

Klasa BrickwallFilter reprezentuje obiekt filtru, który działa jak mur z cegieł dla określonych długości fal światła. Przeanalizujmy główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne filtru.
* **rotate**: Obiekt Rotate używany do obracania filtra.
* **hitbox**: Prostokąt używany do wykrywania trafień.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne na filtrze.
* **graph**: Obiekt Graph używany do wyświetlania graficznej reprezentacji właściwości filtra.
* **rotation**: Zmienna przechowująca kąt obrotu filtra.
* **isEdited, hasBeenClicked**: Flagi logiczne śledzące, czy filtr jest edytowany lub kliknięty.
* **startPassband, endPassband**: Wartości double reprezentujące początkowe i końcowe długości fal pasma przepustowego.
* **transmission**: Wartość double reprezentująca współczynnik transmisji filtra.
### Konstruktor:
Inicjuje obiekt BrickwallFilter z określonymi współrzędnymi początkowymi i końcowymi.
Metody:

* **create()**: Tworzy graficzną reprezentację filtra i dodaje ją do sceny.
* **delete()**: Usuwa filtr ze sceny.
* **copy()**: Tworzy kopię filtra.
* **openObjectEdit()**: Otwiera interfejs edycji do modyfikacji właściwości filtra.
* **closeObjectEdit()**: Zamyka interfejs edycji.
* **createRectangleHitbox()**: Tworzy hitbox dla filtra.
* **updateHitbox()**: Aktualizuje hitbox na podstawie pozycji i obrotu filtra.
* **getLength()**: Oblicza długość filtra.
* **moveBy(double x, double y)**: Przesuwa filtr o określoną ilość.
* **move(), scale(Point2D anchor)**: Metody do interaktywnego przesuwania i skalowania filtra.
* **setWavelengthColor(double passband)**: Ustawia kolor filtra na podstawie długości fali.
* **setTransmission(double transmission)**: Ustawia współczynnik transmisji filtra.
* **setStartPassband(double startPassband), setEndPassband(double endPassband)**: Ustawia początkowe i końcowe długości fal pasma przepustowego.
* **intersectsMouseHitbox()**: Sprawdza, czy wskaźnik myszy przecina hitbox filtra.

Ogólnie rzecz biorąc, klasa BrickwallFilter zawiera funkcjonalności do tworzenia, modyfikowania i interakcji z filtrem muru z cegieł w środowisku graficznym. Zapewnia metody do edycji właściwości takich jak transmisja i pasmo przepustowe, a także interaktywne manipulacje poprzez przesuwanie i skalowanie.

# EllipseMirror.class

Klasa EllipseMirror reprezentuje obiekt zwierciadła o kształcie elipsy. Przeanalizujmy jej główne elementy i funkcjonalności:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne zwierciadła.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne na zwierciadle.
* **isEdited, hasBeenClicked**: Flagi logiczne śledzące, czy zwierciadło jest edytowane lub kliknięte.
* **reflectivity**: Wartość double reprezentująca współczynnik odbicia zwierciadła.
### Konstruktor:
Inicjuje obiekt EllipseMirror z określonymi parametrami elipsy (środek, promienie).
### Metody:
* **create()**: Tworzy graficzną reprezentację zwierciadła i dodaje ją do sceny.
* **delete()**: Usuwa zwierciadło ze sceny.
* **copy()**: Tworzy kopię zwierciadła.
* **openObjectEdit()**: Otwiera interfejs edycji do modyfikacji właściwości zwierciadła.
* **closeObjectEdit()**: Zamyka interfejs edycji.
* **moveBy(double x, double y)**: Przesuwa zwierciadło o określoną ilość.
* **move(), scale(Point2D anchor)**: Metody do interaktywnego przesuwania i skalowania zwierciadła.
* **setReflectivity(double reflectivity)**: Ustawia współczynnik odbicia zwierciadła.
* **intersectsMouseHitbox()**: Sprawdza, czy wskaźnik myszy przecina hitbox zwierciadła.

Klasa EllipseMirror dostarcza podstawowe funkcjonalności do tworzenia i edycji zwierciadeł o kształcie elipsy w aplikacji, w tym możliwość zmiany współczynnika odbicia oraz interaktywne przesuwanie i skalowanie.


# FunnyMirror.class

Klasa FunnyMirror reprezentuje obiekt zwierciadła o niestandardowym kształcie, który jest zdefiniowany jako polilinia. Oto główne elementy i funkcjonalności tej klasy:

### Atrybuty:
* **group:** Obiekt JavaFX Group zawierający elementy graficzne zwierciadła.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne na zwierciadle.
* **isEdited, hasBeenClicked**: Flagi logiczne śledzące, czy zwierciadło jest edytowane lub kliknięte.
* **reflectivity**: Wartość double reprezentująca współczynnik odbicia zwierciadła.
* **closestIntersectionSegment**: Pole przechowujące referencję do najbliższego segmentu linii (jeśli istnieje), z którym zwierciadło przecina się.
### Konstruktor:
Tworzy obiekt FunnyMirror.
### Metody:
* **draw():** Rysuje zwierciadło na scenie i umożliwia rysowanie kolejnych segmentów zwierciadła podczas przeciągania myszy.
* **moveBy(double x, double y)**: Przesuwa zwierciadło o określoną ilość.
* **move(), scale(EditPoint anchorPoint)**: Metody do interaktywnego przesuwania i skalowania zwierciadła.
* **delete()**: Usuwa zwierciadło ze sceny.
* **copy()**: Tworzy kopię zwierciadła.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania interfejsu edycji zwierciadła.
* **intersectsMouseHitbox()**: Sprawdza, czy wskaźnik myszy przecina hitbox zwierciadła.

Klasa FunnyMirror umożliwia tworzenie niestandardowych kształtów zwierciadeł, interaktywną edycję, a także manipulacje takie jak przesuwanie i skalowanie. Dodatkowo przechowuje informacje o najbliższym segmencie linii, z którym zwierciadło przecina się.

# GaussianRolloffFilter.class

Klasa GaussianRolloffFilter reprezentuje obiekt filtra o opadającym charakterze Gaussa. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne filtra.
* **rotate**: Obiekt Rotate używany do obracania hitboxa filtra.
* **hitbox**: Prostokąt reprezentujący obszar, który może być kliknięty/myszkowany.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne filtra.
* **graph**: Obiekt klasy Graph wykorzystywany do wyświetlania wykresu charakterystyki filtra.
* **rotation**: Kąt obrotu filtra.
* **isEdited**, hasBeenClicked: Flagi logiczne śledzące, czy filtr jest edytowany lub kliknięty.
* **passband**: Szerokość pasma filtra.
* **peakTransmission**: Maksymalna transmisja filtra.
* **FWHM**: Szerokość na połowie maksymalnej wysokości (ang. Full Width at Half Maximum) filtra.
### Konstruktor:
Tworzy obiekt GaussianRolloffFilter z określonymi współrzędnymi początku i końca.
### Metody:
* **create()**: Tworzy graficzne elementy filtra, takie jak linia, hitbox i wykres charakterystyki.
* **delete()**: Usuwa filtr ze sceny.
* **copy()**: Tworzy kopię filtru.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania interfejsu edycji filtra.
* **moveBy(double x, double y), move(), scale(Point2D anchor)**: Metody do przesuwania i skalowania filtra.
* **updateHitbox()**: Aktualizuje pozycję i rozmiar hitboxa filtra na podstawie pozycji początku i końca.
* **setPassband(double passband), setPeakTransmission(double peakTransmission), setFWHM(double FWHM)**: Metody do ustawiania parametrów filtra.
* **getLength()**: Oblicza długość filtra na podstawie współrzędnych początku i końca.
* **intersectsMouseHitbox()**: Sprawdza, czy wskaźnik myszy przecina hitbox filtra.

Klasa GaussianRolloffFilter umożliwia tworzenie, edycję i interakcję z filtrem o opadającym charakterze Gaussa, oraz wyświetlanie jego charakterystyki na wykresie.


# LightEater.class

Klasa LightEater reprezentuje obiekt pochłaniacza światła w aplikacji. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne pochłaniacza światła.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne pochłaniacza światła.
* **isEdited, hasBeenClicked**: Flagi logiczne śledzące, czy pochłaniacz jest edytowany lub kliknięty.
### Konstruktor:
Tworzy obiekt LightEater z określonymi współrzędnymi środka i promieniem.
### Metody:
* **create()**: Tworzy graficzne elementy pochłaniacza, takie jak kształt koła.
* **delete()**: Usuwa pochłaniacz ze sceny.
* **copy()**: Tworzy kopię pochłaniacza.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania interfejsu edycji pochłaniacza.
* **moveBy(double x, double y), move(), scale(Point2D anchor)**: Metody do przesuwania i skalowania pochłaniacza.
* **intersectsMouseHitbox()**: Sprawdza, czy wskaźnik myszy przecina hitbox pochłaniacza.

Klasa LightEater umożliwia tworzenie, edycję i interakcję z obiektem pochłaniacza światła w aplikacji. Jej struktura i działanie są podobne do klasy GaussianRolloffFilter, ale zawierają różne operacje i zachowania związane z różnymi rodzajami obiektów.


# LightSensor.class

Klasa LightSensor reprezentuje obiekt czujnika światła w aplikacji. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne czujnika światła.
* **rotate**: Obiekt Rotate do obracania czujnika.
* **hitbox**: Prostokąt reprezentujący obszar detekcji czujnika.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne czujnika.
* **detectedRays**: Lista promieni świetlnych wykrytych przez czujnik.
* **graph**: Obiekt Graph służący do wyświetlania danych związanych z czujnikiem.
* **rotation**: Aktualny kąt obrotu czujnika.
* **isEdited**, hasBeenClicked: Flagi logiczne śledzące, czy czujnik jest edytowany lub kliknięty.
### Konstruktor:
Tworzy obiekt LightSensor z określonymi współrzędnymi początku i końca linii.
### Metody:
* **create()**: Tworzy graficzne elementy czujnika, takie jak linia i hitbox.
* **delete()**: Usuwa czujnik ze sceny.
* **copy()**: Tworzy kopię czujnika.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania interfejsu edycji czujnika.
* **createRectangleHitbox(), updateHitbox()**: Metody do tworzenia i aktualizacji hitboxa czujnika.
* **moveBy(double x, double y), move(), scale(Point2D anchor)**: Metody do przesuwania i skalowania czujnika.
* **getLength()**: Oblicza długość czujnika.
* **addRay(Ray ray), getDetectedRays()**: Metody do dodawania i pobierania wykrytych promieni świetlnych.
* **setHasBeenClicked(boolean hasBeenClicked), getHasBeenClicked(), intersectsMouseHitbox()**: Metody do zarządzania stanem kliknięcia i sprawdzania kolizji z wskaźnikiem myszy.

Klasa LightSensor umożliwia tworzenie, edycję i interakcję z obiektem czujnika światła w aplikacji. Jej struktura i działanie są podobne do klasy LightEater, ale zawierają różne operacje i zachowania związane z różnymi rodzajami obiektów.


# LineMirror.class

Klasa LineMirror reprezentuje obiekt lustra prostoliniowego w aplikacji. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne lustra.
* **rotate**: Obiekt Rotate do obracania lustra.
* **hitbox**: Prostokąt reprezentujący obszar detekcji lustra.
* **objectEditPoints**: Lista obiektów EditPoint reprezentujących punkty edytowalne lustra.
* **rotation**: Aktualny kąt obrotu lustra.
* **isEdited, hasBeenClicked**: Flagi logiczne śledzące, czy lusterko jest edytowane lub kliknięte.
* **reflectivity**: Współczynnik odbicia światła przez lustro.
### Konstruktor:
Tworzy obiekt LineMirror z określonymi współrzędnymi początku i końca linii.
### Metody:
* **create()**: Tworzy graficzne elementy lustra, takie jak linia i hitbox.
* **delete()**: Usuwa lustro ze sceny.
* **copy()**: Tworzy kopię lustra.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania interfejsu edycji lustra.
* **createRectangleHitbox(), updateHitbox()**: Metody do tworzenia i aktualizacji hitboxa lustra.
* **moveBy(double x, double y), move(), scale(Point2D anchor)**: Metody do przesuwania i skalowania lustra.
* **setReflectivity(double reflectivity), getReflectivity()**: Metody do ustawiania i pobierania współczynnika odbicia.
* **getLength()**: Oblicza długość lustra.
* **setHasBeenClicked(boolean hasBeenClicked), getHasBeenClicked(), intersectsMouseHitbox()**: Metody do zarządzania stanem kliknięcia i sprawdzania kolizji z wskaźnikiem myszy.

Klasa LineMirror umożliwia tworzenie, edycję i interakcję z obiektem lustra prostoliniowego w aplikacji. Jej struktura i działanie są podobne do klasy LightSensor, ale zawierają różne operacje i zachowania związane z różnymi rodzajami obiektów.


# OriginRay.class

Klasa OriginRay reprezentuje promień świetlny w aplikacji, który wychodzi z punktu źródłowego. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **group**: Obiekt JavaFX Group zawierający elementy graficzne promienia.
* **parentSource**: Obiekt, który jest źródłem promienia.
* **rayReflections**: Lista promieni reprezentujących odbicia tego promienia.
* **rayRenderer**: Obiekt RayCanvas do renderowania promienia na ekranie.
### Konstruktor:
Tworzy obiekt OriginRay z określonymi współrzędnymi początku i końca linii.
### Metody:
* **simulate()**: Symuluje ruch promienia świetlnego poprzez wykrywanie kolizji z elementami na scenie i obliczanie nowego końca promienia.
* **getRenderer()**: Zwraca obiekt RayCanvas służący do renderowania promienia.
* **setParentSource(Object parentSource), getParentSource()**: Metody do ustawiania i pobierania źródła rodzica promienia.

Metoda simulate() jest szczególnie istotna, ponieważ symuluje ruch promienia i sprawdza, czy promień koliduje z jakimkolwiek obiektem na scenie. Jeśli tak, aktualizuje końcowe współrzędne promienia na punkt kolizji. Ta metoda jest wykonywana w osobnym wątku, aby uniknąć blokowania interfejsu użytkownika podczas symulacji.

Klasa OriginRay umożliwia tworzenie, symulację i renderowanie promieni świetlnych w aplikacji, co jest kluczowe dla symulacji optyki lustrzanej i innych efektów optycznych.


#PanelSource.class
Klasa PanelSource reprezentuje źródło światła w postaci panelu. Oto główne elementy i funkcjonalności tej klasy:
### Atrybuty:
* **originRays**: Lista promieni pochodzących z tego źródła.
* **objectEditPoints**: Lista punktów edycji dla modyfikacji panelu.
* **rotate**: Obiekt do obracania panelu.
* **hitbox**: Prostokątne obszary trafień dla interakcji z myszą.
* **group**: Grupa zawierająca elementy graficzne panelu.
* **hasBeenClicked, isEdited**: Flagi śledzące stan panelu.
* **wavelength, brightness**: Parametry określające długość fali i jasność panelu.
### Metody:
* **create()**: Tworzy panel, generując promienie zgodnie z jego ustawieniami.
* **delete(), copy()**: Metody do usuwania i kopiowania panelu.
* **update()**: Aktualizuje panel i jego promienie.
* **openObjectEdit(), closeObjectEdit()**: Metody do otwierania i zamykania edycji panelu.
* **moveBy(double x, double y), scale(Point2D anchor)**: Metody do przesuwania i skalowania panelu.
* **setWhiteLight(boolean whiteLight), setWavelength(double wavelength)**: Metody do ustawiania parametrów panelu.
* **getLength()**: Oblicza długość panelu.
* **intersectsMouseHitbox()**: Sprawdza, czy panel przecina obszar trafienia myszy.

Ta klasa jest odpowiedzialna za tworzenie, zarządzanie i renderowanie paneli źródłowych w aplikacji. Pozwala użytkownikowi na interaktywną edycję paneli, manipulację nimi oraz obserwację zachowania promieni świetlnych generowanych przez panele.


# Prism.class

Klasa Prism reprezentuje obiekt geometryczny w kształcie graniastosłupa w aplikacji. Oto podział na główne komponenty i funkcjonalności:
### Atrybuty:
* **group**: Obiekt klasy Group z JavaFX, służący do zawierania obiektu graniastosłupa.
* **objectEditPoints**: Lista punktów edycji służących do modyfikowania kształtu graniastosłupa.
* **isEdited, hasBeenClicked**: Flagi do śledzenia stanu graniastosłupa.
### Konstruktor:
Inicjuje graniastosłup trzema zestawami współrzędnych (x1, y1), (x2, y2) i (x3, y3).
### Metody:
* **create()**: Ustawia wygląd graniastosłupa i dodaje go do sceny.
* **handleMouseClick(MouseEvent event)**: Obsługuje zdarzenia kliknięcia myszą na graniastosłupie w celu rozpoczęcia edycji.
* **openObjectEdit()**: Otwiera możliwość edycji graniastosłupa, umożliwiając modyfikację jego kształtu.
* **closeObjectEdit()**: Zamyka tryb edycji graniastosłupa.
* **delete(), copy()**: Metody służące do usuwania i kopiowania obiektu graniastosłupa.
* **moveBy(double x, double y)**: Przesuwa graniastosłup o określoną wartość (obecnie niezaimplementowane).
* **intersectsMouseHitbox()**: Określa, czy kursor myszy przecina się z obszarem graniastosłupa (obecnie zwraca false).

W sumie klasa ta zapewnia funkcjonalność tworzenia, edycji i interakcji z obiektami graniastosłupa w aplikacji. Użytkownicy mogą modyfikować kształt graniastosłupa, klikając na niego, a także kopiować lub usuwać go w razie potrzeby.



