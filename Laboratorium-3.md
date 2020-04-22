# Labolatorium 3

## Cel:
Rozwinięcie systemu z poprzedniego laboratorium. Stworzenie węzła, który będzie rozwiązywał prostą kinematykę manipulatora korzystając z metody analitycznej bez użycia KDL oraz drugiego węzła który będzie korzystał z KDL. Rezultat obu ma być publikowany na temacie.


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
5. Z poziomu katalogu `urdf_steer` uruchomić w terminalu komendę `roslaunch launch/display.launch model:=urdf/robot.urdf` do uruchomienia nieruchomego robota lub `roslaunch launch/display.launch model:=urdf/movable_robot.urdf` do uruchomienia ruchomego robota.

## Zmiana długości parametrów
Domyślnie wizualizowany jest robot o długościach członów równych 1. Nasze rozwiązanie przewiduje jednak zmianę długości członów poprzez serwer parametrów. W tym celu należy:
1. Ustawić wartości parametrów w terminalu przy pomocy komendy `rosparam set /dlugosc1 <wartosc>` lub `rosparam set /dlugosc2 <wartosc>` w zależności od tego, którego członu długość chcemy zmienić. Zamiast `<wartosc>`należy wstawić nową wartość członu.
2. Z poziomu katalogu `urdf_steer\urdf` uruchomić w terminalu komendę `python converter.py`. Wyświetlone zostaną wówczas komunikaty informujące czy zmiana długości członów została wykonana poprawnie. Jeśli wystąpił błąd, oznacza to, że zmieniony parametr jest niepoprawny - nie jest liczbą dodatnią. Program użyje wtedy domyślnej wartości 1. 
3. Ponownie uruchomić wizualizację robota, tj. wykonać punkt piąty z powyższego poradnika uruchomienia.

## Graf:
![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/rosgraph3.svg "graf")

## Procedura testowania:
Program został pomyślnie przetestowany. Pozycje końcówki manipulatora są zgodne zarówno dla węzła z użyciem KDL jak i dla węzła bez KDL.

![alt text](https://github.com/MalinowyKulebiaczek/ANRO/blob/master/plo3.png "graf")