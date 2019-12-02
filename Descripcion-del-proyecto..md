Codificacion Huffman
El objetivo del codigo huffman es tener un codigo prefijo esto quiere decir que la representacion de un codigo encriptado en este caso binario no tenga varias representacion de ella por ejemplo:
A=01
B=010
C=0
D=110
Como decodificariamos este codigo?
Tenemos varias maneras


Para este metodo de encriptacion se selecciono el arbol binario que otorga cadenas de bits 0's y 1's dependiendo del numero de recorrido que se haga para encontrar el carácter deseado para esto se otorgan diferentes pesos a cada tipo de caracter que vayamos a utilizar ,para utilizar la menor memoria posible utilizamos un archivo llamado frecuencias.txt que dice la cantidad de veces que puede aparecer cada caracter.
Por ejemplo:
A=53
B=23
C=134
E=65
También cabe mencionar que los 0's y 1's se otorgan dependiendo de a donde vayan ser insertados en el árbol binario en nuestro caso es Izquierda(0) y Derecha(1) siendo la izquierda números menores a la raíz y mayores a la raíz a la derecha.

Para asignar los codigos binarios para cada caracter se recorre el arbol binario teniendo en cuenta lo anterior.
Es decir si para encontrar el caracter A con una frecuencia 53 tiene que recorrer el arbol izquierda,derecha,derecha,izquierda su codigo binario de ese caracter seria el 0110.
posteriormente se le asigna un peso a cada frecuencia y para que después sea comprimido de una manera mas eficiente.
Cada caracter con su codigo binario es guardado dentro de una pila donde después se escribe en un archivo de texto llamado codificado.txt

Decodificacion del codigo huffman.
Para la decodificacion de Huffman toma el archivo de texto codificado.txt y 
Pues resulta que decodificar es mucho más fácil que codificar. Sólo fue necesario seguir estos pasos:
Cargar el diccionario a la memoria
Empezar a leer bits del archivo binario (saltarse el primer 1).
Leer bits de uno en uno, y checar si la cadena de bits está en el diccionario
Si encontramos la cadena de bits en el diccionario, escribir al archivo de salida
Si es el final, terminar. Si no,repetimos el paso anterior.
