## Programación Estructurada

- Utiliza comentarios para agregar claridad al código sobre el propósito que cumple.
- Mantiene el código legible usando convenciones de estilo: indentación, nombres, espaciado, *case*.
- Utiliza funciones y/o procedimientos para mantener el código reutilizable, y legible.
- Las funciones y los procedimientos deben tener un único propósito y poseer nombres descriptivos.
- Evita el uso de variables globales, favorece el uso de parámetros.
- Evita la duplicación del código.
- Aplica modularización siempre que se pueda.
- Separa la lógica de presentación de la lógica de negocio.
- Validá entradas: nunca asumas que los datos son correctos.
- Usá `break` y `continue` con moderación, sólo si mejora la claridad.
- No anides más de 2–3 niveles: si hay muchos `if` dentro de `for`, considerá refactorizar.
## Programación Orientada a Objetos

- Debes asegurarte que todos los bloques de código que hagan uso de OOP tengan nombres significativos y acorde a la tarea que realizan. Todos los métodos deben seguir la convención de nomenclatura orientada a acciones y las declaraciones de clases deben referir a conceptos o entidades.
- El diseño de nuestro código debe asegurar que una clase sea responsable sólo de una tarea en particular, por lo que si existe una clase que realiza más de una tarea, debe dividirse.
- Escribe métodos que usen la mínima cantidad de argumentos posible.
- Evita el comportamiento global y no determinista. En el mismo sentido, intenta reducir el uso de métodos estáticos.
- Aplica modularización. Cada clase debe ir en su propio archivo.
- ⭐ Intenta reducir las sentencias condicionales tanto como sea posible. Intenta reemplazarlas por interfaces y/o clases abstractas e implementar la lógica condicional en diferentes métodos que pueden ser reutilizados.
- Oculta los detalles internos y exponé sólo lo necesario mediante métodos públicos.
- Modela los objetos con atributos y comportamientos relevantes.
- Reutiliza código compartido entre clases relacionadas.
- Permite que objetos de distintas clases respondan a los mismos mensajes de forma diferente.
- Usá la sobrecarga y la sobreescritura para mejorar legibilidad, no para confundir.
- Documentá clases y métodos: propósito, parámetros, retorno, excepciones.
## Programación Funcional

- Tus funciones deben ser puras, y cuando no puedas hacerlas puras, recuerda mantener el equilibrio 70/30: *70% de tus funciones deben ser puras*.
- Evita el uso de bucles.
- Usá **Funciones de Orden Superior** cuando sea posible.
- Aprovecha los conceptos de composición de funciones.

## Programación Lógica

- Respeta las reglas de establecimiento de predicados: un predicado, una idea.
- Usá nombres significativos.
- Mantené un orden lógico de cláusulas: primero las más restrictivas para mejorar eficiencia.
- Usá recursión bien estructurada y con casos base claros.