# Fotolab

Responsywna galeria fotograficzna z filtrowaniem według kategorii i podglądem zdjęć w powiększeniu. Interfejs korzysta z HTML, CSS i JavaScriptu. Pliki udostępnia serwer oparty na wbudowanym module HTTP w Node.js.

## Uruchomienie

Zainstaluj Node.js i uruchom serwer z katalogu projektu.

```sh
node server.js
```

Otwórz [localhost:3000](http://127.0.0.1:3000). Aby zatrzymać serwer, naciśnij `Ctrl+C`.

## Zdjęcia

Galeria korzysta z przykładowych zdjęć z Unsplash. Ich wczytanie wymaga dostępu do internetu. Adresy i podpisy zdjęć są w [public/index.html](public/index.html), a filtrowanie i podgląd obsługuje [public/script.js](public/script.js).
