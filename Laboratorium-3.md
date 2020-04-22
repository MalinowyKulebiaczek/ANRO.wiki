# Labolatorium 3

## Cel:
Rozwinięcie systemu z poprzedniego laboratorium. Stworzenie węzła, który będzie rozwiązywał prostą kinematykę manipulatora korzystając z metody analitycznej bez użycia KDL oraz drugiego węzła który będzie korzystał z KDL. Rezultat obu ma być publikowany na temacie.


## Stworzone pliki ROS
* **converter.py** - plik pythonowy do konwertowania notacji DH do parametrów odpowiednich dla pliku URDF
* **dh_parameters.json** - plik zawierający opis robota w notacji DH
* **urdf_parameters.yaml** - plik do którego 'converter.py' zapisuje przekonwertowaną notację DH
* **robot_movable.urdf** - plik URDF zawierający opis ruchomego robota
* **rviz.launch** - plik launch który uruchamia środowisko rviz
* **nodes.launch** - plik launch który uruchamia oba węzły (z KDL i bez KDL)

## Poradnik uruchomienia
1. Umieścić folder w katalogu catkin z projektami 
2. Uruchomić w terminalu komendę `. ~/catkin_ws/devel/setup.bash` żeby dodać przestrzeń roboczą do środowiska ROS
3. Uruchomić w terminalu w katalogu `~/catkin_ws/` komendę `catkin_make`
4. Uruchomić w terminalu komendę `roscore`
5. Uruchomić w terminalu komendę `roslaunch lab3 rviz.launch`
6. Uruchomić w terminalu komendę `roslaunch lab3 nodes.launch model:=robot_movable.urdf`

## Graf:
![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/rosgraph3.svg "graf")

## Procedura testowania:
Program został pomyślnie przetestowany. Pozycje końcówki manipulatora są zgodne zarówno dla węzła z użyciem KDL jak i dla węzła bez KDL.

![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/plo3.png "graf")