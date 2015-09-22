# Tworzenie nowych metod dla Data Explorera (DE).
Obecnie wszystkie pliki metod wizualizacji znajdują się w katalogu visualisation_methods. 
Każda metoda ma także osobny katalog na własną implementacje i zawiera pliki: _modal.html.haml, chart.html.haml,chart.js(.erb), info.json oraz plugin.rb. W celu poprawnego działania, należy zaimplementować każdy z tych plików. By nowa metoda została wykryta przez DE, należy odpowiednio uzupełnić plik info.json oraz dodać wpis z nazwą metody do tablicy methods w pliku methods.json, który znajduje się w katalogu config. Aby obrazek metody został załadowany musi znajdować się w katalogu app/assets/images. Dzięki temu po odświeżeniu zostanie załadowana nowa zawartość.

* **_modal.html.haml** – jest to kod okna napisany w Haml’u wraz z obsługującymi go skryptami w JavaScript’cie. Okno jest dynamicznie załadowywane po kliknięciu na nazwę metody w panelu. Umożliwia ono wybranie parametrów dla wykresu oraz następnie wczytanie wykresu po kliknięciu na przycisk „Load Chart”. Jest tam też część odpowiedzialna za dynamiczne aktualizowanie dostępnych parametrów.   

* **info.json** - przechowuje informacje dotyczące danej metody: nazwę, identyfikator, grupę, nazwę reprezentującego metodę obrazka i krótką charakterystykę.

* **chart.html.haml** – kod dodatkowego okienka w Haml’u, które jest każdorazowo dodawane do modalki po kliknięciu „Load Chart”. W nim znajduje się wyrenderowany wykres.

* **chart.js** – globalna funkcja, która ma na celu wygenerować wykres danej metody.

* **plugin.rb** – w nim znajduje się cała logika dotycząca tworzenia wynikowego zbioru danych. Główną funkcją jest handler – korzystając z funkcji pomocniczych przelicza dane z bazy dla zadanych parametrów. Zwracany jest gotowy skrypt w JavaScript’cie z załączonymi danymi dla funkcji rysującej.

(in Polish) TODO: Translate