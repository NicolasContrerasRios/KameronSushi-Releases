# Kameron Sushi — Descargas

Repositorio público destinado exclusivamente a distribuir versiones instalables del sistema
Kameron Sushi. No contiene el código fuente, credenciales ni datos del restaurante.

## Aplicación de escritorio

La versión piloto actual es **0.14.22** para Windows 10/11 de 64 bits.

1. Abre la sección [Releases](https://github.com/NicolasContrerasRios/KameronSushi-Releases/releases).
2. Descarga `KameronSushi-Escritorio-0.14.22-win-x64.zip`.
3. Extrae el ZIP completo.
4. Ejecuta `Instalar-KameronSushi.cmd`.

El instalador incluye el runtime de .NET y no requiere Visual Studio. La aplicación necesita
una cuenta autorizada del personal para acceder a Caja, Cocina o Administración.

Permite iniciar sesión con el nombre completo registrado o el correo y el mismo PIN.
Si varias cuentas comparten el nombre, utiliza el correo para identificarlas.

Administración incluye formularios con explicaciones y ejemplos, un encabezado compacto
y formularios adaptables en una sola vista, sin botones Siguiente ni Anterior. La pestaña Publicidad se retiró de la navegación.

Esta versión permite abrir Caja, Cocina y Administración en ventanas independientes y reserva
el número del pedido al entrar al cobro. Incluye un catálogo compacto, categorías por páginas,
resumen editable de rolls y promociones, barra inferior de acciones y buscador de productos.
Mantiene los pedidos en vivo, delivery por zonas, WhatsApp e impresión compartida.

Incluye Caja 1 y Caja 2 para pedidos independientes en un mismo PC, salsas extras por sabor,
categoría Canjear puntos y botones de billetes compactos que se adaptan al espacio disponible.

Al salir de una caja vacía o descartar un pedido, se limpian el cliente y su teléfono
para evitar asociar la cuenta anterior a una nueva venta.

El icono del ejecutable y las ventanas usa el logo del local. Administración > Horarios y pedidos
permite configurar horarios por día, corte anticipado y pausa/ampliación de recepción Android.
Configura los horarios reales y activa el control automático; el cierre y arqueo de caja siguen siendo manuales.

Caja > Pedidos permite reembolsar pagos de Mercado Pago total o parcialmente. Solicita monto,
motivo y una confirmación final, muestra el saldo pendiente y conserva el comprobante de la operación.

Administración incluye el botón Abrir gaveta, que envía la apertura a la impresora guardada sin imprimir un comprobante.

La versión 0.14.11 agrega eliminación del historial local por PC, aderezos gratis en la comanda,
opciones y disponibilidad de bebidas, calendario de promociones y precios bajo cada producto de caja.
Incluye el perfil Solicitudes para responder tiempos de preparación cuando se habiliten pedidos móviles.
Las cuentas Google se crean normalmente; los pedidos y pagos Android permanecen suspendidos temporalmente.

La versión 0.14.12 solicita el nombre al finalizar un retiro si todavía no se conoce;
los pedidos delivery reutilizan sus datos. El nombre se guarda en el pedido y sus comprobantes,
incluso al sincronizar ventas sin conexión, sin crear una cuenta de cliente.

La versión 0.14.13 permite dejar pedidos Por pagar e imprimir su comanda. Desde Pedidos > Cobrar
se completa el pago del mismo pedido y se imprime únicamente el comprobante, sin repetir la comanda.
Los pendientes requieren conexión y deben cobrarse o cancelarse antes de cerrar el turno.
También permite escribir el contacto desde teclado con mínimo 4 dígitos y separa las promociones
en grupos de 10 cortes, con envolturas y salsas en líneas independientes al imprimir.

La versión 0.14.14 simplifica la comanda: cada roll muestra número y envoltura en negrita
y con letra más grande, conservando las salsas, aderezos y bebidas elegidas. Los productos
idénticos se agrupan por cantidad. La lista izquierda de caja incluye botones + y −,
bloqueados durante el cobro; los canjes respetan puntos, stock y límites. Los contactos
de cuatro dígitos ya no habilitan WhatsApp mediante el teléfono de la cuenta asociada.
El comprobante del cliente conserva su detalle completo.

La versión 0.14.15 imprime los números y envolturas juntos en doble tamaño y negrita,
sin ingredientes ni rangos «Cortes 1-10 / 11-20» en la comanda. Las promociones muestran
CANTIDAD y agrupan selecciones iguales, por ejemplo «2 x 10 Ciboulette». Los rolls individuales
muestran la cantidad solo en el encabezado del producto. Aplica a comandas automáticas,
reimpresiones y pedidos Por pagar; se mantienen salsas, aderezos y bebidas.

La versión 0.14.16 adapta caja a media pantalla con nombres completos y columnas según el espacio.
Los números se muestran sin ingredientes en una lista con desplazamiento táctil, sin paginadores.
Al tocar número, envoltura y salsa el flujo avanza automáticamente. Las promociones conservan
la revisión final para corregir selecciones, los recargos y el límite de repetición.

La versión 0.14.17 reúne retiro y delivery en una sola lista de Cocina, ordenada por llegada.
Las tarjetas y el texto son más grandes; rolls y promociones muestran número y envoltura
como en la comanda, sin ingredientes. Agrupa productos iguales y conserva salsas, aderezos
y bebidas. Incluye menos consultas innecesarias y evita reconstruir las opciones al redimensionar caja.

La versión 0.14.18 agrega «Ver detalle del pedido» en Caja > Pedidos, con productos,
opciones, cantidades, importes, pagos, cliente y entrega en una ventana amplia.
«Por pagar» también aparece en la barra inferior al cobrar. Evita detalles de selecciones
anteriores y permite consultar el pedido aunque falle su historial de estados.

La versión 0.14.19 avisa con un timbre de 3,2 segundos cuando llegan solicitudes nuevas,
incluso mientras se atiende en Caja. No repite el sonido por actualizar la misma solicitud.
Los hand rolls ya no muestran número ni envoltura en Cocina o comanda, conservando salsas
y aderezos. Permite cobrar pedidos Android por pagar desde Caja > Pedidos > Cobrar,
conservando el pedido e imprimiendo únicamente el comprobante al completar el pago.

## Seguridad

- No publiques contraseñas, tokens, archivos `.jks`, configuraciones privadas ni respaldos.
- Los instaladores deben publicarse como archivos de una Release, no como archivos del repositorio.
- Cada versión debe incluir su hash SHA-256 para verificar la integridad de la descarga.

## Canal de actualización

`latest.json` es el manifiesto estable que consultará el actualizador de la aplicación. Se debe
modificar únicamente después de publicar y comprobar una Release nueva.



La versión 0.14.20 usa el timbre ding-dong elegido por el local, dos veces por aviso.
Caja > Pedidos permite Marcar listo y mantiene pendiente el cobro cuando corresponde;
Volver a caja queda junto a Actualizar. Las notas opcionales de Android aparecen en el
detalle del pedido y en la comanda impresa, sin agregarlas al panel de Cocina ni al comprobante.
Incluye limpieza del código de publicidad retirado.

La versión 0.14.21 agrega Administración > Aderezos: permite configurar hasta 12 opciones gratuitas
por producto, cambiar nombres y activar o desactivar su disponibilidad. Caja y Android actualizados
usan esta configuración. Los productos sin opciones disponibles omiten el paso y siguen vendiéndose.
Los pedidos anteriores y las ventas sin conexión conservan los aderezos elegidos.

La versión 0.14.22 reemplaza la tabla de aderezos por tarjetas cuadradas azules en varias columnas.
Selecciona una tarjeta para desactivar o activar la opción con guardado inmediato, sin borrarla.
Agregar aderezo y Editar nombre abren formularios breves. Conserva una vista cómoda en ventanas pequeñas.
