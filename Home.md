Welcome to the twA104-ruleta-sanergo wiki!

El programa comienza dándote la bienvenida y preguntándote por el saldo inicial con el que deseas empezar a apostar. Esto lo hace llamando a la función "saldo_inicial" que almacena la cantidad introducida en la variable "saldo" del usuario.
Una vez elegido el saldo inicial con el que deseas empezar a apostar llama a la función "tipo_apuesta" para que puedas elegir entre los 3 tipos de apuestas distintas que  hay(par, impar o número). Al elegir la apuesta deseada, lo siguiente que te consulta es que cantidad que deseas apostar de tu saldo inicial, si eliges una cantidad mayor a la del saldo inicial el programa te da error y te  lo vuelve a preguntar. En el caso de querer apostar a un numero te deja elegir el numero entre 0 y 36. Este proceso lo hace, el programa, llamando a la función "apuesta" , que registra la cantidad de dinero apostada para restársela al saldo del usuario y sumársela al saldo del casino.
Después se activa la función "girar" que selecciona un numero al azar de la ruleta, que aparece en pantalla, en función de la hora para que siempre sean distintos y te dice si has ganado o no, apareciendo el nuevo saldo del usuario y del casino en pantalla. Esta última operación la realiza el programa sumando y restando lo correspondiente a cada saldo o implemente dejándolo igual (en caso de perder).
Además de las funciones ya nombradas hay dos mas: una que registra el saldo del casino almacenado en el fichero "Casino.txt", y otra que actualiza el saldo del casino tras cada apuesta.
final,mente el programa te da la opción de seguir apostando con el saldo restante o abandonar el juego. En caso de acabarse el saldo del usuario el programa se apaga automáticamente.

VÍDEO DEL PROGRAMA EN FUNCIONAMIENTO:
