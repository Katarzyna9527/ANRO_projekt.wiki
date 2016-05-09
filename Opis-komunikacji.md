
### Opis komunikacji samochód ze skrzyżowaniem:

Samochód zmieniając skrzyżowanie posiada ID następnego skrzyżowania, czyli zna topic, na który wysyła informację z zapytaniem o dostępne kierunki jazdy i swoim ID. 
Skrzyżowanie od razu wysyła informacje do samochodu z dostępnymi kierunkami. W odebranej przez samochód tablicy będą znajdowały się możliwe skręty.

Samochód losuje kierunek skrętu i w odpowiedniej odległości przed nim wysyła informację o swoim ID wraz z kierunkiem, który wylosował. Skrzyżowanie przyjmuje chęć przejazdu i wysyła dane w momencie, kiedy droga przejazdu jest wolna i dozwolona. Wysyłane informację zawierają informację 
o następnym skrzyżowaniu(ID oraz długość). Dodatkowo wysyłana jest informacja o ostatnim samochodzie, który pokonywał tę samą trasę. 

Po zjeździe ze skrzyżowania, samochód wysyła informację o swoim ID i o tym, że pokonał już skrzyżowanie. W tym momencie samochód zmienia topic z którym rozmawia
oraz kontaktuje się z samochodem, aby sprawdzić, aby nie nasępiło zderzenie
### Opis komunikacji skrzyżowanie z światłami

Każdy obiekt świateł posiada osobny topic, na który wystawia aktualną stan świateł, czyli dozwolone kierunki. Światła dostarczają informacje o możliwych kierunkach skrętu. 


### Opis komunikacji samochodu z innymi samochodami
//niestety o tym temacie mało ustaliliśmy i mało zapisaliśmy.

Każdy samochód traktujemy jako serwis. Samochód po dostaniu ID poprzedniego samochodu podążającego tą samą trasą wysyła zapytanie z informacjami o początkowym i końcowym skrzyżowaniu. W odpowiedzi będzie zawierała się informacja o odległości od początku. Jeśli ona będzie ujemna to traktujemy, że samochód już nie podąża tą trasą. Jeśli dostaniemy informację to powinniśmy cyklicznie sprawdzać odległość. Warto zauważyć, że musimy sprawdzić, czy nie gadamy z samym sobą.

### Wizualizacja

każdy samochód oraz światła publikują swoje dane na potrzeby wizualizacji. Światła wysyłają dokładnie te same dane, co w przypadku komunikacji ze skrzyżowaniami. Samochody natomiast 30 razy na sekundę publikują informację o swoim początkowym skrzyżowaniu oraz końcowym wraz z odległością od początku.
![](https://raw.githubusercontent.com/Katarzyna9527/ANRO_projekt/master/schema.png)
