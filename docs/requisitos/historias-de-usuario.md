# Historias de usuario de SyncFund (actualizadas)

Esta versión alinea las historias de usuario con SyncFund tal como está en producción después del rediseño (PR #43) y reúne solo las historias implementadas. Tiene 6 épicas y 23 historias: 6 se mantienen igual, 12 se reescribieron porque describían reglas anteriores al rediseño o no coincidían con lo que hace la aplicación, y 5 son nuevas (HU-22 a HU-26).

## Cómo leer este documento

- Cada historia sigue la forma *Como <rol>, quiero <acción>, para <beneficio>*, con criterios de aceptación en formato Dado / Cuando / Entonces.
- **Estado** de cada historia: **Implementada** (se puede demostrar en la app).
- **Cambio** frente a la versión anterior: *Sin cambios*, *Reescrita* (la funcionalidad existe, el texto se corrigió) o *Nueva*.
- **Prioridad** con MoSCoW: *Must* (imprescindible), *Should* (importante), *Could* (deseable).

## Actores

| Actor | Quién es |
| --- | --- |
| Visitante | Persona sin cuenta que llega a la pantalla de registro |
| Usuario | Persona registrada que administra su billetera personal y sus categorías |
| Integrante | Usuario que pertenece a un proyecto compartido |
| Administrador del proyecto | Integrante que creó el proyecto; agrega y quita integrantes (antes se llamaba "creador") |

## Resumen de épicas

Las seis épicas están completas: todas sus historias se pueden demostrar en la aplicación.

| Épica | Nombre | Historias | Estado |
| --- | --- | --- | --- |
| E1 | Cuenta y acceso seguro | HU-01 a HU-04 | Implementada |
| E2 | Billetera personal y resumen | HU-05 a HU-08, HU-23 | Implementada |
| E3 | Categorías y presupuesto | HU-09 a HU-11 | Implementada |
| E4 | Proyectos y gastos compartidos | HU-12 a HU-17, HU-22, HU-24 | Implementada |
| E5 | Sincronización de cambios | HU-18 | Implementada |
| E6 | Experiencia de uso | HU-25, HU-26 | Implementada |

## E1. Cuenta y acceso seguro

*Como usuario, quiero registrarme e ingresar de forma segura, para que solo yo pueda ver y modificar mis datos financieros.*

### HU-01. Registro de usuario

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como visitante, quiero crear una cuenta con mi nombre, correo y contraseña, para poder usar SyncFund.

- Dado que estoy en la pantalla de registro, cuando envío datos válidos, entonces la cuenta se crea y entro a la aplicación.
- Dado que el correo ya está registrado, cuando intento registrarme con él, entonces veo un mensaje que indica que el correo ya existe.
- La contraseña tiene mínimo 8 caracteres, no se muestra en texto plano y se guarda cifrada.
- Cada campo obligatorio vacío o inválido muestra su error debajo del campo.

### HU-02. Inicio de sesión

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como usuario, quiero iniciar sesión con mi correo y contraseña, para acceder a mi billetera y mis proyectos.

- Dado que ingreso credenciales correctas, cuando envío el formulario, entonces recibo un token JWT y llego al Resumen.
- Dado que el correo o la contraseña son incorrectos, cuando envío el formulario, entonces veo "Correo o contraseña incorrectos", sin indicar cuál de los dos falló.
- Las rutas internas no se pueden abrir sin sesión iniciada.

### HU-03. Cierre de sesión

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como usuario, quiero cerrar sesión, para proteger mi información en un equipo compartido.

- Al cerrar sesión desde el menú de cuenta, se elimina el token guardado en el navegador.
- Después de cerrar sesión, abrir una ruta interna me lleva al inicio de sesión.

### HU-04. Acceso solo a mis propios recursos

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como usuario, quiero que nadie más pueda ver ni modificar mis datos, para tener privacidad real.

- Dado que tengo un token válido, cuando pido un recurso de otro usuario, entonces el sistema responde acceso denegado.
- Dado que no soy integrante de un proyecto, cuando intento consultarlo o modificarlo, entonces el sistema lo rechaza.
- La verificación se hace en cada petición, no solo al iniciar sesión.

## E2. Billetera personal y resumen

*Como usuario, quiero llevar el control de mis ingresos, gastos y ahorro, para conocer mi situación financiera en todo momento.*

### HU-23. Resumen general de mi situación

**Estado:** Implementada · **Cambio:** Nueva · **Prioridad:** Must

Como usuario, quiero ver al entrar una sola cifra con mi situación real, que sume mi billetera y lo que tengo a favor o debo en mis proyectos, para entender mi estado en segundos.

- Dado que inicio sesión, cuando llego al Resumen, entonces veo la cifra "Tienes en total" y la cuenta de la que sale: Billetera (disponible más colchón) + A tu favor − Debes en mis proyectos.
- Si debo en algún proyecto, veo un aviso con a quién le debo, cuánto, en qué proyecto y un botón "Pagar".
- Veo mis proyectos con mi estado en cada uno (A tu favor, Debes, Al día) y el presupuesto del mes con las categorías que van en el 80 % o más de su límite.
- Desde el Resumen puedo registrar un movimiento en mi billetera.
- Si soy un usuario nuevo, sin movimientos ni proyectos, en lugar de la cifra veo cómo empezar: registrar mi primer ingreso o crear un proyecto.
- Las cifras coinciden con las de la Billetera y con las de cada proyecto.

### HU-05. Registrar un ingreso

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como usuario, quiero registrar un ingreso con monto y descripción, para que mi saldo refleje el dinero que recibo.

- Dado que ingreso un monto mayor a cero, cuando guardo el ingreso, entonces mi saldo aumenta en ese valor y el movimiento aparece en mi historial.
- La fecha y hora las registra el sistema automáticamente, en hora de Colombia (zona configurada en el servidor de producción).
- Un monto cero, negativo, vacío o mayor al máximo permitido se rechaza con un mensaje de error.
- Las cifras se muestran alineadas y con formato de pesos colombianos.

### HU-06. Registrar un gasto

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como usuario, quiero registrar un gasto y asignarle una categoría, para saber en qué se va mi dinero.

- Dado que tengo saldo disponible, cuando registro un gasto válido, entonces mi saldo disminuye y el gasto queda asociado a su categoría.
- La categoría es opcional: un gasto sin categoría también se puede registrar.
- El gasto aparece en el historial con fecha, descripción, categoría y monto.
- Un monto cero o negativo se rechaza.

### HU-07. Apartar dinero en un colchón de seguridad

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como usuario, quiero apartar parte de mi saldo en un colchón de seguridad y liberarlo cuando lo necesite, para no gastarme el dinero de emergencias.

- Dado que tengo saldo disponible, cuando aparto un monto, entonces ese monto pasa al colchón y deja de estar disponible.
- No puedo apartar más de lo que tengo disponible.
- Cuando libero un monto del colchón, vuelve a mi saldo disponible.
- Ningún gasto ni aporte puede superar mi saldo disponible: si lo supera, el sistema lo rechaza y explica el motivo.

### HU-08. Meta de ahorro mensual

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Should

Como usuario, quiero fijar una meta de ahorro mensual y ver mi progreso, para saber si voy cumpliendo.

- Dado que defino una meta mensual, cuando la guardo, entonces la billetera muestra mi avance con una barra de progreso.
- El avance es el ahorro del mes en curso: todo lo que entró menos todo lo que salió de mi billetera en el mes, con la cuenta a la vista. Apartar al colchón no cuenta como movimiento.
- Puedo cambiar la meta en cualquier momento, y quitarla escribiendo 0.
- Cuando el ahorro del mes alcanza la meta, la barra muestra "Meta cumplida" y veo el mensaje "Cumpliste tu meta" del mes.
- Los datos de la meta solo los veo yo.

## E3. Categorías y presupuesto

*Como usuario, quiero organizar mis gastos por categorías con límites, para no excederme del presupuesto.*

### HU-09. Crear categorías

**Estado:** Implementada · **Cambio:** Reescrita (antes incluía editar y eliminar) · **Prioridad:** Must

Como usuario, quiero crear categorías de gasto, para clasificar mis movimientos a mi manera.

- Puedo crear una categoría con nombre y un límite mensual opcional; si dejo el límite vacío, la categoría queda "Sin límite".
- Cada usuario ve y usa solo sus propias categorías.
- El nombre tiene máximo 100 caracteres.

### HU-10. Límite mensual por categoría

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como usuario, quiero asignar un límite mensual a una categoría, para controlar cuánto gasto en ella.

- Cada categoría muestra cuánto he gastado en el mes frente a su límite.
- El acumulado cuenta solo los gastos del mes en curso, así que se reinicia cada mes.

### HU-11. Alerta al superar el presupuesto

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Should

Como usuario, quiero ver un aviso cuando me acerco o supero el límite de una categoría, para corregir mis hábitos a tiempo.

- La barra de cada categoría con límite muestra el porcentaje usado y, según el caso, un aviso: "Cerca del límite" desde el 80 %, "Llegaste al límite" al 100 % y "Te pasaste por" el monto excedido cuando lo supera.
- La pantalla de Categorías resume en una línea qué categorías están en problema, y el Resumen muestra las que van en el 80 % o más.
- El aviso desaparece cuando empieza un nuevo mes, porque solo cuentan los gastos del mes en curso.
- El aviso no impide registrar el gasto, solo informa.

## E4. Proyectos y gastos compartidos

*Como integrante de un grupo, quiero coordinar gastos compartidos, para saber siempre cuánto pone y cuánto debe cada uno.*

Regla de fondo de esta épica: cada integrante tiene un **saldo neto** = lo que aportó − su parte en los gastos ± los pagos entre integrantes. La suma de los saldos netos de todos es igual al fondo del proyecto.

### HU-12. Crear un proyecto compartido

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como usuario, quiero crear un proyecto compartido (apartamento, viaje, trabajo en grupo), para registrar los gastos de un grupo.

- Puedo crear un proyecto con nombre y descripción opcional.
- Al crearlo quedo como administrador e integrante, y el fondo inicia en cero.
- El proyecto aparece en mi lista de proyectos.

### HU-13. Agregar integrantes por correo

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como administrador del proyecto, quiero agregar personas por su correo, para que participen en los gastos del grupo.

- Dado que el correo es de un usuario registrado, cuando lo agrego, entonces pasa a ser integrante y el proyecto aparece en su lista.
- Dado que el correo no está registrado, entonces veo "No hay ningún usuario registrado con ese correo".
- Si el correo ya es de un integrante, no se agrega otra vez: sigue apareciendo una sola vez en el proyecto.

### HU-14. Aportar al fondo común

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como integrante, quiero hacer un aporte al fondo del proyecto, para financiar los gastos del grupo.

- Dado que tengo saldo disponible, cuando aporto un monto válido, entonces el fondo aumenta y mi billetera disminuye en ese valor.
- El aporte queda registrado con quién lo hizo, monto y fecha, y aumenta mi saldo neto.
- Si el aporte supera mi saldo disponible, el sistema lo rechaza.

### HU-15. Registrar un gasto compartido selectivo

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como integrante, quiero registrar un gasto eligiendo quiénes participan, para que solo se les cobre a los involucrados.

- Dado que selecciono participantes y un monto, cuando guardo el gasto, entonces se descuenta del fondo común.
- El monto se reparte en partes iguales entre los seleccionados, y cada parte se resta de su saldo neto. Su billetera personal no se toca, porque ya aportaron al fondo.
- Debo seleccionar al menos un participante, y todos deben ser integrantes.
- Los no seleccionados no se ven afectados.
- Si el fondo no alcanza, el gasto se rechaza.

### HU-16. Consultar mi estado en el proyecto

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Must

Como integrante, quiero ver en todo momento si debo o tengo saldo a favor, para no hacer cuentas a mano.

- En el detalle del proyecto veo mi propio estado con su monto: **A tu favor** (saldo neto positivo), **Debes** (negativo) o **Estás al día** (cero).
- En la tabla de situación cada integrante aparece con lo que aportó, su parte de los gastos y su estado: **A favor**, **Debe** o **Al día**, con el monto.
- El cálculo se actualiza después de cada aporte, gasto o pago.
- La suma de los saldos netos de todos los integrantes es igual al fondo del proyecto.

### HU-17. Ver el historial del proyecto

**Estado:** Implementada · **Cambio:** Reescrita · **Prioridad:** Should

Como integrante, quiero ver el historial de gastos y aportes del proyecto, para entender cómo se movió el dinero.

- En la pestaña Movimientos veo cada movimiento con fecha, descripción y monto, del más reciente al más antiguo.
- Según el tipo, el movimiento indica quién aportó ("Aporte de …"), quién pagó en un pago entre integrantes ("Pago de …") o entre cuántas personas se dividió un gasto y cuánto le tocó a cada una.
- Solo los integrantes pueden ver el historial.

### HU-22. Saldar una deuda con otro integrante

**Estado:** Implementada · **Cambio:** Nueva · **Prioridad:** Must

Como integrante que debe, quiero pagarle a un integrante que tiene saldo a favor, de mi billetera a la suya, para quedar al día sin hacer cuentas por fuera de la app.

- Solo puedo pagar si tengo deuda, y como máximo lo que debo.
- Solo puedo pagarle a un integrante con saldo a favor, y como máximo ese saldo.
- El pago sale de mi saldo disponible; no puedo pagarme a mí mismo.
- Después del pago, los estados de ambos se actualizan y el fondo no cambia.

### HU-24. Quitar integrantes y salir de un proyecto

**Estado:** Implementada · **Cambio:** Nueva · **Prioridad:** Should

Como administrador, quiero quitar a un integrante, y como integrante, quiero salir de un proyecto, para que el grupo refleje quién participa de verdad.

- Solo el administrador puede quitar a otros integrantes.
- Nadie puede salir ni ser quitado si tiene saldo pendiente: primero deben saldar las deudas.
- El administrador no puede salir ni ser quitado del proyecto.

## E5. Sincronización de cambios

*Como integrante, quiero que los cambios del grupo se reflejen sin esfuerzo, para ver siempre datos al día.*

### HU-18. Ver los cambios de otros integrantes al actualizar

**Estado:** Implementada · **Cambio:** Sin cambios · **Prioridad:** Must

Como integrante, quiero que los datos del proyecto se actualicen, para ver los gastos que registran los demás.

- Los cambios de otros integrantes aparecen al volver a la pantalla o al recargar la página, en cualquier ruta.
- El fondo y los estados que veo coinciden con los del servidor después de actualizar.

## E6. Experiencia de uso

*Como usuario, quiero una app cómoda y clara, para usarla con confianza en cualquier dispositivo.*

### HU-25. Usar SyncFund cómodamente desde el celular

**Estado:** Implementada · **Cambio:** Nueva · **Prioridad:** Must

Como usuario, quiero usar la app desde mi celular con navegación cómoda, para registrar gastos en el momento en que ocurren.

- En pantallas pequeñas la navegación es una barra inferior; en computador, un menú lateral.
- En el celular, los formularios de la app se abren como hojas desde abajo; en computador, como un panel lateral. Inicio de sesión y registro son pantallas propias.
- Los botones tienen un tamaño cómodo para el dedo (al menos 44 px de alto).
- Todas las pantallas se usan sin desplazamiento horizontal.

### HU-26. Mensajes claros mientras carga y cuando algo falla

**Estado:** Implementada · **Cambio:** Nueva · **Prioridad:** Should

Como usuario, quiero ver que la app está cargando y entender cada error, para saber siempre qué está pasando.

- Mientras cargan sus datos, el Resumen, la Billetera, Categorías, Proyectos y el detalle de un proyecto muestran marcadores de carga, no una pantalla vacía. Si la carga falla, veo un mensaje con la opción de reintentar.
- Al enviar un formulario, el botón indica que se está procesando. En inicio de sesión y registro, si la respuesta tarda, aparece "Está tardando más de lo normal; seguimos intentando".
- Los errores de validación aparecen en español, debajo de cada campo; los que no dependen de un campo (por ejemplo, saldo insuficiente) aparecen al pie del formulario.
- Ningún dato fuera de rango produce un error interno: siempre recibo un mensaje que puedo entender.

## Criterios generales

Aplican a todas las historias:

- Los mensajes de error son claros, están en español y aparecen junto al campo o al formulario que los causó.
- Todas las operaciones validan la autorización del usuario sobre cada recurso.
- Los montos se muestran en pesos colombianos, con formato de moneda y cifras alineadas.
- La fecha y hora las registra el sistema automáticamente, en hora de Colombia (zona configurada en el servidor de producción).
- La interfaz sigue el sistema de diseño "El Libro Mayor Vivo".
- La interfaz cumple el nivel AA de accesibilidad de WCAG 2.1 (contraste, foco visible, uso con teclado).
- Todas las pantallas funcionan en celular y en computador.
