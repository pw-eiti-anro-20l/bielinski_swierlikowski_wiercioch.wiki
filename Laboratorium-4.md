# Labolatorium 4

## Cel:
Rozwinięcie systemu z poprzedniego laboratorium. Stworzenie węzła _jint_ interpolującego trajektorię w przestrzeni konfiguracyjnej oraz węzła _oint_, który generuje, poprzez interpolację, pozycje pewnego układu w przestrzeni operacyjnej.



## Nowe stworzone pliki
* **jint.py** - skrypt interpolujący trajektorię robota w przestrzeni konfiguracyjnej
* **oint.py** - skrypt interpolujący trajektorię niezależnego od robota układu w przestrzeni konfiguracyjnej
* **Jint.srv** - plik _service_ określający struktury wykorzystywane do komunikacji przy interpolacji ruchu robota
* **Jint.srv** - plik _service_ określający struktury wykorzystywane do komunikacji przy interpolacji ruchu układu niezależnego od robota
* **drawTrajJint.py** - skrypt zapamiętujący trajektorię robota, aby można ją było zwizualizować w programie RVIZ
* **drawTrajOint.py** - skrypt zapamiętujący trajektorię układu niezależnego od robota, aby można ją było zwizualizować w programie RVIZ
* **initial.py** - skrypt wywołujący pierwszą usługę jint


## Przygotowanie środowiska
1. Umieścić folder w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`

## Poradnik uruchomienia interpolacji trajektorii robota:
1. Terminal: Wywołać komendę `roslaunch lab4 rviz.launch` żeby uruchomić rviz.
2. Terminal: Wywołać`roslaunch lab4 nodes.launch model:=robot_movable.urdf`.
3. Terminal: Uruchomić jint.py za pomocą komendy `rosrun lab4 jint.py`
4. Terminal: Wywołać komendę `rosservice call /jint -- j1 j2 j3 time type`, gdzie zamiast `j1 j2 j3` należy wpisać końcowe położenie stawów robota, a zamiast `time` czas, w jakim ma zostać wykonany ruch. W miejsce argumentu `type` należy wpisać `linear` lub `spline` w zależności od tego czy chcemy wykonać interpolację liniową czy krzywymi sklejanymi.

Położenie robota spoza ograniczeń wyszczególnionych w pliku _restrictions.json_ oraz ujemny czas ruchu zostaną odrzucone.

## Poradnik uruchomienia interpolacji trajektorii układu niezależnego od robota:
Wykonać dwa pierwsze punkty z poradnika powyżej, jeśli program RVIZ oraz plik nodes.launch z odpowiednimi argumentami nie zostały wcześniej włączone. Następnie należy wykonać poniższe kroki.
1. Terminal: Uruchomić oint.py za pomocą komendy `rosrun lab4 oint.py`
2. Terminal: Wywołać komendę `rosservice call /oint -- tx ty tz rx ry rz time`, gdzie zamiast `tx ty tz` należy wpisać końcowe położenie układu, a zamiast `rx ry rz` jego orientację. Argument `time` ma taką samą rolę jak w przypadku _jint_.

## Wizualizacja:
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab4/img/lab4.png "viz")
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab4/img/lab4_2.png "viz2")

## Graf:
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab4/img/jint_lab4.svg "graf")
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab4/img/oint_lab4.svg "graf2")

## Przebiegi:
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab4/img/oint_plot.png "asdf")