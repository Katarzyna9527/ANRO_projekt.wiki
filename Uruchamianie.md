### Uruchamianie środowiska

1. Pobieramy najnowsze źródła poleceniem `git clone https://github.com/Katarzyna9527/ANRO_projekt`.
2. Przechodzimy do katalogu `ANRO_projekt`.
3. Wpisujemy w konsoli kod `source /opt/ros/jade/setup.bash; catkin_make`. Polecenie te kompiluje nasze zasoby.
4. (Zalecany podpunkt) Uruchamiamy polecenie `source devel/setup.bash` w katalogu ANRO_projekt.
5. Uruchamiamy skrypt przygotowany przez Mateusza `roslaunch crossings envi.launch`.
6. Uruchamiamy node Maćka `rosrun vizualization vizualization_node`.
7.  Uruchamiamy mapę dziewczyn `roslaunch vizualization display.launch`.
8. Dodajemy MarkerArray i wybieramy z listy dostępnych te, które zawierają `lightbulb` oraz `visulalization`
9. Dodajemy samochody. 
10. Wersja Kingi `rosrun cars cars_node`.
11. Wersja Karoliny `rosrun car car_node`.