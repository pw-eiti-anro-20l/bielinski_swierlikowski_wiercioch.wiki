# Labolatorium 5

## Cel:
Rozwinięcie systemu z poprzedniego laboratorium. Stworzenie węzła IKIN rozwiązującego kinematykę odwrotną manipulatora, nad którym dotychczas pracowaliśmy.


## Nowe stworzone pliki
* **ikin.py** - skrypt rozwiązujący kinematykę odwrotną robota
* **oint_cmd_rect.py** - skrypt zadający ruch końcówki po prostokącie
* **oint_cmd_ellipse.py** - skrypt zadający ruch końcówki po elipsie
* **drawTrajOint.py** - skrypt zapamiętujący trajektorię robota, aby można ją było zwizualizować w programie RVIZ

## Zmodyfikowane pliki
* **nodes.launch** - plik uruchamiający węzły:  robot_state_publisher, oint oraz IKIN. Poprzednia wersja tego pliku nie uruchamiała węzłów oint oraz IKIN. Zostało to zmienione, aby nie musieć ich włączać w osobnych terminalach. Dodatkowo ustawiono domyślny argument _model_ tak, aby domyślnie był włączany ruchomy model robota.

## Przygotowanie środowiska
1. Umieścić folder `lab5` w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`

## Poradnik uruchomienia:
1. Terminal: Wywołać komendę `roslaunch lab5 rviz.launch` żeby uruchomić rviz.
2. Terminal: Wywołać `roslaunch lab5 nodes.launch`.
3. Terminal: Zadać ruch robotowi. Można to zrobić na kilka sposobów:
   * Wywołać komendę 'rosrun lab5 oint_cmd_rect.py, aby wprawić końcówkę robota w ruch po prostokącie.
   * Wywołać komendę 'rosrun lab5 oint_cmd_ellipse.py, aby wprawić końcówkę robota w ruch po elipsie.
   * Wywołać komendę `rosservice call /oint -- tx ty tz rx ry rz time`, gdzie zamiast `tx ty tz` należy wpisać końcowe położenie układu, a zamiast `rx ry rz` jego orientację. W miejsce `time` czas, w jakim ma zostać wykonany ruch.

## Komunikaty błędów
W przypadku, kiedy zadane położenie końcówki jest niemożliwe do osiągnięcia, węzeł `IKIN` nie publikuje nowego położenia oraz sygnalizuje błąd odpowiednimi komunikatami w ROS log. Przykładowy komunikat wygląda następująco:
![alt text](https://github.com/pw-eiti-anro-20l/bielinski_swierlikowski_wiercioch/blob/master/lab5/img/lab5_bledy.png "bledy")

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