En esta sección se definen las reglas esenciales de desarrollo para el proyecto Kibo, con el objetivo de mantener un código limpio, organizado y escalable. Estas reglas se basan en buenas prácticas y en los principios SOLID, especialmente en la responsabilidad única, bajo acoplamiento y alta cohesión

## 1. Reglas para Vistas (views.py)

* Toda vista debe tener una única responsabilidad (SRP - Single Responsibility Principle).
* Las vistas deben encargarse únicamente de la lógica de negocio y la conexión entre modelos y templates.
* No se debe incluir lógica compleja en las vistas; en caso necesario, delegarla a funciones auxiliares o servicios.
* Toda vista que renderice HTML debe utilizar un template.
* Se recomienda el uso de Class-Based Views para mantener estructura y reutilización.
* Las vistas deben manejar correctamente errores y validaciones.

## 2. Reglas para Modelos (models.py)

* Cada modelo debe representar una entidad del dominio (SRP).
* Los modelos deben contener la lógica relacionada con los datos (ej: cálculos como subtotales o validaciones simples).
* No se debe incluir lógica de presentación en los modelos.
* Las relaciones entre modelos deben estar claramente definidas (ForeignKey, ManyToMany, etc.).
* Los nombres de los campos deben ser claros y representativos.
* Se debe evitar duplicación de datos innecesaria.

## 3. Reglas para Templates (HTML)

* Todos los templates deben ser archivos HTML.
* Todas las vistas que rendericen interfaz deben extender de un template base (base.html) (DRY).
* No se debe incluir lógica de negocio en los templates.
* Los templates deben enfocarse únicamente en la presentación de la información.
* Se debe mantener consistencia en el diseño y estructura.

## 4. Reglas para Rutas (urls.py)

* Toda ruta debe estar asociada a una vista.
* Las rutas deben tener nombres claros y descriptivos.
* Se debe utilizar el sistema de name en las rutas para facilitar redirecciones.
* Las rutas deben estar organizadas por módulos o aplicaciones.
* No se debe incluir lógica dentro de los archivos de rutas.

## 5. Reglas para Formularios (forms.py)

* Los formularios deben encargarse de la validación de datos de entrada.
* Se debe utilizar Django Forms o ModelForms.
* No se debe duplicar lógica que ya exista en los modelos.
* Validaciones complejas deben centralizarse para evitar inconsistencias.

## 6. Reglas Generales (Arquitectura y SOLID)

* Se debe respetar la separación de responsabilidades (MVT).
* Se debe evitar el acoplamiento fuerte entre componentes (DIP - Dependency Inversion Principle).
* El código debe ser reutilizable y modular (OCP - Open/Closed Principle).
* Se debe evitar duplicación de código (DRY).
* Los nombres de variables, funciones y clases deben ser claros y descriptivos.
* Todo cambio en el código debe seguir estas reglas antes de ser integrado.