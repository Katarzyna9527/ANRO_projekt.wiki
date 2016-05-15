### Uruchamianie środowiska

1. Pobieramy najnowsze źródła poleceniem `git clone https://github.com/Katarzyna9527/ANRO_projekt`.
2. Przechodzimy do katalogu `ANRO_projekt`.
3. Wpisujemy w konsoli kod `source /opt/ros/jade/setup.bash; catkin_make`. Polecenie te kompiluje nasze zasoby.
4. (Zalecany podpunkt) Uruchamiamy polecenie `source devel/setup.bash` w katalogu ANRO_projekt.
5. Uruchamiamy skrypt przygotowany przez Mateusza `roslaunch crossings envi.launch` zmieniając wcześniej w tym pliku ścieżkę do pliku conffile. Ponowna kompilacja nie jest wymagana.
6. Uruchamiamy generator Kamili `./src/vizualization_map/generator_mapy.py`.
7. Uruchamiamy node Maćka `rosrun vizualization vizualization_node`.
8  Uruchamiamy mapę dziewczyn `roslaunch vizualization_map display.launch`.
9. Dodajemy MarkerArray i wybieramy z listy dostępnych te, które zawierają `lightbulb` oraz `visulalization`
10. Dodajemy samochody. 

Kinga, Karolina wstawcie tutaj swoje wersje poleceń, albo mi je prześlijcie.
