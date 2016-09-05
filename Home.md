Aplikacja umożliwia komunikację między użytkownikami w sieci. W pierwszym kroku rejestrujemy użytkownika w oknie serwera.
Klikamy "Add", w nowym oknie wypełniamy pola. W polu mail wpisujemy np. "uzytkownik1", address ip: "localhost", password: "1234". Zapisujemy nowego użytkownika przyciskiem "add". Następnie w drugim mniejszym oknie logujemy się na zarejestrowanego wcześniej użytkownika, klikamy "Sign in". Pojawia się drugie okno pozwalające na komunikację między użytkownikiem a serwerem.

Czat z użyciem kanałów gniazd i selektorów.
Aplikacja składa się z:
* **serwera** (klasa Server),  który rejestruje (loguje) i derejestruje (wylogowuje) klientów, odbiera wiadomości i rozsyła do zalogowanych klientów.
* **Programu klienckiego** (klasa Client) z prostym GUI, które zapewnia:
logowanie do czatu, posyłanie wiadomości tekstowych (mała JTextArea) oraz widok wiadomości czatu (lista lub tabela lub duża JTextArea).
* **klasy Main**, która uruchamia Server i dwóch przykładowych klientów (z metody main).

