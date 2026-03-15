# Technical Brief

---

## 1. Título

El nombre debe describir **qué hace el componente**, no cómo está implementado.
Usa sustantivos concretos. Evita verbos genéricos como "gestionar" o "manejar".
Si no puedes nombrarlo en menos de 6 palabras con claridad total, el alcance es demasiado amplio.

✅ `Servicio Desacoplado de Cálculo de Impuestos`
❌ `Módulo de Lógica Fiscal`

---

## 2. Contexto

Describe el problema actual y por qué se necesita esta solución.

Incluye:

- **Cómo funciona el sistema actualmente**: describe el comportamiento observable, no la intención original. Lo que hace, no lo que debería hacer.
- **Qué problema existe**: nombra el tipo de problema con precisión — acoplamiento, deuda técnica, escalabilidad, duplicación de lógica, ausencia de contratos claros entre módulos. Un problema mal nombrado produce una solución desviada.
- **Qué se busca lograr**: define el estado final del sistema, no el proceso para llegar. El resultado debe ser verificable: si no puedes escribir un test que lo confirme, la descripción es demasiado vaga.

Estructura sugerida:

> El sistema actual [comportamiento concreto].
> Esto genera problemas como [consecuencia técnica específica].
> El objetivo de esta tarea es [resultado esperado] para mejorar [atributo del sistema: mantenibilidad, rendimiento, testabilidad, etc.].

---

## 3. Requerimientos técnicos

### Lenguaje / Stack

Define el entorno de ejecución con precisión. Las versiones importan: una diferencia de minor version puede cambiar el comportamiento de una dependencia crítica.

- Lenguaje:
- Versión mínima:
- Framework:

Ejemplo:

- Python 3.9+
- FastAPI
- PostgreSQL

### Arquitectura

Lista los patrones que **deben** aplicarse. Esto no es sugerencia, es restricción de diseño.
Cada patrón listado implica una decisión tomada: no repitas esta discusión durante la implementación.
Si un patrón es opcional o situacional, indícalo explícitamente.



Ejemplo:

- Clean Architecture — separación estricta entre dominio, aplicación e infraestructura
- Strategy Pattern — para lógica intercambiable sin modificar el núcleo
- Dependency Injection — toda dependencia externa se recibe, no se instancia internamente
- Stateless service — sin estado compartido entre llamadas; toda la información necesaria llega en el input
- mas patrones en https://github.com/guillermocvelez/patrones-diseno-ts

#### Arquitectura FrontEnd

Si la aplicación maneja estado en el cliente especificar que componentes deben tener estado propio y que componentes deben tener estado global(Pinia etc).

#### Arquitectura Backend

Si es un proyecto nuevo y si vamos a usar arquitectura limpia, colocarla como una skill del agente, o un archivo arquitectura.md para no repetir esta indicación por cada brief

### Input esperado

Define el contrato de entrada con tipos exactos. Cada campo debe tener nombre, tipo y una descripción de su propósito.
Los campos opcionales deben documentar **por qué** son opcionales, no solo que lo son.
Sin esta especificación, el LLM infiere — y la inferencia produce bugs.

```
InputObject
- field_1: type      // descripción del campo y su rol en la lógica
- field_2: type      // unidades si aplica (ej: monto en USD, tiempo en segundos)
- field_3?: type     // opcional — condición bajo la cual puede omitirse
```

---

## 4. Constraints

Estas son las tolerancias del sistema. Definen los límites que no deben cruzarse,
equivalente a las cotas en un plano de ingeniería: no son recomendaciones, son condiciones de diseño.

- No usar librerías externas salvo las aprobadas por el equipo.
- Implementar tipado en todo el código — sin excepciones, incluyendo funciones privadas.
- No inferir tipos, siempre preguntar por el tipo de una petición http y el retorno de la función
- Seguir principios SOLID: cada módulo tiene una sola razón para cambiar, las dependencias apuntan hacia el dominio, no hacia la infraestructura.
- Separar claramente el dominio, estrategias y servicios principales — ninguna capa debe conocer los detalles internos de otra.
- Sin efectos secundarios en funciones puras; si una función modifica estado externo, debe estar explícitamente documentada como impura.
- El módulo debe poder ejecutarse y testearse de forma completamente aislada.

---

## 5. Definition of done

El trabajo se considera terminado cuando **todas** estas condiciones son verificables de forma objetiva.
No es una lista de intenciones — es un contrato. Si una condición no puede comprobarse con una herramienta o un test, no cuenta.

- El código pasa linters y convenciones de estilo adoptadas por el equipo (ej: `flake8`, `black`, `eslint`) sin warnings.
- La cobertura de tests unitarios es al menos 90% — incluyendo caminos de error, no solo el happy path.
- Cada caso de error documentado en los requerimientos tiene un test explícito que lo reproduce.
- Ningún módulo importa componentes fuera de su capa correspondiente.
- Existe al menos un test de integración con datos reales o fixtures representativos del entorno de producción.
- El PR incluye descripción del cambio y evidencia de prueba manual o automatizada.