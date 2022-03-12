# developpements_arduino
Présente quelques exemples de développements pour Arduino

# Outils pour utiliser un Arduino à partir de Python 

On utilise un package [pyfirmata](https://pypi.org/project/pyFirmata/) ([documentation](https://pyfirmata.readthedocs.io/en/latest/index.html)) qui propose un protocole qui permet d'accéder aux fonctions hardware de l'Arduino à partir d'un code Python qui tourne sur une machine RaspberryPI, PC, etc

1. On doit d'abord installer le package 
`> pip install pyfirmata`
  Sur Raspbian, ceci installe le package sur `/usr/share/Arduino/libraries`

1. ensuite, on doit télécharger un module spécialisé sur l'Arduino pour exécuter le protocole de communication
`/usr/share/Arduino/libraries/examples/StandardFirmata/StandardFirmata.ino` (typiquement avec l'IDE Arduino)

1. Puis on développe un code Python qui contiendra l'algorithme de pilotage des actions sur l'Arduino

* `>>> from pyfirmata import Arduino, util`
* `>>> board = Arduino('dev/ttyACM0')`
* `>>> board.digital[13].write(1)`
* `>>> it = util.Iterator(board)`
* `>>> it.start()`
* `>>> board.analog[0].enable_reporting()`
* `>>> board.analog[0].read()`
* `0.661440304938`

# Tutos sur les capteurs pour Arduino

- https://randomnerdtutorials.com/arduino-bh1750-ambient-light-sensor/