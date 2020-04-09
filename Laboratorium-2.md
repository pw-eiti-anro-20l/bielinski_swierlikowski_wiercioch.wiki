# Labolatorium 2

## Cel:
Stworzenie wizualizacji robota o parametrach DH podanych przez prowadzącego przy pomocy URDF oraz RVIZ. 
Zadanie wymaga stworzenia dwóch wersji robota: z zablokowanymi oraz ruchomymi stawami.


## Stworzone pliki ROS
* **converter.py** - plik pythonowy do konwertowania notacji DH do parametrów odpowiednich dla pliku URDF
* **dh_parameters.json** - plik zawierający opis robota w notacji DH
* **urdf_parameters.yaml** - plik do którego 'converter.py' zapisuje przekonwertowaną notację DH
* **robot.urdf** - plik URDF zawierający opis nieruchomego robota
* **robot_movable.urdf** - plik URDF zawierający opis ruchomego robota

## Poradnik uruchomienia
1. Umieścić folder w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`
4. Uruchomić w terminalu komendę `roscore`
5. Uruchomić w terminalu komendę `roslaunch launch/display.launch model:=urdf/robot.urdf` do uruchomienia nieruchomego robota lub `roslaunch launch/display.launch model:=urdf/movable_robot.urdf` do uruchomienia ruchomego robota.

## Graf:
![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/urdf_steer/rosgraph2.svg "graf")

## Procedura testowania:
Program został pomyślnie przetestowany w całej swojej funkcjonalności.