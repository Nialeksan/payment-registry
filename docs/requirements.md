# Documento de Requerimientos

**Proyecto:** Registro personal de gastos con tarjetas
**Versión:** 1.0
**Estado:** Borrador
**Última actualización:** 2026-07-20

---

## 1. Propósito

Esta es una aplicación web que permite a una persona registrar sus tarjetas bancarias (débito y crédito) y llevar el control de los movimientos realizados con cada una, con el fin de conocer su saldo disponible, su deuda vigente y en qué categorías gasta su dinero.

Cada usuario accede únicamente a su propia información.

## 2. Alcance

### 2.1 Dentro del alcance (v1.0)

- Registro e inicio de sesión de usuarios
- Consulta de un catálogo de bancos predefinido.
- Alta, consulta, modificación y desactivación de tarjetas propias.
- Alta, consulta, modificación y eliminación de categorías propias.
- Registro de movimientos (cargos y abonos) asociados a una tarjeta.
- Cálculo de saldo por tarjeta.
- Resumen de gasto por categoría en un rango de fechas.

### 2.2 Fuera del alcance (v1.0)

Se declaran explícitamente para evitar la expansión no controlada del proyecto.

| Excluido                                             | Motivo                                                    |
| ---------------------------------------------------- | --------------------------------------------------------- |
| Transferencias entre cuentas propias                 | Requiere partida doble; cambia el modelo de los datos.    |
| Meses sin intereses / pagos diferidos                | Requiere generación de movimientos futuros                |
| Estados de cuenta y periodos de corte                | Lógica de fechas de corte de complejidad elevada          |
| Múltiples monedas y tipos de cambio                  | Requiere fuente de tipos de cambio y conversión histórica |
| Presupuestos y alertas de gastos                     | Funcionalidad secundaria; no necesaria para el objetivo   |
| Movimientos recurrentes                              | Requiere planificador de tareas                           |
| Importación de estados de cuenta (CSV)               | Requiere parseo por institución bancaria                  |
| Adjuntar comprobantes o imágenes                     | Requiere almacenamiento de archivos                       |
| Autenticación con proveedores externos (OAuth2)      | No aporta al objetivo del aprendizaje                     |
| Roles y permisos más allá de `ROLE_USER`             | No hay caso de uso                                        |
| Recuperación de contraseña y verificación por correo | Requiere servicio de correo                               |
| Segundo factor de autenticación                      | No hay caso de uso                                        |

Las ideas fuera de alcance que me resulten atractivas se registrarán en `IDEAS.md`.

## 3. Glosario

Los términos aquí definidos se usan con este significado exacto en el código, en la base de datos y en la interfaz.

| Término                | Definición                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Usuario**            | Persona autenticada. Propietaria de tarjetas, categorías, movimientos.                                                                      |
| **Banco**              | Institución financiera emisora. Catálogo compartido, no editable por el usuario.                                                            |
| **Tarjeta**            | Medio de pago emitido por un banco. De tipo `DEBIT` o `CREDIT`.                                                                             |
| **Movimiento**         | Evento monetario asociado a una tarjeta. De tipo `CHARGE` o `PAYMENT`.                                                                      |
| **Cargo (`CHARGE`)**   | Movimiento que reduce los fondos de una tarjeta de débito o aumenta la deuda de una de crédito.                                             |
| **Abono (`PAYMENT`)**  | Movimiento que aumenta los fondos de una tarjeta de débito o reduce la deuda de una de crédito.                                             |
| **Saldo**              | Resultado agregado de los movimientos de una tarjeta. En débito representa **fondos disponibles**; en crédito representa **deuda vigente**. |
| **Categoría**          | Etiqueta definida por el usuario para clasificar movimientos.                                                                               |
| **Propietario**        | Usuario al que pertenece un registro. Determinado por la sesión, nunca por la petición.                                                     |
| **Fecha de operación** | Fecha en que ocurrió el movimiento en el mundo real.                                                                                        |
| **Fecha de registro**  | Instante en que el movimiento fue capturado en el sistema.                                                                                  |

## 4. Actores

| Actor               | Descripción                                                           |
| ------------------- | --------------------------------------------------------------------- |
| Usuario anónimo     | Puede registrarse e iniciar sesión. Sin acceso a ningún otro recurso. |
| Usuario autenticado | Accede exclusivamente a los recursos de los que es propietario.       |

## 5. Requerimientos funcionales

### 5.1 Autenticación y sesión

| ID    | Requerimiento                                                                            |
| ----- | ---------------------------------------------------------------------------------------- |
| RF-01 | El sistema permite a un usuario anónimo registrarse con correo electrónico y contraseña. |
| RF-02 | El sistema rechaza el registro si el correo electrónico ya está en uso.                  |
| RF-03 | El sistema permite a un usuario registrado iniciar sesión con sus credenciales.          |
| RF-04 | El sistema establece una sesión al iniciar sesión correctamente.                         |
| RF-05 | El sistema permite al usuario autenticado cerrar su sesión, invalidándola.               |
| RF-06 | El sistema permite consultar la identidad del usuario de la sesión actual.               |
| RF-07 | El sistema deniega el acceso a cualquier recurso protegido a un usuario anónimo.         |

### 5.2 Bancos

| ID    | Requerimiento                                                               |
| ----- | --------------------------------------------------------------------------- |
| RF-10 | El sistema provee un catálogo de bancos precargado.                         |
| RF-11 | El sistema permite al usuario autenticado consultar la lista de bancos.     |
| RF-12 | El sistema no permite a ningún usuario crear, modificar ni eliminar bancos. |

### 5.3 Tarjetas

| ID    | Requerimiento                                                                                                      |
| ----- | ------------------------------------------------------------------------------------------------------------------ |
| RF-20 | El sistema permite al usuario registrar una tarjeta indicando banco, alias, tipo, últimos cuatro dígitos y moneda. |
| RF-21 | El sistema permite registrar el límite de crédito únicamente en tarjetas de tipo `CREDIT`.                         |
| RF-22 | El sistema permite al usuario consultar la lista de sus tarjetas.                                                  |
| RF-23 | El sistema permite al usuario consultar el detalle de una tarjeta de la que es propietario.                        |
| RF-24 | El sistema permite al usuario modificar el alias y el límite de crédito de una tarjeta propia.                     |
| RF-25 | El sistema no permite modificar el tipo de una tarjeta una vez creada.                                             |
| RF-26 | El sistema permite al usuario desactivar una tarjeta propia.                                                       |
| RF-27 | El sistema no permite registrar movimientos en una tarjeta desactivada.                                            |
| RF-28 | El sistema conserva los movimientos históricos de una tarjeta desactivada.                                         |
| RF-29 | El sistema calcula y expone el saldo de cada tarjeta.                                                              |

### 5.4 Categorías

| ID    | Requerimiento                                                                   |
| ----- | ------------------------------------------------------------------------------- |
| RF-30 | El sistema permite al usuario crear categorías propias con un nombre.           |
| RF-31 | El sistema no permite dos categorías con el mismo nombre para un mismo usuario. |
| RF-32 | El sistema permite al usuario consultar, modificar y eliminar sus categorías.   |
| RF-33 | El sistema no permite eliminar una categoría que tenga movimientos asociados.   |

### 5.5 Movimientos

| ID    | Requerimiento                                                                                                                                       |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-40 | El sistema permite al usuario registrar un movimiento indicando tarjeta, tipo, monto, fecha de operación y, opcionalmente, categoría y descripción. |
| RF-41 | El sistema registra el instante de captura de cada movimiento, independientemente de su fecha de operación.                                         |
| RF-42 | El sistema rechaza un movimiento cuyo monto sea menor o igual a cero.                                                                               |
| RF-43 | El sistema rechaza un movimiento cuya fecha de operación sea futura.                                                                                |
| RF-44 | El sistema rechaza un movimiento asociado a una tarjeta o categoría de la que el usuario no es propietario.                                         |
| RF-45 | El sistema permite al usuario consultar el historial de movimientos de una tarjeta propia, paginado y ordenado por fecha de operación descendente.  |
| RF-46 | El sistema permite al usuario filtrar el historial por rango de fechas y por categorías.                                                            |
| RF-47 | El sistema permite al usuario modificar un movimiento propio.                                                                                       |
| RF-48 | El sistema permite al usuario eliminar un movimiento propio mediante borrado lógico.                                                                |
| RF-49 | El sistema excluye los movimientos eliminados de toda consulta y de todo cálculo de saldo.                                                          |

### 5.6 Consultas y agregados

| ID    | Requerimiento                                                                                                 |
| ----- | ------------------------------------------------------------------------------------------------------------- |
| RF-50 | El sistema calcula el saldo de una tarjeta de crédito como la suma de sus cargos menos la suma de sus abonos. |
| RF-51 | El sistema calcula el saldo de una tarjeta de débito como la suma de sus abonos menos la suma de sus cargos.  |
| RF-52 | El sistema expone el total gastado por categoría en un rango de fechas dado.                                  |
| RF-53 | El sistema expone el crédito disponible de una tarjeta de crédito como su límite menos su deuda vigente.      |

## 6. Reglas de negocio

Restricciones del dominio, independientes de la interfaz. Se validan en el modelo y en la base de datos, no solamente en el formulario.

| ID    | Regla                                                                                                                                                                                        |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RN-01 | Todo monto es un valor decimal exacto, estrictamente positivo. La dirección del movimiento la determina su tipo, no su signo. La dirección del movimiento la determina su tipo, no su signo. |
| RN-02 | Una tarjeta de tipo `DEBIT` no tiene límite de crédito, día de corte ni día límite de pago.                                                                                                  |
| RN-03 | Una tarjeta tipo `CREDIT` tiene un límite de crédito estrictamente positivo.                                                                                                                 |
| RN-04 | Un movimiento pertenece siempre al mismo propietario que la tarjeta a la que está asociado.                                                                                                  |
| RN-05 | Un movimiento pertenece siempre al mismo propietario que la categoría a la que está asociado, si tiene una.                                                                                  |
| RN-06 | Los movimientos no se eliminan físicamente.                                                                                                                                                  |
| RN-07 | Las tarjetas no se eliminan. Se desactivan.                                                                                                                                                  |
| RN-08 | El propietario de un registro nunca cambia.                                                                                                                                                  |
| RN-09 | Un usuario no puede tener dos tarjetas con el mismo alias.                                                                                                                                   |
| RN-10 | El sistema no almacena el número completo de una tarjeta, su código de seguridad ni su fecha de expiración.                                                                                  |

## 7. Requerimientos no funcionales

### 7.1 Seguridad

| ID     | Requerimiento                                                                                                                                                   |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF-01 | Las contraseñas se almacenan con una función de derivación de clave adaptativa (BCrypt). Nunca en texto plano ni con un hash de propósito general.              |
| RNF-02 | La sesión se transporta en una cookie con los atributos `HttpOnly`, `Secure` y `SameSite`. El cliente nunca accede al identificador de sesión desde JavaScript. |
| RNF-03 | El sistema protege las operaciones de escritura contra falsificación de petición entre sitios (CSRF).                                                           |
| RNF-04 | El identificador del propietario se obtiene exclusivamente del contexto de seguridad. Ningún cuerpo de petición puedes establecerlo.                            |
| RNF-05 | Toda consulta sobre una entidad con propietario incluye el filtro de propietario en la propia consulta a la base de datos.                                      |
| RNF-06 | El acceso a un recurso existente del que el usuario no es propietario responde `404 Not Found`, no `403 Forbidden`, para no revelar su existencia.              |
| RNF-07 | El sistema no recolecta ni almacena datos sujetos a PCI-DSS.                                                                                                    |

### 7.2 Datos

| ID     | Requerimiento                                                                                                                                         |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| RNF-10 | Los montos monetarios usan un tipo decimal de precisión fija en la base de datos y en la aplicación. El uso de punto flotante binario está prohibido. |
| RNF-11 | Los valores de tipo enumerado se persisten por su nombre, nunca por suposición ordinal.                                                               |
| RNF-12 | Las fechas de negocio se almacenan como fecha sin hora. Los instantes de sistema se almacenan con zona horaria.                                       |
| RNF-13 | El esquema de la base de datos se gestiona mediante migraciones versionadas. La generación automática de esquema está deshabilitada.                  |

### 7.3 API

| ID     | Requerimiento                                                                                                              |
| ------ | -------------------------------------------------------------------------------------------------------------------------- |
| RNF-20 | La API expone recursos REST sobre JSON.                                                                                    |
| RNF-21 | Las entidades de persistencia nunca se exponen directamente. Toda entrada y salida usa objetos de transferencia dedicados. |
| RNF-22 | Los errores se devuelven en un formato uniforme.                                                                           |
| RNF-23 | La API publica su especificación OpenAPI.                                                                                  |
| RNF-24 | Las colecciones potencialmente grandes se devuelven paginadas.                                                             |

### 7.4 Calidad y operación

| ID     | Requerimiento                                                                                                                    |
| ------ | -------------------------------------------------------------------------------------------------------------------------------- |
| RNF-30 | El sistema cuenta con pruebas unitarias de la capa de servicio y pruebas de integración contra una base de datos real y efímera. |
| RNF-31 | Existe una prueba automatizada que verifica que un usuario no puede acceder a un recurso de otro usuario.                        |
| RNF-32 | Toda integración a la rama principal está condicionada a la compilación y ejecución exitosa de las pruebas.                      |
| RNF-33 | El entrono de desarrollo completo se levanta con un único comando.                                                               |

## 8. Modelo conceptual

```mermaid
erDiagram
	USER ||--o{ CARD : "es propietario de"
	USER ||--o{ CATEGORY : "es propietario de"
	USER ||--o{ TRANSACTION : "es propietario de"
	BANK ||--o{ CARD : "emite"
	CARD ||--o{ TRANSACTION : "registra"
	CATEGORY |o--o{ TRANSACTION : "clasifica"
	
	USER {
		bigint id PK
		string email UK
		string password_hash
	}
	BANK {
		bigint id PK
		string name UK
	}
	CARD {
		bigint id PK
		bigint owner_id FK
		bigint bank_id FK
		string alias
		string type
		char last_four
		decimal credit_limit
		boolean is_active
	}
	CATEGORY {
		bigint id PK
		bigint owner_id FK
		string name
	}
	TRANSACTION {
		bigint id PK
		bigint owner_id FK
		bigint card_id FK
		bigint category_id FK
		string type
		decimal amount
		date operated_on
		timestamptz created_at
		timestamptz deleted_at
	}
```

`BANK` es la única entidad sin propietario: representa un catálogo compartido entre todos los usuarios.

## 9. Decisiones pendientes

Se resolverán mediante ADR antes de implementar la funcionalidad correspondiente.

| ID    | Pregunta abierta                                                                           |
| ----- | ------------------------------------------------------------------------------------------ |
| DP-01 | ¿El saldo se calcula por agregación en cada consulta o se mantiene un valor materializado? |
| DP-02 | ¿Las categorías se precargan con un conjunto por defecto al registrar un usuario?          |
| DP-03 | ¿Se permite un movimiento sin categoría, o la categoría es obligatoria?                    |

## 10. Trazabiliadad

Cada historia de usuario en `user-stories.md` referencia los requerimientos que satisface. Cada requerimiento debe estar cubierto por al menos una historia y por al menos una prueba automatizada.