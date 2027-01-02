---
lang: es
title: Política de privacidad de Spinroar
---

# Política de privacidad de Spinroar

[한국어](/spinroar/ko/privacy) · [English](/spinroar/privacy) · [日本語](/spinroar/ja/privacy) · [繁體中文](/spinroar/zh-Hant/privacy) · **Español** · [Português](/spinroar/pt-BR/privacy) · [Deutsch](/spinroar/de/privacy) · [Français](/spinroar/fr/privacy)

- Fecha de entrada en vigor: 12 de enero de 2027
- Versión: 3

Spinroar (en adelante, el «Juego») solo trata los datos necesarios para jugar. No se requiere registro ni se solicitan correo electrónico, teléfono, ubicación o contactos. Si vinculas una cuenta de Google o Apple en Ajustes, recibimos el correo electrónico, el nombre y la dirección de la foto de perfil que facilite Google o Apple.

## 1. Datos tratados y fines

| Datos | Cuándo | Finalidad | Dónde o con quién |
|---|---|---|---|
| ID de cuenta anónima (automático) | Primer inicio | Distinguir a los jugadores y conectar las partidas | Supabase (autenticación) |
| Información de la cuenta vinculada (identificador de cuenta, correo electrónico, nombre y dirección de la foto de perfil que facilita Google o Apple) | Al vincular una cuenta en Ajustes (opcional) | Iniciar sesión con la cuenta vinculada y seguir en otro dispositivo. El correo, el nombre y la foto solo se reciben si se facilitan | Supabase (autenticación) |
| ID público (`#` y 6 caracteres, calculado a partir del ID de cuenta) | Primer inicio | Identificación visible para otros jugadores | Dispositivo y rivales |
| Apodo, número y fecha y hora de los cambios | Al cambiar el apodo | Mostrarlo en partidas y emparejamientos y limitar los cambios | Supabase (datos de cuenta) |
| Emparejamiento: ID de cuenta, ID público, apodo, liga, poder de la peonza y zona horaria del dispositivo | Al buscar rival | Encontrar rivales de la misma liga y de una zona horaria cercana | Supabase Realtime y jugadores de la misma sala de espera |
| Conexión: dirección IP y direcciones de red candidatas (ICE) | Al conectar la partida | Conexión directa entre dispositivos (WebRTC) | Rival y servidor de retransmisión (TURN) |
| Datos de partida (controles y estado de la peonza) | Durante la partida | Combate en tiempo real | Rival (directamente o por retransmisión) |
| Registros de acceso (IP, fecha y hora) | Al conectar con el servidor | Operación y seguridad del servicio | Registros de servidores de Supabase y del proveedor de TURN |
| Progreso: piezas, divisas, cofres, misiones y números de transacción de compras entregadas | Al jugar (cada 10 segundos y tras cada partida) | Guardar el progreso y continuar en otro dispositivo o tras reinstalar | Supabase |
| Errores: dónde ocurrieron, descripción, versión de la aplicación, nombre del sistema operativo del dispositivo y frecuencia | Al producirse un error | Corregir errores | Supabase |
| Comprobaciones de uso indebido: discrepancias en cifras de divisas y compras | Cuando los valores guardados no son razonables | Evitar el uso indebido | Supabase |
| Compras: producto, número de transacción de la tienda, importe y país | Al comprar | Entregar productos, evitar entregas duplicadas y tramitar reembolsos | Apple / Google, Supabase |
| Estadísticas de uso: tipo de partida (1 contra 1, batalla campal, amistoso), si el rival era una persona, resultado y abandono, versión de la aplicación, tipo de dispositivo (Android, iOS) e idioma | Al jugar | Análisis de uso. No se guardan junto con tu cuenta ni tu dirección IP, sino con el número de instalación indicado abajo | Supabase |
| Fechas del primer uso de las funciones principales: primera partida, victoria, partida amistosa, apertura de cofre, mejora y compra | En el primer uso | Análisis de uso. Solo se guarda la fecha, con tu cuenta y el número de instalación | Supabase |
| Información de instalación: número de instalación aleatorio, origen de la instalación (información de instalación de Google Play y enlaces creados por el operador), datos del dispositivo (versión del sistema operativo, modelo, idioma y zona horaria) y días en que se abrió el Juego | En el primer inicio y, después, una vez cada día que abras el Juego | Análisis del origen de las instalaciones y de las visitas repetidas. No leemos identificadores de publicidad (ID de publicidad de Android, IDFA de iOS) | Supabase |
| Datos de notificación (opcional): token de notificación (la dirección del dispositivo que recibe los avisos), registro de activación o desactivación de las noticias y de los avisos nocturnos, idioma y zona horaria | Al aceptar la publicidad (noticias) en la ventana de aviso de cajas o en Ajustes > Notificaciones | Enviar avisos de noticias y eventos, respetar el horario nocturno y comprobar el consentimiento | Supabase; Apple y Google, que entregan las notificaciones |

El progreso se guarda en el servidor (Supabase) y se mantiene una copia en el dispositivo por si se interrumpe la conexión. Por eso el Juego requiere internet. La cuenta de invitado solo existe en este dispositivo. Si eliminas la aplicación, no podrás retomar la partida aunque vuelvas a instalarla. Si vinculas una cuenta de Google o Apple en Ajustes > Cuenta, podrás seguir en otro dispositivo o después de reinstalar.

### Qué ve tu rival

- Los dispositivos se conectan directamente para jugar (WebRTC), sin pasar por un servidor. Durante la conexión directa, **tu dirección IP puede transmitirse al dispositivo rival.** La IP puede revelar tu zona aproximada o tu proveedor de internet.
- Si falla la conexión directa, se usa un servidor de retransmisión (TURN). Este ve la dirección IP, pero el contenido de la partida se transmite cifrado (DTLS).
- Tu rival y los demás jugadores de la sala de espera de emparejamiento ven tu apodo e ID público.
- Los dispositivos de los jugadores calculan la partida y se ajustan al resultado del dispositivo del anfitrión.

## 2. Encargados del tratamiento y transferencias internacionales

| Destinatario | Función | País | Conservación |
|---|---|---|---|
| Supabase, Inc. | Autenticación anónima, datos de cuenta (apodo), señales de emparejamiento (Realtime) y funciones de servidor | República de Corea (región de AWS en Seúl). Personal en EE. UU. y Singapur puede acceder para tareas de soporte | Hasta eliminar la cuenta |
| Cloudflare, Inc. | Retransmisión de datos de partida si falla la conexión directa y STUN | País donde está el servidor de Cloudflare más cercano a ti (EE. UU., etc.) | No se guardan (solo durante la retransmisión) |
| Apple, Google | Distribución de la aplicación, pagos e inicio de sesión con la cuenta vinculada, entrega de notificaciones | Estados Unidos y otros | Según la política de cada empresa |
| Google LLC | Entrega de notificaciones en Android (Firebase Cloud Messaging): Token de notificaciones del dispositivo, ID de instalación de Firebase, título y contenido de la notificación | Países donde Google tiene instalaciones (EE. UU., etc.) | Notificaciones: hasta su entrega (28 días como máximo). El ID de instalación se elimina en un plazo de 180 días tras 270 días sin uso o tras solicitar su eliminación |

No vendemos datos. Solo quienes han aceptado recibir noticias reciben avisos con noticias y eventos del Juego (publicidad). Dentro del Juego no hay anuncios ni SDK de publicidad o de análisis de otras empresas. En Android, las notificaciones se entregan con Google Firebase Cloud Messaging. Las estadísticas de uso se guardan únicamente en el servidor del operador (Supabase).

## 3. Conservación y eliminación

- Cuenta anónima y apodo: hasta eliminar la cuenta.
- Información de la cuenta vinculada: hasta que elimines toda la cuenta. Las aplicaciones del operador comparten una misma cuenta de inicio de sesión.
- Emparejamiento: los datos desaparecen al instante al salir de la sala de espera (no se guardan).
- Conexión: el Juego no guarda estos datos al finalizar la partida.
- Progreso, errores y comprobaciones de uso indebido: hasta eliminar la cuenta (se borran de inmediato al darse de baja).
- Registros de acceso: 3 meses (Ley de Protección del Secreto de las Comunicaciones de Corea del Sur).
- Registros de reclamaciones o disputas de consumidores: 3 años (ley surcoreana de comercio electrónico).
- Estadísticas de uso, fechas de primer uso e información de instalación: 13 meses desde su registro. Al eliminar la cuenta, se elimina su vínculo con ella y solo quedan estadísticas que no te identifican.
- Datos de notificación: el token se elimina en cuanto desactivas las noticias. El registro de activación o desactivación se conserva hasta que elimines la cuenta.
- Pagos: incluso si eliminas la cuenta, conservamos datos que no te identifican (producto, importe, número de transacción de la tienda y país) durante 6 años desde el año siguiente al pago para calcular los ingresos. Mientras exista la cuenta, registramos las compras entregadas para evitar duplicados.
- Los registros de compra exigidos por ley se conservan durante el plazo legal (ley surcoreana de comercio electrónico: 5 años para registros de pago y suministro de bienes).

## 4. Derechos de los jugadores

- Puedes cambiar tu apodo en Perfil > Cambiar nombre dentro del Juego (una vez al día tras el primer cambio).
- Eliminación de cuenta: en el Juego, Ajustes > Eliminar cuenta > Eliminar cuenta de Spinroar. Se eliminan de forma irreversible la cuenta de invitado del dispositivo y todo el progreso, el apodo y los registros de errores y uso indebido del servidor. También pierdes los diamantes y las monedas restantes. Puedes solicitarlo igualmente mediante el contacto indicado abajo. Si vinculaste una cuenta, solo se eliminan tus datos de Spinroar y la cuenta de inicio de sesión se conserva. Para eliminar esa cuenta y tus datos en todas las aplicaciones del operador, usa Ajustes > Eliminar cuenta > Eliminar toda la cuenta o visita https://apps.dee3.me/account/.
- Puedes desactivar las noticias en cualquier momento en Ajustes > Notificaciones. Los avisos de cajas se programan solo en el dispositivo y no envían nada al servidor.
- Envía tus solicitudes de acceso, rectificación, eliminación o suspensión del tratamiento al contacto indicado abajo. Las atenderemos sin demora.

## 5. Menores

No recopilamos deliberadamente datos de menores de 14 años. Si detectamos que hemos tratado datos de niños, los eliminamos.

## 6. Medidas de seguridad

- Ciframos las comunicaciones con el servidor mediante HTTPS y las partidas entre dispositivos mediante DTLS.
- Solo el titular de la cuenta puede acceder a sus datos en el servidor.

## 7. Responsable de protección de datos y contacto

- Responsable de privacidad: Donghyun Kim (director)
- Correo electrónico: contact@dee3.me
- Teléfono: 050-5070-5030 (República de Corea)
- Operador: DDD (502-1 Ho 37, 56 Yongho 1-ro, Gunpo-si, Gyeonggi-do, República de Corea (Dang-dong, Daelim Plaza))

Si necesitas denunciar una vulneración de la privacidad o recibir asesoramiento al respecto, puedes comunicarte con los siguientes organismos coreanos:

- Centro de Denuncias de Vulneración de Información Personal (개인정보침해신고센터): privacy.kisa.or.kr, 118 (en Corea)
- Comité de Mediación de Disputas sobre Información Personal (개인정보분쟁조정위원회): www.kopico.go.kr, 1833-6972
- División de Investigación Cibernética de la Fiscalía Suprema (대검찰청 사이버수사과): www.spo.go.kr, 1301 (en Corea)
- Oficina Cibernética de la Agencia Nacional de Policía de Corea (경찰청 사이버수사국): ecrm.police.go.kr, 182 (en Corea)

## 8. Historial de cambios

Anunciaremos cualquier cambio en esta política en esta página y en el Juego 7 días antes de su entrada en vigor.

| Fecha | Descripción |
|---|---|
| 25 de diciembre de 2026 | Primera publicación |
| 12 de enero de 2027 | Se añade la zona horaria del dispositivo a los datos de emparejamiento |
| 12 de enero de 2027 | Se añaden los datos de notificación para las noticias |

Texto anterior (versión 1, en inglés): https://apps.dee3.me/spinroar/history/privacy/1
