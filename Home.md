# Proyecto Final Móvil 2025-2: Aplicación de Gestión de Logística de Alimentos

_Integrantes: Julián Santiago Aguirre Lara y Bruno Elias Pérez Merino_


Este proyecto consiste en el desarrollo de una aplicación móvil interactiva orientada a la **gestión logística de pedidos de alimentos en restaurantes**. La aplicación permite a los usuarios visualizar menús, realizar pedidos, gestionar su carrito de compras, calificar productos y participar en experiencias colaborativas dentro de una misma mesa mediante códigos QR.  

El desarrollo se realiza utilizando **React Native (con Expo CLI y Expo Go)** para garantizar compatibilidad en dispositivos **iOS y Android**, junto con **Supabase** como servicio de autenticación y base de datos en tiempo real. Esta combinación tecnológica permite crear una solución moderna, escalable y segura para la administración de pedidos, inventario y experiencia del cliente.  

El documento a continuación detalla los **criterios de éxito, historias de usuario, requisitos funcionales y no funcionales, restricciones, riesgos y arquitectura** del sistema, con el fin de servir como guía técnica y organizativa para el desarrollo del proyecto académico.


---
## Criterios de Éxito del Proyecto

> Documento que define los objetivos funcionales y los criterios de éxito que permitirán evaluar el correcto funcionamiento de la aplicación del restaurante interactivo.

---

**_1. Autenticación_**  
**Objetivo**  
Permitir que los usuarios ingresen con sus credenciales registradas.  

**Criterio de éxito**  
Si el usuario introduce correctamente su usuario y contraseña, accede a su cuenta dentro de la aplicación.

---

**_2. Registro_**  
**Objetivo**  
Permitir que nuevos usuarios se registren en la aplicación.  

**Criterio de éxito**  
Al completar todos los campos requeridos correctamente, se crea un nuevo usuario y se notifica el registro exitoso.

---

**_3. Navegación de menús_**  
**Objetivo**  
Visualizar los menús de los restaurantes con todos sus productos.  

**Criterio de éxito**  
Los menús se muestran organizados por restaurante y categoría, cada producto cuenta con su nombre, descripción e información de precio.

---

**_4. Carrito funcional_**  
**Objetivo**  
Permitir que los usuarios agreguen productos al carrito y gestionen su contenido.  

**Criterio de éxito**  
El usuario puede añadir, eliminar o modificar la cantidad de productos en su carrito y ver el total actualizado antes de realizar el pedido.

---

**_5. Registro y gestión de pedidos_**  
**Objetivo**  
Registrar los pedidos realizados por los usuarios y permitir su cancelación antes de ser procesados.  

**Criterio de éxito**  
Cada pedido queda registrado con su estado (pendiente, en proceso, entregado o cancelado) y el usuario puede cancelar pedidos pendientes desde su historial.

---

**_6. Visualización de locales en mapa interactivo_**  
**Objetivo**  
Mostrar los restaurantes disponibles en un mapa utilizando Google Maps.  

**Criterio de éxito**  
El usuario puede visualizar los locales cercanos, ver detalles al hacer clic en los marcadores y obtener indicaciones de cómo llegar.

---

**_8. Gestión de datos del usuario_**  
**Objetivo**  
Permitir que los usuarios editen configuraciones de su perfil y cierren sesión cuando lo deseen.  

**Criterio de éxito**  
Los usuarios pueden actualizar su perfil, cambiar su contraseña y cerrar sesión correctamente, volviendo a la pantalla de inicio.

---

**_10. Chatbot de recomendaciones_**  
**Objetivo**  
Implementar un chatbot que sugiera alimentos según las preferencias del usuario o el historial de pedidos.  

**Criterio de éxito**  
El chatbot responde de manera coherente, recomienda productos según los gustos del usuario y redirige fácilmente a la sección del producto recomendado.

---

**_11. Escaneo de código QR para mesas_**  
**Objetivo**  
Permitir el filtrado de productos de un estrablecimiento especifico mediante un código QR.  

**Criterio de éxito**  
Al escanear el código QR, los usuarios ingresan automaticamente al home con un filtro para ver únicamente los productos de un restaurante.

---


# Historias de Usuario por Épicas

> Las siguientes historias de usuario se organizan por **épicas funcionales**, agrupando los requerimientos de acuerdo con las grandes áreas del sistema: autenticación, pedidos, inventario, reseñas, notificaciones y gestión administrativa.

---

## Épica 1: Autenticación y Gestión de Sesiones

1. **Como usuario**, quiero un **formulario de inicio de sesión** con mi correo electrónico y contraseña para poder acceder a mi panel de control de forma segura.  
2. **Como usuario**, quiero tener un **botón para cerrar sesión** para proteger mi privacidad y restringir el acceso a mi cuenta en cualquier dispositivo donde haya iniciado sesión.  
3. **Como usuario**, quiero un **formulario de registro** con mi correo y contraseña para obtener acceso a mi panel de control.  
4. **Como desarrollador**, quiero que los **usuarios accedan solo a los permisos correspondientes a su rol**, para garantizar el cumplimiento de la lógica de negocio y proteger la seguridad del sistema.

---

## Épica 2: Gestión de Pedidos y Carrito de Compras

1. **Como usuario**, quiero que mi **pedido sea registrado** para que sea visible para el restaurante y puedan decidir qué hacer con mi orden.  
2. **Como usuario**, quiero **seleccionar la hora de entrega** de mi pedido para informar al restaurante y que sea preparado en el momento adecuado.  
3. **Como usuario**, quiero tener un **apartado de carrito de compras** donde pueda ver mis productos seleccionados, modificar cantidades y eliminar productos.  
4. **Como usuario**, quiero poder **revisar mi historial de pedidos** para ver qué he ordenado anteriormente y consultar detalles de mis pedidos.  

---

## Épica 4: Reseñas, Calificaciones y Experiencia del Cliente

1. **Como usuario**, quiero tener un apartado donde pueda **registrar una reseña** de mi experiencia en el restaurante, para que mi opinión quede registrada en la plataforma.  
2. **Como usuario**, quiero tener un apartado donde pueda **ver la calificación promedio del restaurante y sus reseñas individuales**, para conocer la experiencia de otros usuarios antes de hacer un pedido.  
3. **Como usuario**, quiero que el **tiempo estimado de entrega del restaurante esté actualizado**, para poder decidir si dispongo del tiempo suficiente para recibir mi pedido.

---

## Épica 5: Notificaciones y Comunicación en Tiempo Real

1. **Como cliente**, quiero **recibir una notificación** cuando mi pedido cambia de estado, para saber si está: cancelado, pendiente, aceptado, en proceso, listo o entregado.  
2. **Como usuario POS**, quiero **ser notificado en tiempo real cuando un nuevo pedido es recibido**, para poder aceptarlo o rechazarlo rápidamente y mejorar la eficiencia del restaurante.

---


# Requisitos del Proyecto

## Requisitos Funcionales

- La aplicación debe permitir iniciar sesión y registrarse con **email y contraseña** usando **Supabase Auth**.  
- La aplicación debe permitir **recuperar contraseña vía correo electrónico**.   
- La aplicación debe mostrar el **catálogo por sede**, incluyendo **precio, stock, categoría y opciones de búsqueda/filtrado**.  
- La app debe **actualizar el stock** en tiempo real.  
- La aplicación debe permitir **crear pedidos**, **validar el stock al confirmar** y **registrar el historial de pedidos**.  
- La aplicación debe gestionar **estados del pedido** en el flujo:  
  `pendiente → confirmado → listo → entregado / cancelado`.  
- La aplicación debe permitir **calificar (1–5)** y **comentar un producto o pedido** después de ser marcado como *entregado*.  
- La aplicación debe **listar los restaurantes** y mostrarlos al usuario mediante un mapa interactivo.
- La aplicación debe incluir un **chatbot que recomiende productos** al usuario según sus preferencias.  
- La aplicación debe permitir **escanear un código QR de una sede** para abrir directamente su catálogo.  
- La aplicación debe poder **ejecutarse en dispositivos iOS y Android**.

---

## Requisitos No Funcionales

- **RLS (Row Level Security)** activa en todas las tablas de **Supabase**, controlando el acceso por **rol y propietario del recurso**.  
- **Almacenamiento seguro** de datos sensibles, cumpliendo buenas prácticas de seguridad.  
- **Permisos de cámara y ubicación** deben ser solicitados explícitamente y **revocables**; manejo de **PII mínima** (información personal).  
- **Registro de errores** y **retroalimentación visual** al usuario tras cada operación realizada.

---

## Restricciones

- El desarrollo del proyecto cuenta con un **plazo máximo de un mes** para su entrega final.  
- El equipo dispone de **30 horas efectivas de trabajo** distribuidas entre planificación, desarrollo, pruebas y documentación.  
- Existe una **restricción de conocimiento técnico** en el manejo de errores complejos y depuración avanzada, dado que los integrantes son **estudiantes universitarios en formación**.  
- El proyecto **no cuenta con presupuesto monetario**, por lo que todas las herramientas, servicios y librerías utilizadas deben ser **open source o gratuitas** (por ejemplo, Supabase, React Native, y librerías públicas de UI).  
- El alcance funcional debe ajustarse al tiempo disponible y priorizar las **funciones principales sobre las complementarias**.  
- La aplicación está pensada para **uso académico**, por lo que no se desplegará en un entorno productivo comercial.  
- Los estudiantes deberán realizar la **documentación técnica completa** dentro del plazo, incluyendo diagramas, justificación de arquitectura y wiki funcional.  
- El proyecto depende de la **estabilidad de los servicios gratuitos de Supabase y Open Meteo API**, los cuales pueden presentar limitaciones de uso o caídas temporales.  
- Solo se dispone de **dispositivos personales** para pruebas, lo que limita el alcance de testeo en iOS y Android.  

---

## Riesgos

- **Robo o filtración de información** en la base de datos debido a una mala configuración de seguridad o a la falta de cifrado en los datos sensibles.  
- **Robo de identidad o suplantación de usuarios** si no se aplican correctamente las medidas de autenticación seguras en Supabase Auth.  
- **Pedidos no reclamados** por parte de los clientes, generando pérdidas o confusión en el proceso de entrega.  
- **Uso indebido del código QR de las mesas**, donde un usuario con un QR anterior podría acceder a una sala y realizar pedidos no autorizados.  
- **Inconsistencias en el inventario**, como mostrar productos disponibles que ya no existen o no mostrar productos en venta por errores en la sincronización en tiempo real.  
- **Errores en la gestión de estados de pedidos**, que pueden causar confusión entre usuarios POS y clientes.  
- **Pérdida de conexión o fallas en el servidor gratuito**, afectando el funcionamiento del sistema en horas de alta demanda.  
- **Riesgo de desorganización del equipo** por la falta de experiencia en la gestión de proyectos de software colaborativos.  
- **Riesgo de incompatibilidad** en algunos dispositivos móviles por diferencias en versiones de Android o iOS.  
- **Falta de control de versiones adecuado** o pérdida de avances si no se sincroniza correctamente el repositorio en GitHub.  

---
## link de Figma
* https://www.figma.com/design/w4NaNinMYFpCk4eB51guxw/Comida-Sabana--Copy-?node-id=72-729&t=hXCDsY9T3UF8Akvg-1
---
## Arquitectura utilizada

<img width="572" height="202" alt="image" src="https://github.com/user-attachments/assets/3b15afd1-8651-4e3d-9db2-0d8200283bac" />

Logo, color y tipografía
