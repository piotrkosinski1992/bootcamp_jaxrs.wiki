Order
- klasa do tworzenia obiektów poszczególnych zamówień

Orders
- klasa wykorzystywana przez JaxB do "rzutowania" zamówień z pliku xml na obiekty Order

OrderRepository
- Singleton, w którym inicjalizowana jest konwersja zamówień z plików do Listy javowej

OrderResource
- Klasa ma za zadanie przekierowywanie zapytań http na odpowiednie URLe i wykonywanie odpowiednich operacji back-endowych

PrintOrderService
- klasa pomost pomiędzy "widokiem" a "bazą danych" wykonująca logikę biznesową związaną z printowaniem odpowiednich operacji na zamówieniach

ReportOrderService
- klasa pomost pomiędzy "widokiem" a "bazą danych" wykonująca logikę biznesową związaną z generowaniem raportów na podstawie operacji na zamówieniach

CSVFileReader 
- klasa do odczytu zamówień z plików csv

XMLFileReader
- klasa do odczytu zamówień z plików xml

MessageCenter
- tu zgromadziłem informacje które wyświetlane są podczas działania programu pod powiednimi URLami dla dodania przejrzystości w klasie ResourceOrder

MyServletContextListener
- dzięki tej klasie po uruchomieniu tomcata pierwszą rzeczą jaka się stanie to zebranie zamówień z plików do listy (jeszcze przed jakimkolwiek wyborem dokonanym przez usera)

OrderValidator
- Klasa sprawdza czy poszczególne requesty są kompletne i czy spełniają warunki zamieszczone w specyfikacji

ReportGenerator
- Klasa odpowiedzialna za generowanie poszczególnych raportów do plików txt

WarningsCenter
- Tu zamieściłem dla przejrzystości warningi które wyświetlają się na konsoli gdy request zaczytany z pliku nie spełnia podstawowych wymagań
