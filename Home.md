# Termin ostateczny 9 czerwca 2016

## Założenia projektowe

Mapa będzie zawierała informacje o rozmieszczeniu skrzyżowań wraz z długością ulic.
Światła będą dostarczały informacje o swoim aktualnym stanie. Zakładamy, że pierwsza wersja symulacji nie będzie zawierała skrzyżowań bez świateł. Między skrzyżowaniem a samochodem istnieje dwustronna komunikacja. Samochód subskrybuje się do skrzyżowania, do którego się zbliża wysyłając mu jednocześnie informację o swojej prędkości i z którego skrzyżowania dojeżdża. Przy dojeżdżaniu do środka skrzyżowania samochód informuje asynchronicznie skrzyżowanie o chęci przejechania  w wybranym kierunku. Tak długo, jak skrzyżowanie nie wyśle potwierdzenia to samochód zwalnia aż do całkowitego zatrzymania. Skrzyżowanie po wysłaniu potwierdzenia wysyła także informacje o kolejnym skrzyżowaniu i odległości do niego.

Samochód będzie zawierał informację o swojej prędkości, początkowym skrzyżowaniu oraz skrzyżowaniu do którego się zbliża. Kierunek skrętu na najbliższym skrzyżowaniu będzie losowy  w oparciu o możliwych skrętach, które dostarczy skrzyżowanie. Samochód będzie także zawierał informację o odległości od początku oraz całkowitej odległości dzielącą skrzyżowania. Będzie to potrzebne przy wizualizacji.

Wizualizacja pobierze na początku informację od mapy, a potem będzie cyklicznie dostawać informację od wszystkie samochodów i świateł.



