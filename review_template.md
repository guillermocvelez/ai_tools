# Checklist de Revisión

> Este documento es el par operativo del Technical Brief.
> Cada punto de revisión corresponde a una decisión tomada allí.
> Si algo no estaba en el brief, no debería estar en el código.

---

## 1. Alucinaciones de librerías

### Pregunta clave

¿Ese import realmente existe en la versión definida en el brief?

Los LLMs generan código sintácticamente correcto que puede referenciar
librerías inexistentes, versiones descontinuadas, o métodos que nunca existieron.
El código compila, los tests pasan, y el bug aparece en producción.
Esta es la categoría de error más silenciosa que existe en código generado por IA.

**Verificar:**

- Que cada librería importada esté listada como dependencia aprobada en el brief (sección **Constraints**)
- Que cada función o método exista en la documentación oficial de esa versión específica
- Que el paquete esté publicado y activo en el registry correspondiente (npm, PyPI, etc.)
- Que la API usada no corresponda a una versión mayor diferente a la definida en el brief (sección **Lenguaje / Stack**)

### Checklist

- [ ] Todos los imports existen y están aprobados en el brief
- [ ] Las funciones y métodos usados están documentados en la versión correcta
- [ ] Ninguna librería fue agregada sin estar en los constraints

---

## 2. Lógica de negocio sutil

### Pregunta clave

¿La lógica produce los resultados correctos en todos los casos, no solo en el happy path?

Los LLMs optimizan para que el código se vea correcto, no para que sea correcto.
Los errores de lógica de negocio rara vez lanzan excepciones — simplemente
producen resultados incorrectos que llegan a producción sin ruido.
Comparar la implementación contra el contrato definido en el brief (sección **Input esperado**) es la única forma de detectarlos.

**Errores comunes generados por IA:**

- Cálculos que funcionan con datos de prueba pero fallan con valores reales (decimales, negativos, cero)
- Redondeos aplicados en el lugar equivocado del flujo
- Fechas tratadas como strings, o sin manejo de zona horaria
- Uso de `float` para representar dinero — en sistemas clínicos o financieros, esto es inaceptable
- Condiciones de borde ignoradas: ¿qué pasa si el array está vacío? ¿si el valor es null? ¿si el rango es inválido?

### Checklist

- [ ] Los cálculos fueron verificados manualmente con valores reales, no solo con fixtures ideales
- [ ] El manejo de fechas es consistente en todo el flujo (zona horaria, formato, parsing)
- [ ] No se usa `float` para representar dinero u otros valores de precisión crítica
- [ ] Los edge cases del brief están cubiertos con tests explícitos

---

## 3. Seguridad

### Pregunta clave

¿El código introduce riesgos de seguridad que no existían antes?

Un LLM no tiene incentivo para escribir código seguro — tiene incentivo para
escribir código que resuelva el problema descrito. La seguridad es una restricción
implícita que debe hacerse explícita. Si no está en el brief, probablemente no está en el código.

**Revisar:**

- Que todos los inputs externos estén validados antes de ser procesados,
  especialmente los definidos en el contrato de entrada del brief (sección **Input esperado**)
- Que no exista riesgo de inyección: SQL, comandos de sistema, templates, expresiones regulares
- Que no haya credenciales, tokens o variables de entorno hardcodeadas en el código
- Que los datos sensibles (clínicos, personales, financieros) no se expongan en logs,
  respuestas de error, o estructuras intermedias innecesarias

### Checklist

- [ ] Todos los inputs del contrato definido en el brief están validados
- [ ] No existe riesgo de inyección en ninguna capa
- [ ] No hay credenciales ni secretos en el código fuente
- [ ] Los datos sensibles no se filtran en logs ni en respuestas de error

---

## 4. Context window

### Pregunta clave

¿El código implementa lo que el brief especificó, o lo que el LLM interpretó?

Cuando el contexto del brief es extenso, los LLMs tienden a priorizar
las instrucciones más recientes e ignorar las iniciales. Los constraints,
los patrones arquitectónicos y la Definition of Done son los primeros en perderse.
Esta sección es la verificación de trazabilidad: cada decisión del código
debe poder rastrearse hasta una decisión del brief.

### Checklist

- [ ] La arquitectura implementada corresponde a los patrones definidos en el brief (sección **Arquitectura**)
- [ ] Se respetan todos los constraints sin excepciones no documentadas
- [ ] No se agregaron dependencias fuera de las aprobadas
- [ ] El output del código corresponde al contrato de salida del brief (sección **Input esperado**)
- [ ] Se cumplen todos los criterios de la Definition of Done

---

## 5. Punto personalizado del proyecto

Este punto se define por equipo y se actualiza con cada proyecto.
Captura los riesgos específicos del stack, la arquitectura o el dominio
que no están cubiertos por los puntos anteriores.
Si en la retrospectiva de un sprint apareció un bug recurrente, este es su lugar.

**Ejemplos comunes:**

- Cobertura de tests sobre el código nuevo, no solo sobre el existente
- Que los logs no expongan datos sensibles del dominio clínico
- Que el rendimiento de las queries esté dentro de los parámetros aceptados
- Que las métricas y observabilidad estén instrumentadas antes del merge
- Que el código sea compatible con la versión del stack definida en el brief

### Checklist

- [ ] Tests cubren el código nuevo con casos reales, no solo ideales
- [ ] Logs no exponen datos sensibles
- [ ] Performance es aceptable bajo condiciones reales de carga
- [ ] Métricas y observabilidad funcionan correctamente

---

## Resultado del Review

- [ ] El código pasa los 5 puntos del protocolo
- [ ] Las correcciones necesarias fueron aplicadas y re-verificadas
- [ ] El código está listo para commit

**Reviewer:** ____________________  
**Fecha:** ____________________  
**Brief de referencia:** ____________________

---

## Uso dentro del repositorio

**Estructura recomendada:**
```
herramientas-ia/
│
├─ 01-planning/
│   ├─ plantilla-brief-ia.md
│   └─ protocolo-review-ia.md
│
└─ reflexion-semana-1.md
```