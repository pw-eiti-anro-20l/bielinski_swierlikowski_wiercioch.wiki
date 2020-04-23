# Labolatorium 3

## Cel:
Rozwinięcie systemu z poprzedniego laboratorium. Stworzenie węzła, który będzie rozwiązywał prostą kinematykę manipulatora korzystając z metody analitycznej bez użycia KDL oraz drugiego węzła który będzie korzystał z KDL. Rezultat obu ma być publikowany na temacie.


## Stworzone pliki ROS
* **converter.py** - plik pythonowy do konwertowania notacji DH do parametrów odpowiednich dla pliku URDF
* **dh_parameters.json** - plik zawierający opis robota w notacji DH
* **urdf_parameters.yaml** - plik do którego 'converter.py' zapisuje przekonwertowaną notację DH
* **robot.urdf** - plik URDF zawierający opis nieruchomego robota
* **robot_movable.urdf** - plik URDF zawierający opis ruchomego robota
* **nonkdl.py** - węzeł bez wykorzystania KDL
* **kdl.py** - węzeł z wykorzystaniem KDL
* **rviz.launch** - plik roslaunch do odpalenia rviz i ustawienia odpowiednich parametrów w serwerze parametrów
* **nodes.launch** - plik roslaunch do odpalenia węzłów NONKDL_DKIN i KDL_DKIN
* **restrictions.json** - plik zawierający ograniczenia ruchu dla wszystkich stawów robota

## Poradnik uruchomienia
1. Umieścić folder w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`
4. Wywołać komendę `roslaunch lab3 rviz.launch` żeby uruchomić rviz.
5. Wywołać`roslaunch lab3 nodes.launch model:=robot_movable.urdf` żeby wyświetlić robota.

## Zmiana długości parametrów
Domyślnie wizualizowany jest robot o długościach członów równych kolejno 0,7 i 1. Długości członów są zapisywane do serwera parametrów za pomocą pliku **rviz.launch**. W celu zmiany długości członów należy zmienić wartości parametrów `dlugosc1` oraz `dlugosc2` w tym pliku.

## Ograniczenia ruchu stawów
W pliku restrictions.json znajdują się wartości liczbowe ograniczające ruchy stawów. Jeżeli robot wyjdzie poza te ograniczenia, to w konsoli wyświetli się odpowiedni komunikat, a węzły NONKDL_DKIN i KDL_DKIN będą publikowały pozycję końcówki zgodnie z zadanymi ograniczeniami nie zważając na pozycję robota.

## Graf:
![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/rosgraph3.svg "graf")
Gdyby obraz powyżej nie ładował się poprawnie (w naszym repozytorium ładuje się poprawnie):
https://github.com/MalinowyKulebiaczek/ANRO/blob/master/rosgraph3.svg


## Procedura testowania:
Program został pomyślnie przetestowany. Pozycje końcówki manipulatora są zgodne zarówno dla węzła z użyciem KDL jak i dla węzła bez KDL.

![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/plo3.png "graf")
Gdyby obraz powyżej nie ładował się poprawnie (w naszym repozytorium ładuje się poprawnie):
https://github.com/MalinowyKulebiaczek/ANRO/blob/master/plo3.png