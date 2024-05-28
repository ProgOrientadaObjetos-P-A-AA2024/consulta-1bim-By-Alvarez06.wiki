## Las clases en Python

En Python, las clases sirven como herramientas para agrupar datos y funcionalidades relacionadas. Al crear una clase, se define un nuevo tipo de objeto, permitiendo la creación de múltiples instancias con las mismas características. Cada instancia de clase posee atributos que almacenan su estado y métodos que le permiten modificarlo.

A diferencia de otros lenguajes, Python introduce el mecanismo de clases con un enfoque minimalista en cuanto a sintaxis y semántica. Este enfoque se inspira en lenguajes como C++ y Modula-3. Las clases en Python incorporan las características fundamentales de la Programación Orientada a Objetos (POO):

* Herencia de clases: Permite que una clase derive de una o varias clases base, heredando sus atributos y métodos. Las clases derivadas pueden redefinir métodos de las clases base, aportando mayor flexibilidad.
* Polimorfismo: Un método con el mismo nombre en diferentes clases puede tener implementaciones distintas, permitiendo que objetos de distintas clases respondan al mismo mensaje de manera diferente.
* Encapsulación: Los datos y métodos de una clase se encuentran agrupados y encapsulados, controlando el acceso a ellos desde el exterior.
Las instancias de clase pueden almacenar una cantidad arbitraria de datos de cualquier tipo. Similar a los módulos, las clases participan del dinamismo de Python: se crean y modifican en tiempo de ejecución.

En comparación con Java, las clases en Python poseen algunas diferencias clave:

**Tipado:**
Python: Tipado dinámico: el tipo de dato de una variable se determina en tiempo de ejecución.
Java: Tipado estático: el tipo de dato de una variable se declara explícitamente y debe ser consistente a lo largo del programa.

**Sintaxis:**
Python: Sintaxis más simple y concisa, utiliza sangrías para definir bloques de código.
Java: Sintaxis más verborreica y compleja, requiere palabras clave y símbolos específicos.

**Compilación e interpretación:**
Python: Lenguaje interpretado: el código se ejecuta línea por línea sin necesidad de compilación previa.
Java: Lenguaje compilado: el código se convierte en bytecode antes de su ejecución, lo que generalmente mejora el rendimiento.

**Herencia:**
Python: Herencia múltiple: una clase puede heredar de varias clases base.
Java: Herencia simple: una clase solo puede heredar de una única clase base.

**Modificación de clases:**
Python: Las clases pueden modificarse dinámicamente en tiempo de ejecución.
Java: Las clases no pueden modificarse una vez compiladas.

# Implementación de Clases en Python

Para declarar una clase en Python, se utiliza la palabra reservada **"class"** seguida del nombre de dicha clase. A continuación, te mostramos un ejemplo básico de declaración de una clase en Python:
![cls1](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/13e7d005-6e5e-4321-bb9d-26fa5f9db9da)

En este ejemplo, hemos creado una clase llamada **"Persona"** la cual se procede a definir un **constructor** (el cual se usa la sintaxis __init__) con dos atributos (**"nombre"** y **"edad"**). Seguido de esto, como se puede observar para definir métodos dentro de la clase se utliza el prefijo reservado **"def"** el cual nos indica que se va a crear un método (como en el caso igual del constructor) y se crea un método llamado **"saludar"** que imprime un saludo personalizado. Luego creamos dos objetos de la clase Persona, «persona1» y «persona2«, y llamamos al método «saludar» en cada objeto.

## Herencias de Clase

La herencia de clases es un pilar fundamental de la programación orientada a objetos. Permite aprovechar las características de una clase existente ("clase base" o "superclase") para crear una nueva clase ("clase derivada" o "subclase") que las herede y las amplíe como en el ejemplo a continuación.
![cls7](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-By-Alvarez06/assets/113805826/088f4222-bd92-4a1a-a5cf-48ae71806325)

En este ejemplo, observamos la creación de una clase "Estudiante" que hereda de la clase "Persona". La clase "Estudiante" no solo posee los atributos y métodos de la clase "Persona", sino que también incluye un atributo adicional llamado "curso" y un método adicional llamado "presentarse".

Para inicializar una instancia de la clase "Estudiante", se utiliza la función **"super()"**. Esta función permite llamar al método **"init"** de la clase base ("Persona"), garantizando que se inicialicen correctamente los atributos heredados. De este modo, la clase "Estudiante" aprovecha las funcionalidades de la clase "Persona" y las complementa con sus propias características específicas.

En resumen, la herencia de clases permite reutilizar código y crear jerarquías de clases que reflejan relaciones entre objetos del mundo real. La clase "Estudiante" es un ejemplo claro de cómo se puede extender una clase base ("Persona") para crear una clase más especializada ("Estudiante") con atributos y métodos específicos de su dominio.