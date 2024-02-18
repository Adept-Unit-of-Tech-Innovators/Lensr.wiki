# EditPoint.class
Klasa EditPoint reprezentuje punkt edycji w aplikacji. Oto jej główne elementy:
### Atrybuty:
* **hasBeenClicked**: Określa, czy punkt został kliknięty.
* **onClickEvent**: Obsługa zdarzenia kliknięcia.
### Konstruktor:
Inicjuje punkt edycji o zadanych współrzędnych (centerX, centerY). Ustawia szerokość i wysokość punktu na 8.0, wypełnia go czerwoną barwą, a obwódkę czarną. Ustawia grubość obwódki na 1.0 oraz typ obwódki na StrokeType.INSIDE. Przesuwa punkt na wierzch.
### Metody:
* **handleMousePressed()**: Obsługuje zdarzenie naciśnięcia myszy. Ustawia flagę LensrStart.isMousePressed na true, ustawia hasBeenClicked na true, zmienia kursor na Cursor.CLOSED_HAND oraz wywołuje obsługę zdarzenia kliknięcia, jeśli została ustawiona.
* **setOnClickEvent(EventHandler<MouseEvent> onClickEvent)**: Ustawia obsługę zdarzenia kliknięcia.
* **setCenterX(double centerX)**: Ustawia współrzędną X środka punktu.
* **setCenterY(double centerY)**: Ustawia współrzędną Y środka punktu.
* **setCenter(Point2D center)**: Ustawia współrzędne punktu na podstawie obiektu Point2D.
* **getCenterX()**: Zwraca współrzędną X środka punktu.
* **getCenterY()**: Zwraca współrzędną Y środka punktu.
* **getCenter()**: Zwraca obiekt Point2D reprezentujący środek punktu.

Klasa EditPoint umożliwia tworzenie i manipulację punktami edycji w aplikacji, co jest istotne dla interakcji użytkownika z elementami interfejsu graficznego.


# Graph.class
Klasa Graph reprezentuje wykres w aplikacji. Oto jej główne elementy:
### Atrybuty:
* **group**: Grupa zawierająca elementy wykresu.
* **data**: Lista przechowująca dane wykresu.
* **dataSource**: Obiekt źródłowy dostarczający danych do wykresu.
* **dataStartTextField**: Pole tekstowe dla początkowej wartości danych na osi X.
* **dataEndTextField**: Pole tekstowe dla końcowej wartości danych na osi X.
* **yAxisMaxLabel**: Etykieta dla maksymalnej wartości na osi Y.
* **yAxisMinLabel**: Etykieta dla minimalnej wartości na osi Y.
* **graphStart**: Początkowa wartość na osi X.
* **graphEnd**: Końcowa wartość na osi X.
### Konstruktor:
Inicjuje wykres na podstawie podanych współrzędnych (x, y) oraz szerokości i wysokości. Ustawia właściwości kontekstu graficznego. Tworzy pola tekstowe dla wartości początkowej i końcowej na osi X oraz etykiety dla osi Y. Dodaje elementy do grupy i ustawia focus na scenie.
### Metody:
* **setDataSource(Object dataSource)**: Ustawia obiekt źródłowy dostarczający dane do wykresu.
* **clear()**: Czyści obszar wykresu.
* **drawGraph()**: Rysuje wykres na podstawie dostępnych danych.
* **hide()**: Ukrywa wykres.
* **show()**: Wyświetla wykres.

Klasa Graph umożliwia tworzenie i manipulację wykresami w aplikacji, co jest istotne dla prezentacji danych wizualnych.


# Intersections.class

### Dokumentacja dla klasy Intersections:
Klasa Intersections zawiera metody służące do obliczania punktów przecięcia promienia świetlnego z różnymi kształtami geometrycznymi oraz kątów odbicia promienia od lustra.
### Metody:
* **getRayLineIntersectionPoint(Ray ray, Line line)**: Oblicza punkt przecięcia promienia świetlnego z prostą.
* **getRayEllipseIntersectionPoint(Ray ray, Ellipse ellipse)**: Oblicza punkty przecięcia promienia świetlnego z elipsą.
* **getRayArcIntersectionPoint(Ray ray, Arc arc)**: Oblicza punkty przecięcia promienia świetlnego z łukiem.
* **getLineReflectionAngle(Ray ray, Line mirror)**: Oblicza kąt odbicia promienia świetlnego od prostej.
* **getEllipseReflectionAngle(Ray ray, Ellipse mirror)**: Oblicza kąt odbicia promienia świetlnego od elipsy.

Klasa Intersections umożliwia manipulację przecięciami promienia świetlnego z różnymi kształtami geometrycznymi oraz obliczanie kątów odbicia, co jest istotne w symulacji efektów optycznych i interakcji światła z różnymi obiektami.


# MirrorMethods.class
Klasa MirrorMethods zawiera metodę do aktualizacji źródeł światła w aplikacji.
### Metody:
* **updateLightSources()**: Aktualizuje wszystkie źródła światła w aplikacji. Iteruje przez listę źródeł światła przechowywanych w kolekcji LensrStart.lightSources i wywołuje metodę update() dla każdego źródła światła. Jeśli źródło światła jest obiektem klasy BeamSource, wywołuje metodę update() dla tego obiektu. Jeśli jest obiektem klasy PanelSource, również wywołuje metodę update() dla tego obiektu.

Klasa MirrorMethods ułatwia zarządzanie aktualizacją źródeł światła w aplikacji, co jest istotne w symulacji ruchu promieni świetlnych i ich interakcji z różnymi elementami sceny.


# ParameterSlider.class
Klasa ParameterSlider rozszerza JFXSlider i służy do tworzenia suwaków parametrycznych w aplikacji. Suwaki te pozwalają użytkownikowi zmieniać różne parametry obiektów w aplikacji, takie jak długość fali, przepuszczalność, szerokość pasma itp.

### Metody:
* **ParameterSlider(Object source, ValueToChange valueToChange, SliderStyle sliderStyle)**: Tworzy nowy suwak parametryczny na podstawie określonego obiektu źródła, typu parametru do zmiany i stylu suwaka. Inicjuje wartości minimalne, maksymalne i początkowe suwaka w zależności od wartości 
parametru do zmiany oraz aktualnego obiektu źródła. Dodaje obserwatora zmian wartości suwaka i obsługę akcji wprowadzania tekstu w polu tekstowym.
* **setCurrentSource(Object source)**: Ustawia aktualny obiekt źródła dla suwaka i aktualizuje wartości suwaka na podstawie tego źródła.
* **hide()**: Ukrywa suwak, aktualizuje wartość suwaka na podstawie wprowadzonego tekstu w polu tekstowym i przywraca widoczność przycisków na pasku narzędziowym.
* **show()**: Pokazuje suwak i ukrywa przyciski na pasku narzędziowym.
* setCorrectValues(): Ustawia odpowiednie wartości minimalne, maksymalne i początkowe suwaka na podstawie typu parametru do zmiany oraz aktualnego obiektu źródła.

Wewnętrzne enumy ValueToChange i SliderStyle definiują typy parametrów do zmiany oraz style suwaków.

Klasa ParameterSlider umożliwia interaktywną zmianę parametrów różnych obiektów w aplikacji za pomocą suwaków, co przyczynia się do lepszego zrozumienia i dostosowania zachowania symulacji.


# ParameterToggle.class
Klasa ParameterToggle rozszerza JFXToggleButton i służy do tworzenia przełączników parametrycznych w aplikacji. Przełączniki te umożliwiają użytkownikowi zmianę różnych parametrów obiektów w aplikacji, takich jak tryb światła.
### Metody:
* **ParameterToggle(Object source, ParameterToChange parameterToChange)**: Tworzy nowy przełącznik parametryczny na podstawie określonego obiektu źródła i typu parametru do zmiany. Dodaje obserwatora akcji przycisku, który obsługuje zmianę parametru w obiekcie źródłowym.
* **setCurrentSource(Object currentSource)**: Ustawia aktualny obiekt źródła dla przełącznika.
* **show()**: Pokazuje przełącznik i ukrywa przyciski na pasku narzędziowym.
* **hide()**: Ukrywa przełącznik i przywraca widoczność przycisków na pasku narzędziowym.

Wewnętrzny enum ParameterToChange definiuje typy parametrów do zmiany za pomocą przełącznika.

Klasa ParameterToggle umożliwia interaktywną zmianę parametrów różnych obiektów w aplikacji za pomocą przełączników, co pozwala użytkownikowi dostosować zachowanie symulacji w zależności od ustawionych preferencji.


# RayCanvas.class
Klasa RayCanvas rozszerza Canvas i służy do rysowania promieni na płótnie w aplikacji. Pozwala na wyświetlanie promieni o różnych kolorach i grubościach na płótnie.
### Metody:
* **RayCanvas(double width, double height)**: Tworzy nowy obiekt płótna promieni o określonej szerokości i wysokości. Ustawia właściwość setMouseTransparent(true), aby płótno nie przeszkadzało w przechwytywaniu zdarzeń myszy. Ustawia również efekt mieszania BlendMode.LIGHTEN, który zapewnia, że kolory promieni zostaną dodane do istniejących kolorów na płótnie.
* **drawRays(List<Ray> rays)**: Rysuje promienie na płótnie na podstawie listy obiektów promieni przekazanej jako argument. Iteruje przez listę promieni i dla każdego promienia ustawia jego kolor i grubość, a następnie rysuje go na płótnie.
* **clear()**: Czyści płótno, usuwając wszystkie obecne promienie przez wywołanie metody clearRect() na kontekście graficznym płótna.

Klasa RayCanvas umożliwia wygodne wyświetlanie promieni na płótnie w aplikacji, co jest przydatne do wizualizacji zachowania promieni świetlnych w symulacji optyki.


# ToolbarButton.class
Klasa ToolbarButton rozszerza JFXButton i reprezentuje przycisk używany w pasku narzędziowym aplikacji. Przycisk ten jest używany do aktywacji określonych funkcji lub operacji w aplikacji.
### Pola:
* **valueToSet**: Reprezentuje wartość przypisaną do tego przycisku, która zostanie ustawiona w klasie LensrStart, gdy ten przycisk zostanie naciśnięty. Jest to typ wyliczeniowy LensrStart.Key.
* **label**: Reprezentuje etykietę wyświetlaną na przycisku.
### Metody:
* **ToolbarButton(String label, LensrStart.Key valueToSet, int layoutX, int layoutY)**: Tworzy nowy obiekt przycisku paska narzędziowego z określoną etykietą, wartością do ustawienia oraz pozycją (layoutX, layoutY). Ustawia tekst przycisku na podstawie etykiety, ustawia jego pozycję oraz styl klasowy "button". Dodatkowo przesuwa przycisk na wierzch (do przodu) warstwy renderowania.
* **addToRoot()**: Dodaje przycisk do korzenia sceny (LensrStart.root), umożliwiając jego wyświetlanie na ekranie.
* **updateRender()**: Aktualizuje wygląd przycisku na podstawie tego, czy przypisana wartość valueToSet zgadza się z aktualnie wciśniętym klawiszem (przechowywanym w LensrStart.keyPressed). Jeśli wartości się zgadzają, dodaje klasę stylu "button-selected" do stylów przycisku, w przeciwnym razie usuwa tę klasę.

Klasa ToolbarButton umożliwia tworzenie i obsługę przycisków w pasku narzędziowym aplikacji oraz reagowanie na ich naciśnięcia w celu wykonania odpowiednich działań.


# UserControls.class
Klasa UserControls zawiera zestaw metod do obsługi interakcji użytkownika w aplikacji. Pozwala na dodawanie, edycję oraz manipulację obiektami na scenie.
### Metody:
* **setUserControls()**: Ta metoda inicjuje obsługę zdarzeń myszy i klawiatury. Rejestruje zdarzenia dla przycisków myszy (naciśnięcie, przeciągnięcie, zwolnienie) oraz klawiszy (naciśnięcie, zwolnienie). W zależności od stanu aplikacji (tryb edycji) oraz wciśniętych klawiszy, wywołuje odpowiednie akcje, takie jak dodawanie nowych obiektów, manipulacja nimi czy zmiana stanu edycji.
* **placeNewObject()**: Metoda ta jest wywoływana podczas dodawania nowego obiektu na scenie. Na podstawie wciśniętego klawisza określa, jaki rodzaj obiektu należy utworzyć, tworzy ten obiekt, dodaje go do sceny oraz inicjuje odpowiednie ustawienia (np. otwarcie panelu edycji obiektu).
* **closeCurrentEdit()**: Metoda zamyka aktualnie edytowany obiekt. Sprawdza, czy aktualnie edytowany obiekt jest grupą (np. grupą elementów edytowalnych), a następnie zamyka edycję wszystkich jego składników.
* **resetHasBeenClicked()**: Metoda resetuje flagę hasBeenClicked dla wszystkich interaktywnych obiektów na scenie. Jest to użyteczne po zakończeniu edycji obiektu, aby umożliwić ponowne kliknięcie na ten obiekt lub inne.

Te metody zapewniają kompleksową obsługę interakcji użytkownika w aplikacji, umożliwiając dynamiczne dodawanie, edycję i usuwanie obiektów na scenie. Dodatkowo, logika obsługi klawiatury pozwala na wygodne sterowanie trybem edycji oraz interakcją z obiektami za pomocą klawiszy strzałek i innych klawiszy funkcyjnych.


# LensrStart.class

Klasa LensrStart jest punktem wejścia do aplikacji i zarządza jej inicjalizacją oraz uruchomieniem.
### Pola:
* **lock**: Obiekt blokady służący do synchronizacji wątków.
* **mirrorColor**: Kolor luster używany w aplikacji.
* **globalStrokeWidth**: Szerokość linii dla rysowania obiektów.
* **editPointSize**: Rozmiar punktu edycji.
* **SIZE**: Stała określająca rozmiar sceny.
* **whiteLightRayCount**: Liczba promieni dla światła białego.
* **panelRayCount**: Liczba promieni dla panelu świetlnego.
* **root**: Korzeń sceny.
* **scene**: Scena aplikacji.
* **lightSources**: Lista źródeł światła.
* **mirrors**: Lista luster.
* **editPoints**: Lista punktów edycji.
* **mousePos**: Pozycja myszy.
* **keyPressed**: Aktualnie wciśnięty klawisz.
* **shiftPressed**: Flaga określająca, czy klawisz Shift jest wciśnięty.
* **altPressed**: Flaga określająca, czy klawisz Alt jest wciśnięty.
* **isEditMode**: Flaga określająca, czy aplikacja znajduje się w trybie edycji.
* **isMousePressed**: Flaga określająca, czy mysz jest wciśnięta.
* **editedShape**: Aktualnie edytowany kształt.
* **toolbar**: Lista przycisków paska narzędzi.
* **wavelengthSlider, passbandSlider, peakTransmissionSlider, FWHMSlider, reflectivitySlider, startPassbandSlider, endPassbandSlider, whiteLightToggle**: Suwaki i przełączniki parametrów.
* **mouseHitbox**: Prostokąt reprezentujący obszar myszy.
* **taskPool**: Pula wątków dla zadań aplikacji.
### Metody:
* **start(Stage primaryStage)**: Metoda uruchamiana przy starcie aplikacji. Inicjuje interfejs graficzny, dodaje przyciski paska narzędzi do sceny oraz obsługuje interakcje użytkownika.
* **main(String[] args)**: Metoda główna aplikacji, uruchamia aplikację JavaFX.
* **static { ... }**: Blok inicjalizacyjny statyczny, inicjuje wszystkie pola statyczne klasy.

Klasa LensrStart jest kluczowym elementem struktury aplikacji, zarządza jej podstawowymi aspektami i zapewnia punkt wejścia do interakcji użytkownika.
