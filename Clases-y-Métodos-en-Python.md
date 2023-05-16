# Clases en Python

Una clase en Python se define como un molde o una plantilla que permite definir un conjunto de métodos y atributos, los cuales que traducen comportamientos y propiedades de entidades del mundo real a objetos abstractos.
 
En la programación orientada a objetos de Python las clases están sujetas a las mismas características que otros idiomas comparten, con la excepción de la Herencia ya que en Python se permite la herencia múltiple y la creación de clases que heredan el comportamiento de más de una clase principal.

Para crear una clase en Python esta se define usando la palabra clava “**class**” seguida del nombre que le pondremos a esta clase, dos puntos y por ultimo el cuerpo de clase donde irán nuestros métodos y atributos. Para identificar mejor a las clases se recomienda seguir las siguientes reglas de sintaxis:

* Solo comenzar con una letra o un subrayado _
* Solo contener letras, números y guiones bajos
* Capitalizar el primer carácter del nombre de la clase
<img src ="https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-daravan1/assets/115649501/ef46e7b8-1f23-4fe3-8687-c9c7e321a5af" width ="700" height="280">

Al tener nuestra clase inicializada pasamos a los atributos con los cuales trabajaremos.
## Atributos
Los atributos son variables que se definen dentro de una clase, son usados para guardar datos que pertenecen a objetos de esta clase y representar las características de estos. Los atributos como en otros en otros idiomas pueden ser de distintos tipos de datos como: enteros, flotantes, cadenas, listas, diccionarios, entre otros. En cuanto a visibilidad de los atributos en Python son todos públicos, en lugar de privado Python tiene una forma de indicar que una variable es no pública al colocar una barra baja al inicio de la variable. Esta indicación es solo demostrativa ya que todos los atributos pueden ser accedidos desde cualquier lugar del programa. Para inicializarlos se usa la palabra clave **__ init __**  seguido de todos los atributos que se usaran de esta forma:

<img src ="https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-daravan1/assets/115649501/639ff9f7-800d-4035-9ca8-b1b61cef54ed" width ="700" height="280">

# Métodos
Los métodos se utilizan dentro de la clase para realizar operaciones con los objetos creados. Para definir métodos en Python se utiliza la palabra clave “**def**” seguido del nombre dado al método y como primer parámetro el objeto al que se aplicará el método, que suele llamarse “**self**”. El parámetro “self” permite acceder y modificar los atributos y el comportamiento dentro del objeto específico en el que se llama al método. Dentro de los métodos existen los métodos dunder que son métodos que se usan para definir un comportamiento especial en las clases, estos son:
* __ init __ : que se utiliza para asignar los atributos iniciales a una clase.
* __ st r__ : que se utiliza para definir cómo se debe imprimir una instancia de la clase .
* __ repr __: que devuelve una cadena que puede ser usada para recrear un objeto.

Por ejemplo:
`def acelera(self): self.velocidad = self.velocidad + self.aceleracion`

### Bibliografía:

*https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/

*https://docs.python.org/es/3/tutorial/classes.html#class-objects

