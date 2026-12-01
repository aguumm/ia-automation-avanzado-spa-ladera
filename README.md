# Recepcionista Virtual Multi-servicio – Spa Ladera

**Curso:** IA Automation Avanzado – Coderhouse  
**Autor:** Agustín Martínez Merver  
**Comisión:** #97500  
**Proyecto Integrador:** Recepcionista Virtual para Spa Ladera (Bariloche)

Este repositorio documenta la evolución completa del proyecto a lo largo de los módulos del curso. Cada preentrega construye de forma coherente sobre la base anterior, sumando capacidades sin romper la lógica de negocio ni la arquitectura ya validada.

---

## 1. El caso de negocio

Spa Ladera es un spa ubicado en San Carlos de Bariloche. Los clientes consultan con frecuencia sobre disponibilidad de turnos para masajes, uso de instalaciones (piscina, hidromasaje, jacuzzi, gimnasio y sauna), horarios de atención, duración de los servicios, políticas de la visita y condiciones para menores de edad.  

Actualmente estas consultas se responden de forma manual, con mayor carga operativa en horarios pico y riesgo de respuestas poco consistentes o demoras.  

El proyecto desarrolla un **Recepcionista Virtual** que automatiza este proceso de atención de punta a punta. El sistema evoluciona módulo a módulo de forma incremental:

- En la **Preentrega 1** se implementó un Tools Agent monolítico capaz de consultar disponibilidad en Google Calendar, agendar turnos y enviar confirmaciones por Gmail. Las FAQs y políticas vivían dentro del System Prompt.
- En la **Preentrega 2** se evolucionó hacia una arquitectura Manager-Worker. El Manager orquesta las consultas y delega cada tarea a un especialista: el Worker 1 gestiona disponibilidad y agendamiento en Google Calendar y envía confirmaciones por Gmail, mientras que el Worker 2 responde FAQs y políticas a partir de una base documental en Google Sheets. Las consultas fuera de alcance se derivan a un administrativo.
- En la **Preentrega 3** se incorporó la capa de memoria persistente en Airtable y el resumen automático. El sistema recuerda información relevante de cada usuario entre sesiones, inyecta contexto con delimitadores y optimiza el contexto entregado al agente. El saludo personalizado se aplica únicamente en el primer mensaje.
- En la **Preentrega 4** se agregó un canal de email en paralelo al Chat Trigger existente, con integración a HubSpot CRM, Human-in-the-Loop, alerta en Slack y controles para evitar bucles de auto-respuesta, duplicados de contactos y payloads mal formados, manteniendo intacta toda la lógica de Manager, Workers y memoria construida anteriormente.

---

## Preentrega 4 – Sincronización del Cerebro Agéntico con Ecosistemas de Negocio

**Archivo entregable:** `checkpoint4_Agustin_MartinezMerver.json`

### Arquitectura dual

El workflow opera con dos canales de entrada que convergen en el mismo Manager Spa Ladera, preservando la lógica multi-agente y de memoria de las preentregas anteriores.

**Canal Chat**  
Chat Trigger - Spa Ladera → Buscar memoria (Airtable) → ¿Usuario existente? → Preparar contexto → Manager Spa Ladera → Limpiar Datos → Enrutar Worker → (Llamar Worker 1 / Llamar Worker 2 / Respuesta fuera de alcance) → Respuesta Final → Actualizar memoria → ¿Resumir? → Log de Trazabilidad

**Canal Email**  
Gmail Trigger - Spa Ladera → IF anti auto-reply → Limpiar Payload Email → ¿Email válido? → Look up Contacto HubSpot → ¿Existe contacto? → Create or Update Contacto → Preparar contexto email → Manager Spa Ladera

Para diferenciar las sesiones según el canal de origen, el Session_ID de las consultas que llegan por email se genera con el prefijo `email_` seguido de la dirección del remitente. Esto permite que la memoria persistente en Airtable mantenga registros independientes para el canal de chat y el canal de email.

**Después de Respuesta Final**  
- Si la consulta llegó por email: Create Draft - HITL → Alerta Slack → Enviar respuesta al cliente → Log de Trazabilidad  
- Si la consulta llegó por chat: continúa el flujo normal de memoria y log

### Controles y nodos de seguridad

Se incorporaron cuatro controles clave para garantizar un comportamiento seguro y profesional del canal de email:

- **IF anti auto-reply**: detecta mails de respuesta automática (out of office, automatic reply, auto-reply o From que contenga “me”) y los descarta, evitando bucles infinitos.
- **Limpiar Payload Email** y **¿Email válido?**: normalizan el payload (extracción limpia del email con `.extractEmail()`, subject y consulta) y validan que el email no esté vacío antes de continuar, evitando errores 400.
- **Look up Contacto HubSpot**: busca el contacto por email antes de crear o actualizar, evitando duplicados y errores 409.
- **Create Draft - HITL**: envía el borrador de respuesta al responsable y espera aprobación humana (Send and Wait for Response con Response Type = Approval) antes de continuar con el envío al cliente y la alerta en Slack.

 El nodo Create Draft - HITL está configurado con un destinatario fijo (`martinezagustin039@gmail.com`) de forma intencional. En el marco de esta entrega, el rol de supervisión y aprobación de las respuestas generadas por el agente recae en mí, por lo que el flujo de Human-in-the-Loop se dirige a mi propia casilla. Esta configuración me permite validar de punta a punta el mecanismo de aprobación de forma directa. En un entorno productivo, el mismo nodo puede reconfigurarse para apuntar a un buzón de supervisión del equipo o a un responsable designado, manteniendo la lógica de aprobación previa al envío. 

### Integraciones y credenciales

| Servicio | Credencial | Uso en el flujo |
|----------|------------|-----------------|
| Gmail | Gmail account 2 (OAuth2) | Trigger de entrada, HITL y envío de respuesta al cliente |
| HubSpot | HubSpot Service Key account | Lookup y Create or Update de contacto |
| Slack | Slack account | Alerta en canal `#spa-ladera-alertas` |
| Airtable | Airtable Personal Access Token | Memoria persistente (base y tabla definidas en Preentrega 3) |

### Pruebas realizadas

Se ejecutó el flujo completo de punta a punta utilizando dos cuentas de correo propias a modo de prueba:

- `auss_gg@hotmail.com` como correo del cliente.
- `martinezagustin039@gmail.com` como correo del spa.

El sistema:
- Detectó el mail entrante a través del Gmail Trigger.
- Descartó correctamente los auto-reply mediante el nodo IF anti auto-reply.
- Limpió el payload y validó que el email no estuviera vacío.
- Buscó el contacto en HubSpot y lo actualizó (Create or Update).
- Procesó la consulta a través del Manager Spa Ladera y del Worker 2 (FAQs), generando una respuesta correcta sobre el horario del spa.
- Generó el mail de aprobación (HITL) dirigido al responsable con el contenido de la respuesta y el botón Approve.
- Tras la aprobación, envió la respuesta al cliente (`auss_gg@hotmail.com`) y notificó al canal de Slack `#spa-ladera-alertas`.
- Actualizó la memoria en Airtable con el Session_ID correspondiente al email (`email_auss_gg@hotmail.com`), registrando el nombre, el email y el estado “FAQ resuelta”.

Todas las capturas de la ejecución exitosa, de los nodos clave y de las credenciales se encuentran a continuación.

---

## Capturas de evidencia

### 01. Vista completa del workflow (canvas)

![Vista completa del workflow](preentrega4/01.%20Vista%20completa%20del%20workflow%20(canvas).png)

Vista general del flujo dual. En la parte inferior se observa el canal Chat (Chat Trigger → Buscar memoria → Preparar contexto → Manager Spa Ladera → Limpiar Datos → Enrutar Worker → Workers → Respuesta Final → Actualizar memoria → ¿Resumir? → Log de Trazabilidad). En la parte superior se observa el canal Email (Gmail Trigger → IF anti auto-reply → Limpiar Payload Email → ¿Email válido? → Look up Contacto HubSpot → ¿Existe contacto? → Create or Update Contacto → Preparar contexto email), que converge en el mismo Manager. Después de Respuesta Final el flujo se bifurca según el origen de la consulta (¿Es email?): si es email continúa hacia Create Draft - HITL → Alerta Slack → Enviar respuesta al cliente; si es chat continúa el flujo de memoria.

### 02. Ejecución exitosa completa

![Ejecución exitosa completa](preentrega4/02.%20Ejecución%20exitosa%20completa.png)

Ejecución de punta a punta de un mail de prueba. Todos los nodos de la rama email aparecen en verde, confirmando que el flujo se ejecutó correctamente desde el Gmail Trigger hasta el Log de Trazabilidad.

### 03. Nodo IF anti auto-reply

![Nodo IF anti auto-reply](preentrega4/03.%20Nodo%20IF%20anti%20auto-reply.png)

Condiciones configuradas para detectar y descartar mails de auto-respuesta (out of office, automatic reply, auto-reply o From que contenga "me"), evitando bucles infinitos.

### 04. Nodo Limpiar Payload Email

![Nodo Limpiar Payload Email](preentrega4/04.%20Nodo%20Limpiar%20Payload%20Email.png)

Normalización del payload. Se extrae el email limpio mediante `.extractEmail()`, se toma el subject y se arma el campo `consulta` a partir del snippet o texto plano del mail.

### 05. Nodo ¿Email válido?

![Nodo ¿Email válido?](preentrega4/05.%20Nodo%20Email%20válido.png)

Validación explícita de que el campo `from_email` no esté vacío. La rama True continúa hacia HubSpot; la rama False descarta el mail.

### 06. Nodo Look up Contacto HubSpot

![Nodo Look up Contacto HubSpot](preentrega4/06.%20Nodo%20Look%20up%20Contacto%20HubSpot.png)

Búsqueda del contacto en HubSpot por email antes de crear o actualizar, evitando duplicados.

### 07. Nodo ¿Existe contacto?

![Nodo ¿Existe contacto?](preentrega4/07.%20Nodo%20Existe%20contacto.png)

Evaluación del resultado del Lookup. Si el contacto existe se actualiza; si no, se crea.

### 08. Nodo Create Draft - HITL

![Nodo Create Draft - HITL](preentrega4/08.%20Nodo%20Create%20Draft%20-%20HITL.png)

Configuración del Human-in-the-Loop. El nodo envía el borrador de respuesta al responsable y espera la aprobación (Response Type: Approval) antes de continuar.

### 09. Nodo Alerta Slack

![Nodo Alerta Slack](preentrega4/09.%20Nodo%20Alerta%20Slack.png)

Notificación al canal `#spa-ladera-alertas` con los datos de la consulta recibida por email.

### 10. Nodo Enviar respuesta al cliente

![Nodo Enviar respuesta al cliente](preentrega4/10.%20Nodo%20Enviar%20respuesta%20al%20cliente.png)

Envío del mail final al cliente una vez aprobada la respuesta. Se usa el email limpio y el output de Respuesta Final.

### 11. Mail de aprobación

![Mail de aprobación](preentrega4/11.%20Mail%20de%20aprobacion.png)

Mail que recibe el responsable con el contenido de la respuesta y el botón Approve. Corresponde al nodo Create Draft - HITL.

### 12. Mail enviado al cliente

![Mail enviado al cliente](preentrega4/12.%20Mail%20enviado%20al%20cliente.jpeg)

Respuesta final que recibe el cliente de prueba. Se observa el saludo personalizado y la respuesta del Worker 2.

### 13. Mensaje en Slack

![Mensaje en Slack](preentrega4/13.%20Mensaje%20en%20Slack.png)

Alerta registrada en el canal `#spa-ladera-alertas` con el email del cliente, el asunto y la consulta.

### 14. Credenciales de n8n

![Credenciales de n8n](preentrega4/14.%20Credenciales%20de%20n8n.png)

### 14. Credenciales de n8n

![Credenciales de n8n](preentrega4/14.%20Credenciales%20de%20n8n.png)

Vista de la sección Credentials de n8n mostrando las tres conexiones activas requeridas por la rúbrica: Gmail account 2 (OAuth2), Slack account y HubSpot Service Key account. Estas credenciales están asignadas a los nodos correspondientes del workflow: Gmail Trigger, Create Draft - HITL, Enviar respuesta al cliente, Alerta Slack, Look up Contacto HubSpot y Create or Update Contacto.

### 15. Registro en Airtable actualizado

![Registro en Airtable actualizado](preentrega4/15.%20Registro%20en%20Airtable%20actualizado.png)

Registro de memoria correspondiente a la sesión de email. Se observa el Session_ID con prefijo `email_`, el nombre, el email del cliente y el estado del caso.

---

## Estado actual del proyecto

El proyecto se encuentra en su cuarta iteración. En esta etapa se consolidó un sistema dual de atención (Chat Trigger + Gmail Trigger) que comparte la misma lógica de Manager, Workers y memoria persistente construida en las preentregas anteriores.  

Se incorporaron controles de seguridad específicos para el canal de email (anti auto-reply, validación de payload, lookup previo en HubSpot y Human-in-the-Loop), junto con la integración a Slack para notificación al equipo. El flujo fue validado de punta a punta con una ejecución real, confirmando que tanto la rama de chat como la de email operan de forma coherente y sin interferencias.
