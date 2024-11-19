# Test en Desarrollado de Software

En el contexto del desarrollo de software, un "test" (prueba) se refiere a un conjunto de acciones diseñadas para evaluar el comportamiento de un componente, módulo o sistema en particular. Los tests son esenciales para garantizar que el software funcione según lo previsto y para detectar posibles errores o fallos.

Existen diferentes tipos de tests, incluyendo pruebas unitarias, pruebas de integración, pruebas de sistema, entre otras. Las pruebas unitarias se centran en verificar el correcto funcionamiento de unidades individuales de código, mientras que las pruebas de integración evalúan la interacción entre varios componentes. Las pruebas de sistema abordan la funcionalidad global del sistema.

JUnit 5:
Es un marco de prueba unitaria para el lenguaje de programación Java. Proporciona anotaciones y clases para escribir y organizar pruebas unitarias de manera efectiva. Es una herramienta esencial para el desarrollo en Java, facilitando la creación y ejecución de tests de manera efectiva.
JUnit 5 es la versión más reciente de este marco y trae consigo varias mejoras con respecto a versiones anteriores.

***
### Test Realizados en el proyecto 
![Test Realizados](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/3b134ed3-f0c1-4c4d-9244-ae876a08c555)

***
#### Test calcularSubTotal
Ejemplo de uno de los test realizados que comprueba que el método calcularSubtotal(); realice el calculo correctamente

![Test Subtotal](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/c6514ca9-37d4-41f7-a95e-3616c2e68dc2)

***
### Explicación de algunos de los test realizados

Test de Cantidad Vacío y Límite: Este test verifica la integridad del campo al asegurarse de que no esté vacío y que no supere el límite establecido de 300 caracteres.

Test de Total sin Impuesto:
Este test compara el valor total sin impuesto con la suma de los subtotales pertenecientes a la orden. Ambos valores deberían ser idénticos como parte de la verificación de la coherencia de los cálculos.

Test Técnico:
El test técnico se encarga de validar la entrada de datos en un campo específico, asegurándose de que no contenga números y que no esté vacío. La integridad del campo se evalúa en función de estas condiciones, garantizando la calidad y consistencia de la información ingresada. Además, se testea si un objeto Técnico realmente se almacena en la base de datos o no.


***
# **Test realizados para la materia Testing 2024**

Se añaden a los test realizados anteriormente, las pruebas unitarias y de integración formuladas y llevadas a cabo en la materia Testing de Software 2024

## **Pruebas unitarias**

Las pruebas unitarias son una parte fundamental del desarrollo de software para garantizar la calidad, eficiencia y estabilidad del código. Son un bloque de código que verifica la precisión de un bloque más pequeño y aislado de código de aplicación, normalmente una función o un método. La prueba unitaria está diseñada para verificar que el bloque de código se ejecuta según lo esperado, de acuerdo con la lógica teórica del desarrollador. La prueba unitaria sólo interactúa con el bloque de código a través de entradas y salidas (verdaderas o falsas) capturadas afirmadas. 

***
**Prueba 1: Agregar una nueva marca**

Se va a ingresar el sistema mediante un nombre y usuario, luego se redireccionará a la url /marca donde se podrá observar que no hay marcas agregadas. Luego se pulsará el botón de agregar y se procederá con la lógica. 
La primera vez se añadirá la marca “Ford”, después se añadirá la marca “Chevrolet”, y por último se intentará añadir de vuelta la marca “Ford”, y de esta manera visualizar que no se haya duplicado.

Video donde se muestra el funcionamiento del test: https://youtu.be/mPbh2EWrVnw
***
**Prueba 2: Inicio de sesión fallido e inicio exitoso**

En esta prueba se visualiza como el test intenta loguearse con un usuario y contraseña incorrectos. Luego se redirecciona a la url “/login?error” que es la que muestra el mensaje de error por usuario y/o contraseña incorrecta.
Luego, el test procede a ingresar un usuario y una contraseña existentes en la base de datos, pudiendo así ingresar a la página principal.
Con estos dos test exitosos podemos observar un caso en donde falla el inicio de sesión por algún dato incorrecto, y otro donde ocurre un flujo normal y el inicio de sesión es exitoso.

Video donde se muestra el funcionamiento del test: https://youtu.be/9Ghp-RBZcPE
***
## **Pruebas unitarias para el backend**

Son un tipo de prueba que consiste en probar la base de datos de una aplicación para asegurar que no se encuentren problemas de corrupción, pérdida de datos, etc.

Estas pruebas se centran específicamente en el modo en que una aplicación almacena la información y el modo en que ésta respalda la funcionalidad del software, buscando cualquier problema que sea invisible para un usuario pero que pueda afectar a su experiencia.
***
**Test Marca**

Se realizó un test en la clase Marca, que consiste en agregar una nueva marca junto a sus atributos. Se utilizó la dependencia mockito para llevarlo a cabo. 

Mockito es un framework de código abierto para crear pruebas unitarias en Java.​ El framework permite la creación de objetos dobles de prueba (objetos simulados) en pruebas de unidad automatizada para el desarrollo guiado por pruebas (TDD) o desarrollo dirigido por el comportamiento (BDD).

Por ejemplo, para nuestro test se simuló un servicio y un repositorio de la clase Marca las cuales fueron identificadas con las notaciones @Mock e @InjectMock junto a un método llamado SetUp (al cual también se le agrega una notación @BeforeEach), el cual nos ayuda a inicializar los mocks antes de ejecutar el test.

![image](https://github.com/user-attachments/assets/aa1ac31a-735b-45b6-b495-64523044587b)
![image](https://github.com/user-attachments/assets/0215ddf3-390a-43cf-8ae1-14be0a488952)

***
## **Pruebas de Integración**

¿Qué son?
Las pruebas de integración verifican la conexión entre dos o más módulos y también pueden, en algunos casos, cubrir toda la aplicación. Se realiza después de las pruebas de unidad y sistema en el proceso de prueba de software de extremo a extremo.
Una prueba de integración en Spring Boot verifica que los diferentes componentes de la aplicación funcionan bien en conjunto, incluyendo conexiones a bases de datos, servicios externos, y la configuración de Spring. A diferencia de las pruebas unitarias, que prueban componentes individuales de forma aislada, las pruebas de integración aseguran que todo funcione correctamente cuando se integran los diferentes módulos.

Capturas de algunos de los test de integración realizados:

![image](https://github.com/user-attachments/assets/5210bd1b-5284-4234-af4d-044aa8b21649)
![image](https://github.com/user-attachments/assets/83073298-f5bf-4de8-98ef-d4cfab544d4c)
![image](https://github.com/user-attachments/assets/f9b6414b-9019-4e71-b143-2795be26ca5f)
![image](https://github.com/user-attachments/assets/dee432e6-2dbe-4c92-8637-4d7ffe6985ca)
![image](https://github.com/user-attachments/assets/f4bd9592-6736-4db0-b628-7be26098cc7b)


