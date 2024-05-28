Para hablar sobre listas y tuplas en Pyhton, es ideal primero iniciar con una conceptualización.
# ¿Qué son Listas y Tuplas?

## Conceptualización y usabilidad

En el ámbito de la programación orientada a objetos en Python, las listas y las tuplas se erigen como estructuras de datos fundamentales para el almacenamiento y organización de información. Si bien ambas comparten la característica de ser **estructuras de datos lineales ordenadas**, se distinguen por sus propiedades de mutabilidad y funcionalidad.

Las **listas** se caracterizan por su naturaleza **mutable**, lo que permite la modificación de sus elementos después de su creación. Esta mutabilidad las convierte en herramientas ideales para el manejo de datos dinámicos que requieren actualizaciones constantes. Su estructura flexible permite almacenar elementos duplicados y realizar operaciones como **agregar, eliminar, modificar e insertar elementos.** Las listas son ampliamente utilizadas en escenarios como listas de compras, listas de tareas, colecciones de objetos y procesamiento de datos que implica modificaciones.

Por otro lado, las **tuplas** se distinguen por su **inmutabilidad**, lo que significa que sus elementos no pueden ser alterados una vez creadas. Esta característica las convierte en **estructuras seguras y confiables** para el almacenamiento de datos estáticos que no requieren modificaciones. Su inmutabilidad las hace ideales para usar como claves de diccionarios, valores constantes o parámetros de funciones. Las tuplas garantizan la integridad de los datos y evitan cambios accidentales que podrían afectar el funcionamiento del programa.

En resumen, la elección entre listas y tuplas en Python depende de las características específicas del problema que se esté abordando y de las necesidades de manejo de datos. La comprensión de las diferencias y ventajas de cada estructura permite tomar decisiones informadas y optimizar el código. Las listas son ideales para datos dinámicos que requieren actualizaciones, mientras que las tuplas son ideales para datos estáticos que no requieren modificaciones. La elección adecuada entre ambas estructuras contribuye a la creación de programas robustos, eficientes y seguros

## Listas y como usarlas

En Python, una lista es un tipo de datos que permite almacenar varios elementos en una misma variable, de manera ordenada.

Cada elemento se separa por una coma y se coloca entre corchetes []. La lista puede contener elementos de diferentes tipos de datos como enteros, flotantes, cadenas de caracteres, entre otros.
![listas-python](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/617504ca-bd0a-4103-932b-a994ad6c4b44)

Una lista en Python es un objeto mutable, lo que significa que se puede modificar después de su creación.

Las listas tienen una serie de métodos útiles que se pueden utilizar para agregar, eliminar o modificar elementos en la lista.

### Acceder a elementos de una lista

Para acceder a elementos específicos de una lista en Python, se utilizan los índices. Los índices en Python comienzan en 0 y se incrementan en 1 para cada elemento siguiente en la lista.
<img width="569" alt="acceder-primer-elemento-lista" src="https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/b2d77265-1f5f-4955-838d-158709c24ff6">

También se puede acceder a los elementos en orden inverso mediante índices negativos, donde -1 se refiere al último elemento de la lista, -2 al penúltimo y así sucesivamente.
![accerder-ultimo-elemento-lista](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/9d4abb58-b36d-4dfe-b746-43a3b2bce2e2)

### Modificar elementos en una lista

Como se mencionó, las listas nos brindan la facilidad de ser mutables, es decir, poder cambiar el contenido después de su creación.

![modificando-elemento-lista](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/a045a593-c77c-4a64-befc-61c1acebe57c)

**Agregando elementos a una lista**
Para agregar elementos a una lista, se utilizan métodos específicos, como append() y extend().

El método append() agrega un elemento al final de la lista.
![python-append](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/450c17c8-094b-4174-8183-340f5e7fa6d0)

El método extend() agrega varios elementos al final de la lista.
![python-extend](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/5e55f6e9-0760-4895-bacb-659dae87a555)

## Tuplas y como usarlas

En Python, una tupla es similar a una lista en el sentido de que también puede almacenar varios elementos en una misma variable, de manera ordenada. Sin embargo, a diferencia de las listas, las tuplas son inmutables, lo que significa que no se pueden modificar después de su creación.
Las tuplas se definen utilizando paréntesis () y cada elemento se separa por una coma.

![tupla](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/7d3e5f76-44a7-4b9c-8798-030ed058226b)

### Accediendo a elementos de una tupla

Para acceder a un elemento en una tupla, primero debemos identificar la posición del elemento en la tupla. El índice de un elemento en una tupla comienza en cero, lo que significa que el primer elemento tiene un índice de cero, el segundo elemento tiene un índice de uno, y así sucesivamente.
Para acceder a la posición del primer elemento seria lo siguiente:
![acceder-primer-elemento-tupla](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/22faf812-c654-4657-a614-ef31d4b7bc3f)

## Ventajas y desventajas entre listas y tuplas en Python

### Listas:

**Ventajas:**

Mutabilidad: Las listas pueden modificarse después de su creación, lo que las hace ideales para almacenar y manipular datos dinámicos.

Versatilidad: Las listas soportan una amplia gama de operaciones, como agregar, eliminar, modificar e insertar elementos.

Almacenamiento de elementos duplicados: Las listas permiten almacenar elementos duplicados, lo que puede ser útil en algunos casos.

**Desventajas:**

Consumo de memoria: Las listas pueden consumir más memoria que las tuplas, ya que su estructura mutable requiere información adicional para administrar los cambios.

Complejidad: La mutabilidad de las listas puede aumentar la complejidad del código, ya que requiere considerar posibles modificaciones en los datos almacenados.

### Tuplas:

**Ventajas:**

Inmutabilidad: Las tuplas no pueden modificarse después de su creación, lo que las hace ideales para almacenar datos estáticos que no requieren cambios.

Seguridad: La inmutabilidad de las tuplas garantiza la integridad de los datos y evita modificaciones accidentales que podrían afectar el funcionamiento del programa.

Eficiencia: Las tuplas son más eficientes en términos de consumo de memoria y rendimiento, ya que su estructura inmutable no requiere información adicional para administrar cambios.

**Desventajas:**

Rigidez: La inmutabilidad de las tuplas las hace menos flexibles para el manejo de datos dinámicos que requieren actualizaciones constantes.

Limitaciones de operaciones: Las tuplas solo permiten operaciones de lectura y acceso a sus elementos, no admiten modificaciones directas.
