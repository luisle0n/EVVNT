Evvnt · Eventos y proveedores en Loja

Evvnt es una plataforma web que conecta a organizadores de eventos con proveedores verificados (audiovisuales, DJ, locales, catering, decoración, fotografía y animación) en Loja, Ecuador. El organizador describe su evento en una frase, la IA completa los datos, sugiere proveedores y redacta el contrato; cada proveedor acepta su contrato y el pago queda registrado.

Proyecto del portafolio de la startup, EBT II, UTPL.

MVP publicado: https://claude.ai/artifact/3UYU6yinjUMpM8Znzfyy61

El problema

Hoy un organizador en Loja contrata por WhatsApp e Instagram: compara proveedores uno por uno, paga anticipos sin contrato y no tiene garantías si el proveedor cancela. Evvnt reúne en un solo lugar el catálogo, el contrato y el registro del pago.

Qué hace

Para el organizador

Explora los próximos eventos de Loja, con búsqueda y filtros (hoy, fin de semana, gratis, música, tecnología, deportes).
Ve los eventos en un mapa de Loja con pines por categoría y ventana con el detalle.
Crea un evento de forma manual o con IA, en 5 pasos: evento, proveedores, contrato, pago y revisión.
Elige proveedores por categoría; el costo se calcula con la duración y el número de asistentes.
Firma un contrato por cada proveedor, con anticipo, fecha límite del saldo y penalidades por cancelación e incumplimiento.
Registra pagos (transferencia, DeUna, tarjeta o efectivo) con comprobante opcional.
Gestiona el evento: contratos, pagos, incidencias (no se presentó, retraso, servicio deficiente) y cancelación con cálculo automático de penalidades.
Si edita un evento ya contratado, el cambio genera una nueva versión del contrato que el proveedor debe aceptar.
El evento se publica automáticamente cuando todos los proveedores aceptan su contrato.

Para el proveedor

Portal con sus contratos: acepta o rechaza (con motivo) contratos nuevos y cambios propuestos.
Edita sus servicios, precio, capacidad y disponibilidad.
Administra sus cuentas bancarias y elige la principal, donde se liquidan los pagos.
Confirma la recepción de cada pago y ve su agenda de eventos.

Para el administrador (solo lectura)

Historial de eventos, contratos, pagos y proveedores, con indicadores.

Para todos

Notificaciones dentro de la app, modo claro y oscuro, diseño responsive y respeto de la preferencia de movimiento reducido.
IA
La creación de eventos con IA completa nombre, fecha, hora, lugar, aforo, categoría, descripción y estilo del flyer a partir de una frase.
Recomienda proveedores según el tipo de evento, los asistentes y un presupuesto opcional.
Redacta las cláusulas del contrato.
Genera el flyer como imagen vectorial (SVG), o se puede subir una imagen propia.
La IA usa Claude cuando la app corre dentro de Claude. Fuera de ahí funciona con un modo local de demostración basado en reglas, de modo que toda la app sigue operando.
Cuentas de prueba
Rol	Correo	Contraseña
Organizador	user@evvnt.ec	user123
Proveedor	dj@evvnt.ec	prov123
Proveedor	sonovision@evvnt.ec	prov123
Administrador	admin@evvnt.ec	admin123

Son cuentas de demostración. Desde el menú de la cuenta se pueden restablecer los datos de ejemplo.

Cómo ejecutarlo

La app es un solo archivo HTML sin proceso de compilación.

Descarga o copia el archivo index.html.
Ábrelo en el navegador, o sírvelo con cualquier servidor estático (por ejemplo python3 -m http.server).
Inicia sesión con una de las cuentas de prueba.

El mapa usa mosaicos de OpenStreetMap guardados en la carpeta tiles/; si falta, el mapa base no se mostrará completo.

Tecnologías
HTML5, CSS y JavaScript sin framework.
GSAP y ScrollTrigger para las animaciones.
Leaflet y datos de OpenStreetMap para el mapa.
Tipografías Inter y Space Grotesk (Google Fonts).
Datos y limitaciones del MVP
No tiene servidor ni base de datos. Los datos de demostración y los cambios se guardan en el navegador (localStorage); no se comparten entre dispositivos.
Los pagos son simulados: la app registra el pago y su comprobante, pero no se conecta a una pasarela real.
Los proveedores, eventos y precios son datos de ejemplo.
Para producción se prevé una base de datos y autenticación reales (Supabase) y una pasarela de pago, como se describe en el portafolio.
Estructura
index.html   Aplicación completa (estilos, interfaz y lógica)
tiles/       Mosaicos del mapa de Loja (OpenStreetMap)
README.md    Este archivo
