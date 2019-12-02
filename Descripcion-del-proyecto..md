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
Tambien cabe mencionar que los 0's y 1's se otorgan dependiendo de a donde vayan ser insertados en el arbol binario en nuestro caso es Izquierda(0) y Derecha(1) siendo la izquierda numeros menores a la raiz y mayores a la raiz a la derecha.

Para asignar los codigos binarios para cada caracter se recorre el arbol binario teniendo en cuenta lo anterior.
Es decir si para encontrar el caracter A con peso 53 tiene que recorrer el arbol izquierda,derecha,derecha,izquierda su codigo binario de ese caracter seria el 0110.

Cada caracter con su codigo binario es guardado dentro de una pila donde despues se escribe en un archivo de texto llamado codificado.txt

Decodificacion del codigo huffman.

Para la decodificacion Huffman toma el archivo de texto codificado.txt y 
