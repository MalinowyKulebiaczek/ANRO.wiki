# Labolatorium 2

## Cel:
Tworzymy własny pakiet jako nowy pakiet w katalogu roboczym wykorzystywanym podczas przechodzenia poprzedniego przewodnika
Tworzymy program (może korzystać z ROS), w którym przeliczymy parametry DH na reprezentacje rotacji adekwatną dla URDF (RPY lub kwaternion)
pomocna będzie dokumentacja KDL http://wiki.ros.org/kdl
Tworzymy plik URDF robota o zadanych parametrach w notacji Denavita-Hartenberga
Całego robota można umieścić na członie (podstawie) unoszącym go ponad poziom ziemi
Do robota dołączamy narzędzie w postaci członu bez wewnętrznych stopni swobody
Parametry takie jak długość członów powinny być wczytywane z serwera parametrów
W pierwszym podejściu traktujemy stawy jako zablokowane
Tworzymy plik roslaunch i wizualizujemy robota w RVIZ, z użyciem robot_state_publisher.
Tworzymy drugi plik URDF z ruchomymi stawami
Tworzymy drugi plik roslauch, który uruchomi joint_state_publisher do poruszania stawami
Oba pliki roslaunch uruchamiamy w oddzielnych konsolach. Pierwszy uruchamia RVIZ i jest stale uruchomiony, o ile nie zmienia się plik URDF. Drugi uruchamia pozostałe części systemu.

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