# Labolatorium 1
## Cel:
Stworzyć węzeł systemu ROS pozwalający sterować żółwiem (turtlesim z beginners tutorial) przy użyciu klawiszy klawiatury innych niż strzałki oraz stworzyć plik launch uruchamiający okno z żółwiem i wyżej wymieniony węzeł.
## Stworzone pliki ROS
* **move.py** - Węzęł ROS służący do sterowania żółwiem `turtlesim_node` z pakietu `turtlesim`
* **turtlesim_steer.launch** - plik roslaunch uruchamiający jednocześnie węzeł `turtlesim_node` jak i `move.py`
## Poradnik uruchomienia
1. Umieścić folder w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`
4. Uruchomić w terminalu komendę `roscore`
5. Uruchomić w terminalu komendę `roslaunch turtlesim_steer turtlesim_steer.launch`
6. Sterowanie odbywa się za pomocą klawiszy WASD
## Graf:
![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/rosgraph.svg "graf")
## Zmiana klawiszy sterowania
Można zmienić klawisze sterowania z domyślnych WASD na inne ustawiając odpowiedni parametr na serwerze parametrów ROS. Żeby to zrobić należy w terminalu uruchomić komendę `rosparam set steering_keys_list [w,a,s,d]`, gdzie zamiast `w`, `a`, `s` i `d` należy wpisać swoje preferowane klawisze do sterowania. Należy ponownie uruchomić węzeł `move.py` żeby zmiany były widoczne.