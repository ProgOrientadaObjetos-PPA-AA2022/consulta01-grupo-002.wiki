### Universidad Técnica Particular de Loja
### Programación Orientada a Objetos

### Consulta

Integrantes: 
* 	Miguel Alvarez
* 	Daniel Torres

# **Python**

![image](https://user-images.githubusercontent.com/103690658/171771665-25b5dfca-14a4-40ad-864e-0c257a8ffb40.png)

Podemos decir que Python es un lenguaje de programación que es de alto nivel, el cual está basado en orientación a objetos y con una semántica dinámica integrada, que se usa principalmente para el desarrollo web.
Python es un lenguaje orientado a objetos, lo que quiere decir que tiene soporte de primer nivel para crear clases. No obstante, no es condición necesaria hacer uso de ellas para poder crear un programa. Python tiene un mecanismo que agrega clases con un mínimo de nuevas sintaxis y semánticas y es ideal para trabajar con grandes volúmenes de datos ya que, al ser multiplataforma, favorece su extracción y procesamiento.

# **Clases en Python**

Podemos definir que una clase sirve para crear nuestro propio tipo de dato que es definido por el usuario. Al momento de crear una nueva clase, estamos creando un nuevo tipo de objeto, lo que nos permite crear nuevas instancias de este tipo. Las instancias de una clase hacen relación a la creación de objetos de ese tipo y pueden tener métodos para modificar su estado.
Se consideran las clases y objetos, los principales bloques de desarrollo para Python por ser un lenguaje orientado a objetos.

Una clase en el lenguaje Python, se define con la instrucción class, seguida de un nombre genérico para el objeto.
La estructura de una clase en Python puede ser de la siguiente manera:

![image](https://user-images.githubusercontent.com/103690658/171771745-4320b68a-a731-4f72-9f55-22b36582986d.png)


También hay que tener en cuenta los siguientes conceptos para poder entender que es una clase en Python:

### **¿Qué es un atributo?**
Los atributos o propiedades de los objetos son las características que puede tener un objeto. Como ejemplo podemos decir si el objeto es persona, los atributos que tendría deberían ser:, nombre, apellido, cedula, sexo, altura, etc.
Podemos decir que los atributos son el dato que describen el estado de un objeto y pueden ser de cualquier tipo de dato.
 
![image](https://user-images.githubusercontent.com/103690658/171771771-64a5d81f-1405-4dc1-83c7-eabd881909d6.png)

### **¿Qué es un método?**
Un método es una función en sí, pero está dentro de una clase, podríamos llamar una función, pero cuando esta función está dentro de una clase quiere decir que es un método.
Un método lo que hace en realidad es determinar una acción o un comportamiento y también pueden tener métodos otros tipos de objetos.

Es simple definir un método, ya que solo lo añadimos en la clase y llamarlo desde el objeto con los paréntesis, como si se tratara de una función.
Existen diferentes tipos de métodos en Python:

●	**Métodos Estáticos. -** Se pueden definir con el decorador @staticmethod y no aceptan como parámetro ni la instancia ni la clase y pueden aceptar parámetros de entrada, pero no pueden modificar el estado ni de la clase ni de la instancia

![image](https://user-images.githubusercontent.com/103690658/171771811-f0bfdb3b-321d-49ee-81e4-1a1f556e06c5.png)

●	**Métodos de clase. -** Los métodos de clase reciben como argumento cls, que hace referencia a la clase. Por lo tanto, pueden acceder a la clase, pero no a la instancia.

![image](https://user-images.githubusercontent.com/103690658/171771836-8b36f516-5884-4220-bbfe-196c27c3f415.png)


●	**Métodos de Instancia. -** Los métodos de instancia son los métodos normales. Reciben como parámetro de entrada self que hace referencia a la instancia que llama al método y también pueden recibir otros argumentos como entrada.

![image](https://user-images.githubusercontent.com/103690658/171771849-91b38b3b-b8de-488b-9b12-22dca7cc0b8f.png)

# **Constructores en Python**

En Python llamamos un constructor a un método especial que nos ayuda a instanciar un objeto usando las definiciones encontradas en tu clase. Python usa este constructor para crear tareas como la inicialización (asignar valores a variables), que se necesiten para iniciar y también pueden verificar que exista suficientes recursos para que el objeto desempeñe cualquier otra tarea para iniciar.
El nombre del constructor es siempre el mismo, el nombre de la función constructora es __init__(). La función constructora se utiliza para inicializar todos los atributos de la clase. El constructor puede aceptar argumentos cuando es necesario crear objetos. También Python automáticamente crea un constructor vacío que no hace nada cuando creamos una clase sin la necesidad del constructor. Cada clase debe tener un constructor, aun cuando simplemente dependa del constructor.
 
![image](https://user-images.githubusercontent.com/103690658/171771891-2f19ea2d-f01c-410e-8f8b-7fdb21e4fb62.png)

### **Tipos de constructores:**
●	**Constructor predeterminado:** Es un constructor simple que no acepta ningún argumento y su definición tiene solo un argumento que es una referencia a la instancia que se está construyendo.

![image](https://user-images.githubusercontent.com/103690658/171771912-145a3dea-f0d7-4c62-9618-e0a9ae7f5c06.png)
 
●	**Constructor parametrizado:** En este tipo de constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el programador proporciona el resto de argumentos.
 
![image](https://user-images.githubusercontent.com/103690658/171771945-58cc5d47-662c-4396-bd22-db01a69203e3.png)


# **Objetos en Python**

Python también permite la programación orientada a objetos, que es un paradigma de programación en la que los datos y las operaciones que pueden realizarse con esos datos se agrupan en unidades lógicas llamadas objetos. 
### **¿Qué es un objeto?**
Los objetos en Python son la clave para poder entender la Programación Orientada a Objetos. 
Los objetos se definen usando clases (class()) y las variables que se definen en ella son propiedades comunes de ese objeto. Los objetos suelen representar conceptos del dominio del programa, como un estudiante, un vehículo, un computador, un celular, etc. Gracias a la programación orientada a objetos esta nos permite simplificar la lógica y estructura de programas extensos en los que intervienen muchos objetos que interactúan entre sí.
Los datos que describen las características del objeto se llaman atributos y son la parte estática del objeto, mientras que las operaciones que puede realizar el objeto se llaman métodos y son la parte dinámica del objeto.
Para crear un objeto en Python, solo se debe llamar a la clase para crear el objeto:

![image](https://user-images.githubusercontent.com/103690658/171771973-d61b14df-d137-4da7-bf7f-6c16ecae5d5c.png)


**Acceso a los atributos y métodos de un objeto**
Debemos saber las siguientes funciones para poder tener acceso al momento de utilizar los objetos:
●	**dir(objeto):** Esta función nos devuelve una lista con los nombres de los atributos y métodos del objeto objeto.
Para poder acceder a los atributos y métodos de un objeto se pone el nombre del objeto seguido del operador punto y el nombre del atributo o el método.
●	**objeto.atributo:** Accede al atributo atributo del objeto objeto.
●	**objeto.método(parámetros):**Ejecuta el método método del objeto objeto con los parámetros que se le pasen.
Ejemplo:
 
![image](https://user-images.githubusercontent.com/103690658/171771994-58d570c4-a9a2-47a6-989c-119fbbcfbc45.png)

**Referencias**
* Ali, A.-R. (25 de 02 de 2016). Una actualización suave sobre las clases y los objetos de Python. Obtenido de https://code.tutsplus.com/tutorials/a-smooth-refresher-on-pythons-classes-and-objects--cms-25598
 aprendeconalf. (08 de 03 de 2021). Programación Orientada a Objetos. Obtenido de https://aprendeconalf.es/docencia/python/manual/objetos/
* Foundation., P. S. (2022). Clases. Obtenido de https://docs.python.org/es/3/tutorial/classes.html#:~:text=Las%20clases%20de%20Python%20proveen,clase%20base%20con%20el%20mismo
* Gómez, J. J. (2022). Programación orientada a objetos (POO) en Python. Obtenido de https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/
* Hector Docs. (27 de 09 de 2018). Atributos y métodos. Obtenido de https://docs.hektorprofe.net/python/programacion-orientada-a-objetos/atributos-y-metodos/
* LIMA, A. (2022). CONSTRUCTORES EN PYTHON. Obtenido de https://es.acervolima.com/constructores-en-python/
* R.L., C. (2019). Programación orientada a objetos¶. Obtenido de https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion9/poo.html
* Regularovich, V. (2022). constructor de clases de python. Obtenido de https://www.linuxteaching.com/article/python_class_constructor
* Tutorial de Python. (2022). Clases. Obtenido de https://tutorial.recursospython.com/clases/
* uniwebsidad. (2013). 5.2. Programación Orientada a Objetos. Obtenido de https://uniwebsidad.com/libros/python/capitulo-5/programacion-orientada-a-objetos
* yacklyon. (07 de 10 de 2019). CURSO de PYTHON 2020 CONSTRUCTORES. Obtenido de https://www.youtube.com/watch?v=ElObT5rOx2M

