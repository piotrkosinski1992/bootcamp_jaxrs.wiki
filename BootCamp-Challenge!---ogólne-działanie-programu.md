Witam w programie do obsługi zamówień. Jest to aplikacja Webowa wykorzystująca Jax-rs (Jersey) i Mavena jako Build Management Tool. Proszę o wyrozumiałość o wygląd Front-Endu, zadanie miało na celu sprawdzenie znajomości javy :-D

Zasada działania programu:

- pod ścieżką "src/main/resources/orders" odkładane są zamówienia w rozszerzeniach xml i csv, inne formaty są ignorowane. Brak jakiejkolwiek danej w pojedyńczym requescie lub niewłaściwy format jednej z danych powoduje automatyczne odrzucenie zamówienia. W takiej sytuacji wyrzucany jest odpowiedni warning na konsoli a program przebiega dalej.
- Pod adresem http://localhost:8080 mamy możliwość wyprintowania wszystkich funkcjonalności wymienionych w specyfikacji
- Obok każdej z opcji znajduje się hiperłącze "Generate report", który jak sama nazwa wskazuje generuje "raport" na podstawie poszczególnych wytycznych. Raport generowany jest w formacie txt. Generowanie raportu uzależnione jest od "queryParameter" (generateReport=true/false) przekazywanego podczas requestu http. Lokalizacja raportu wyświetla się na stronie po przyciśnięciu hiperłącza "Generate report".
- funkcje dedykowane dla konkretnego klienta np "Print orders for a client (here example for clientId 1)  " są przedstawione dla konkretnego przypadku. Jeżeli chcielibyśmy sprawdzić funkcję dla innego klienta wystarczy zmienić w urlu id usera np. http://localhost:8080/webapi/orders/client/1 numer 1 zmienić na 2, żeby zobaczyć zamówienia klienta od id równym 2.



