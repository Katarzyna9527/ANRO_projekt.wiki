### Uruchamianie środowiska

1. Pobieramy najnowsze źródła poleceniem `git clone https://github.com/Katarzyna9527/ANRO_projekt`.
2. Przechodzimy do katalogu `ANRO_projekt`.
3. Wpisujemy w konsoli kod `source /opt/ros/jade/setup.bash; catkin_make`. Polecenie te kompiluje nasze zasoby.
4. (Zalecany podpunkt) Uruchamiamy polecenie `source devel/setup.bash` w katalogu ANRO_projekt.
5. Uruchamiamy skrypt `roslaunch anro envi.launch`.
6. Uruchamiamy skrypt `roslaunch anro display.launch`.
7. Dodajemy samochody. 
8. Wersja Kingi `rosrun cars cars_node`. A generator `rosrun anro cars_generator.py X Y`, gdzie X to liczba samochodów, a Y to czas pojawienia się nowego.
9. Wersja Karoliny `rosrun car car_node`.

### Szybkie uruchomienie

1. `git clone https://github.com/Katarzyna9527/ANRO_projekt; cd ANRO_projekt; source /opt/ros/jade/setup.bash; catkin_make`.
2. `source devel/setup.bash; roslaunch anro envi.launch`.
3. `source devel/setup.bash; roslaunch anro display.launch`.
4. `source devel/setup.bash; rosrun anro cars_generator.py 2 7`.


### Szybkie uruchomienie dla osób z problemami kompilacji

1. `git clone https://github.com/Katarzyna9527/ANRO_projekt; cd ANRO_projekt; source /opt/ros/jade/setup.bash; for i in {1..20}; do catkin_make; done`.
2. `source devel/setup.bash; roslaunch anro envi.launch`.
3. `source devel/setup.bash; roslaunch anro display.launch`.
4. `source devel/setup.bash; rosrun anro cars_generator.py 2 7`.