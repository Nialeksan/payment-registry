# Historias de Usuario

**Proyecto:** Registro personal de gastos con tarjetas
**Versión:** 1.0
**Última actualización:** 2026-07-20

Cada historia sigue el formato `Como <rol>, quiero <acción>, para <beneficio>` y
declara sus criterios de aceptación en Gherkin (`Dado / Cuando / Entonces`).

La columna **RF** enlaza con `requirements.md`. La columna **Fase** indica en qué
momento del plan de desarrollo se implementa.

---

## Épica 1 — Acceso al sistema

### HU-01 · Registro de usuario

> **Como** persona sin cuenta,
> **quiero** registrarme con mi correo y una contraseña,
> **para** poder guardar mi información de forma privada.

**RF:** RF-01, RF-02 · **Fase:** 1.5

```gherkin
Escenario: Registro exitoso
  Dado que no existe un usuario con el correo "ana@ejemplo.com"
  Cuando me registro con el correo "ana@ejemplo.com" y una contraseña válida
  Entonces el sistema crea mi cuenta
  Y responde con código 201
  Y la respuesta no contiene mi contraseña ni su hash

Escenario: Correo ya registrado
  Dado que ya existe un usuario con el correo "ana@ejemplo.com"
  Cuando intento registrarme con el correo "ana@ejemplo.com"
  Entonces el sistema rechaza el registro
  Y responde con código 409

Escenario: Contraseña demasiado corta
  Cuando intento registrarme con una contraseña de menos de 8 caracteres
  Entonces el sistema rechaza el registro
  Y responde con código 400
  Y la respuesta indica qué campo es inválido
```

---

### HU-02 · Inicio de sesión

> **Como** usuario registrado,
> **quiero** iniciar sesión,
> **para** acceder a mi información.

**RF:** RF-03, RF-04 · **Fase:** 1.5

```gherkin
Escenario: Credenciales correctas
  Dado que tengo una cuenta con el correo "ana@ejemplo.com"
  Cuando inicio sesión con mis credenciales correctas
  Entonces el sistema responde con código 200
  Y establece una cookie de sesión con el atributo HttpOnly

Escenario: Contraseña incorrecta
  Dado que tengo una cuenta con el correo "ana@ejemplo.com"
  Cuando inicio sesión con una contraseña incorrecta
  Entonces el sistema responde con código 401
  Y el mensaje de error no distingue entre correo inexistente y contraseña incorrecta
```

> **Nota de diseño:** el último criterio es deliberado. Un mensaje que diga "ese
> correo no existe" permite enumerar las cuentas registradas.

---

### HU-03 · Cierre de sesión

> **Como** usuario autenticado,
> **quiero** cerrar mi sesión,
> **para** que nadie más pueda usar mi cuenta desde este dispositivo.

**RF:** RF-05 · **Fase:** 1.5

```gherkin
Escenario: Cierre de sesión
  Dado que tengo una sesión activa
  Cuando cierro sesión
  Entonces el sistema invalida mi sesión
  Y una petición posterior a un recurso protegido responde con código 401
```

---

### HU-04 · Consultar mi identidad

> **Como** aplicación cliente,
> **quiero** saber si hay una sesión activa y de quién es,
> **para** mostrar la interfaz correcta sin almacenar credenciales.

**RF:** RF-06 · **Fase:** 1.5

```gherkin
Escenario: Sesión activa
  Dado que tengo una sesión activa
  Cuando consulto mi identidad
  Entonces el sistema responde con código 200 y mi correo electrónico

Escenario: Sin sesión
  Dado que no tengo una sesión activa
  Cuando consulto mi identidad
  Entonces el sistema responde con código 401
```

---

### HU-05 · Aislamiento entre usuarios

> **Como** usuario,
> **quiero** que ningún otro usuario pueda ver ni modificar mis datos,
> **para** confiar en que mi información financiera es privada.

**RF:** RF-07, RF-44 · **RNF:** RNF-04, RNF-05, RNF-06 · **Fase:** 1.5

```gherkin
Escenario: Lectura de un recurso ajeno
  Dado que el usuario "beto" es propietario de la tarjeta 42
  Y que he iniciado sesión como "ana"
  Cuando solicito la tarjeta 42
  Entonces el sistema responde con código 404

Escenario: Modificación de un recurso ajeno
  Dado que el usuario "beto" es propietario de la tarjeta 42
  Y que he iniciado sesión como "ana"
  Cuando intento modificar la tarjeta 42
  Entonces el sistema responde con código 404
  Y la tarjeta 42 permanece sin cambios

Escenario: Suplantación de propietario en el cuerpo de la petición
  Dado que he iniciado sesión como "ana"
  Cuando creo una tarjeta enviando el identificador de "beto" como propietario
  Entonces la tarjeta creada tiene a "ana" como propietario

Escenario: Acceso sin sesión
  Dado que no tengo una sesión activa
  Cuando solicito la lista de tarjetas
  Entonces el sistema responde con código 401
```

> **Nota de diseño:** el primer escenario responde 404 y no 403 a propósito. Un 403
> confirmaría al atacante que la tarjeta 42 existe. Esta historia es la más importante
> del documento; su prueba automatizada es obligatoria (RNF-31).

---

## Épica 2 — Tarjetas

### HU-06 · Consultar el catálogo de bancos

> **Como** usuario autenticado,
> **quiero** elegir mi banco de una lista,
> **para** no escribir su nombre a mano y evitar inconsistencias.

**RF:** RF-10, RF-11, RF-12 · **Fase:** 1

```gherkin
Escenario: Consulta del catálogo
  Dado que tengo una sesión activa
  Cuando solicito la lista de bancos
  Entonces el sistema responde con la lista de bancos precargados

Escenario: El catálogo es de solo lectura
  Dado que tengo una sesión activa
  Cuando intento crear un banco
  Entonces el sistema responde con código 405
```

---

### HU-07 · Registrar una tarjeta

> **Como** usuario,
> **quiero** registrar una tarjeta con un alias que reconozca,
> **para** asociarle mis movimientos.

**RF:** RF-20, RF-21 · **RN:** RN-02, RN-03, RN-09, RN-10 · **Fase:** 1 (sin propietario) / 1.5 (con propietario)

```gherkin
Escenario: Alta de tarjeta de débito
  Cuando registro una tarjeta de tipo "DEBIT" con alias "Nómina", banco "BBVA"
        y últimos cuatro dígitos "4821"
  Entonces el sistema crea la tarjeta
  Y responde con código 201

Escenario: Alta de tarjeta de crédito
  Cuando registro una tarjeta de tipo "CREDIT" con alias "Oro"
        y límite de crédito 50000.00
  Entonces el sistema crea la tarjeta
  Y su crédito disponible es 50000.00

Escenario: Límite de crédito en tarjeta de débito
  Cuando registro una tarjeta de tipo "DEBIT" con un límite de crédito
  Entonces el sistema rechaza la operación
  Y responde con código 400

Escenario: Tarjeta de crédito sin límite
  Cuando registro una tarjeta de tipo "CREDIT" sin límite de crédito
  Entonces el sistema rechaza la operación
  Y responde con código 400

Escenario: Alias duplicado
  Dado que ya tengo una tarjeta con alias "Nómina"
  Cuando registro otra tarjeta con alias "Nómina"
  Entonces el sistema rechaza la operación
  Y responde con código 409

Escenario: No se almacenan datos sensibles
  Cuando registro una tarjeta
  Entonces el sistema no acepta el número completo de la tarjeta
  Y no acepta el código de seguridad
  Y no acepta la fecha de expiración
```

---

### HU-08 · Modificar y desactivar una tarjeta

> **Como** usuario,
> **quiero** corregir el alias o el límite de una tarjeta, y retirarla cuando deje de usarla,
> **para** mantener mi lista al día sin perder mi historial.

**RF:** RF-24, RF-25, RF-26, RF-27, RF-28 · **RN:** RN-07 · **Fase:** 1.5

```gherkin
Escenario: Cambio de alias
  Dado que soy propietario de una tarjeta con alias "Oro"
  Cuando cambio su alias a "Oro BBVA"
  Entonces el sistema actualiza la tarjeta

Escenario: El tipo de tarjeta es inmutable
  Dado que soy propietario de una tarjeta de tipo "DEBIT"
  Cuando intento cambiar su tipo a "CREDIT"
  Entonces el sistema rechaza la operación
  Y responde con código 400

Escenario: Desactivación
  Dado que soy propietario de una tarjeta activa con 12 movimientos
  Cuando desactivo la tarjeta
  Entonces la tarjeta deja de aparecer en mi lista de tarjetas activas
  Y sus 12 movimientos siguen siendo consultables

Escenario: Movimiento sobre tarjeta desactivada
  Dado que soy propietario de una tarjeta desactivada
  Cuando intento registrar un movimiento en esa tarjeta
  Entonces el sistema rechaza la operación
  Y responde con código 400
```

---

## Épica 3 — Categorías

### HU-09 · Gestionar mis categorías

> **Como** usuario,
> **quiero** definir mis propias categorías de gasto,
> **para** clasificar mis movimientos según mis hábitos y no según los de alguien más.

**RF:** RF-30, RF-31, RF-32, RF-33 · **Fase:** 2

```gherkin
Escenario: Alta de categoría
  Cuando creo la categoría "Supermercado"
  Entonces el sistema la crea y responde con código 201

Escenario: Nombre duplicado para el mismo usuario
  Dado que ya tengo una categoría llamada "Supermercado"
  Cuando creo otra categoría llamada "Supermercado"
  Entonces el sistema rechaza la operación
  Y responde con código 409

Escenario: Mismo nombre para usuarios distintos
  Dado que el usuario "beto" tiene una categoría llamada "Supermercado"
  Y que he iniciado sesión como "ana"
  Cuando creo la categoría "Supermercado"
  Entonces el sistema la crea correctamente

Escenario: Eliminación de categoría en uso
  Dado que tengo una categoría "Supermercado" con 5 movimientos asociados
  Cuando intento eliminarla
  Entonces el sistema rechaza la operación
  Y responde con código 409
  Y el mensaje indica que la categoría está en uso
```

---

## Épica 4 — Movimientos

### HU-10 · Registrar un movimiento

> **Como** usuario,
> **quiero** registrar lo que gasté o aboné, con la fecha en que realmente ocurrió,
> **para** que mi historial refleje la realidad aunque lo capture días después.

**RF:** RF-40, RF-41, RF-42, RF-43, RF-44 · **RN:** RN-01, RN-04, RN-05 · **Fase:** 2

```gherkin
Escenario: Registro de un cargo
  Dado que soy propietario de una tarjeta activa
  Cuando registro un cargo de 250.75 con fecha de operación de hace tres días
  Entonces el sistema crea el movimiento
  Y su fecha de operación es la de hace tres días
  Y su fecha de registro es el instante actual

Escenario: Registro de un abono
  Dado que soy propietario de una tarjeta de crédito activa
  Cuando registro un abono de 1000.00
  Entonces el sistema crea el movimiento

Escenario: Monto no positivo
  Cuando registro un movimiento con monto 0
  Entonces el sistema rechaza la operación con código 400

  Cuando registro un movimiento con monto -50.00
  Entonces el sistema rechaza la operación con código 400

Escenario: Fecha de operación futura
  Cuando registro un movimiento con fecha de operación de mañana
  Entonces el sistema rechaza la operación con código 400

Escenario: Precisión decimal
  Cuando registro un cargo de 0.10 y otro de 0.20
  Entonces la suma de mis cargos es exactamente 0.30

Escenario: Tarjeta ajena
  Dado que el usuario "beto" es propietario de la tarjeta 42
  Cuando intento registrar un movimiento en la tarjeta 42
  Entonces el sistema responde con código 404

Escenario: Categoría ajena
  Dado que el usuario "beto" es propietario de la categoría 7
  Cuando intento registrar un movimiento con la categoría 7
  Entonces el sistema responde con código 404
```

> **Nota de diseño:** el escenario de precisión decimal parece trivial y es la razón
> por la que existe RNF-10. Con punto flotante binario, esa prueba falla.

---

### HU-11 · Consultar mi historial

> **Como** usuario,
> **quiero** revisar los movimientos de una tarjeta, filtrando por fecha y categoría,
> **para** encontrar un gasto concreto sin recorrer toda la lista.

**RF:** RF-45, RF-46 · **RNF:** RNF-24 · **Fase:** 3

```gherkin
Escenario: Historial paginado
  Dado que soy propietario de una tarjeta con 45 movimientos
  Cuando solicito la primera página de su historial con tamaño 20
  Entonces el sistema devuelve 20 movimientos
  Y el más reciente por fecha de operación aparece primero
  Y la respuesta indica que hay 45 elementos en total

Escenario: Filtro por rango de fechas
  Dado que soy propietario de una tarjeta con movimientos en enero y febrero
  Cuando solicito su historial del 1 al 31 de enero
  Entonces la respuesta contiene únicamente los movimientos de enero

Escenario: Filtro por categoría
  Cuando solicito mi historial filtrado por la categoría "Supermercado"
  Entonces la respuesta contiene únicamente movimientos de esa categoría
```

---

### HU-12 · Corregir y eliminar movimientos

> **Como** usuario,
> **quiero** corregir un movimiento mal capturado o quitarlo de mis cuentas,
> **para** que mi saldo sea correcto.

**RF:** RF-47, RF-48, RF-49 · **RN:** RN-06 · **Fase:** 2

```gherkin
Escenario: Corrección de monto
  Dado que soy propietario de un movimiento de 250.00
  Cuando cambio su monto a 260.00
  Entonces el sistema actualiza el movimiento
  Y el saldo de la tarjeta refleja el nuevo monto

Escenario: Eliminación lógica
  Dado que soy propietario de un movimiento
  Cuando lo elimino
  Entonces el movimiento deja de aparecer en mi historial
  Y deja de contar para el saldo de la tarjeta
  Y el registro permanece en la base de datos con su fecha de eliminación
```

---

## Épica 5 — Saldos y resúmenes

### HU-13 · Conocer el saldo de una tarjeta

> **Como** usuario,
> **quiero** ver cuánto dinero me queda o cuánto debo en cada tarjeta,
> **para** decidir con cuál pagar.

**RF:** RF-29, RF-50, RF-51, RF-53 · **Fase:** 3

```gherkin
Escenario: Deuda en tarjeta de crédito
  Dado que soy propietario de una tarjeta de crédito con límite 10000.00
  Y que tiene cargos por 3500.00 y abonos por 1000.00
  Cuando consulto la tarjeta
  Entonces su deuda vigente es 2500.00
  Y su crédito disponible es 7500.00

Escenario: Fondos en tarjeta de débito
  Dado que soy propietario de una tarjeta de débito
  Y que tiene abonos por 15000.00 y cargos por 4200.00
  Cuando consulto la tarjeta
  Entonces sus fondos disponibles son 10800.00

Escenario: Los movimientos eliminados no cuentan
  Dado que soy propietario de una tarjeta de crédito con un cargo de 500.00
  Cuando elimino ese cargo
  Entonces la deuda vigente de la tarjeta es 0.00
```

---

### HU-14 · Saber en qué gasto

> **Como** usuario,
> **quiero** ver cuánto gasté por categoría en un periodo,
> **para** entender mis hábitos de consumo.

**RF:** RF-52 · **Fase:** 3

```gherkin
Escenario: Resumen por categoría
  Dado que en enero tengo cargos de 1200.00 en "Supermercado"
        y 800.00 en "Transporte"
  Cuando solicito el resumen por categoría del 1 al 31 de enero
  Entonces la respuesta contiene "Supermercado" con 1200.00
  Y contiene "Transporte" con 800.00

Escenario: Los abonos no son gasto
  Dado que en enero tengo un cargo de 1200.00 y un abono de 500.00
        en la categoría "Supermercado"
  Cuando solicito el resumen por categoría de enero
  Entonces "Supermercado" muestra 1200.00

Escenario: El resumen abarca todas mis tarjetas
  Dado que tengo cargos en "Supermercado" desde dos tarjetas distintas
  Cuando solicito el resumen por categoría
  Entonces el total de "Supermercado" suma los cargos de ambas tarjetas
```

---

## Matriz de cobertura

| Épica | Historias | Fase | Requerimientos cubiertos |
|---|---|---|---|
| 1 · Acceso | HU-01 … HU-05 | 1.5 | RF-01 … RF-07, RF-44 |
| 2 · Tarjetas | HU-06 … HU-08 | 1 / 1.5 | RF-10 … RF-12, RF-20 … RF-28 |
| 3 · Categorías | HU-09 | 2 | RF-30 … RF-33 |
| 4 · Movimientos | HU-10 … HU-12 | 2 / 3 | RF-40 … RF-49 |
| 5 · Saldos | HU-13, HU-14 | 3 | RF-29, RF-50 … RF-53 |

## Orden de implementación sugerido

1. **HU-06, HU-07** — Bancos y tarjetas, sin autenticación. Que el CRUD funcione de punta a punta.
2. **HU-01 … HU-05** — Usuarios, sesión y propiedad. Se añade `owner_id` a las tarjetas mediante migración.
3. **HU-08, HU-09** — Ciclo de vida de tarjetas y categorías.
4. **HU-10, HU-12** — Movimientos. Aquí aparece el dinero.
5. **HU-11, HU-13, HU-14** — Consultas, paginación y agregados.
6. Frontend, siguiendo el mismo orden.

**HU-05 no es negociable ni postergable.** Se implementa junto con la autenticación,
no después, y su prueba automatizada acompaña a cada entidad con propietario que se
añada al sistema.