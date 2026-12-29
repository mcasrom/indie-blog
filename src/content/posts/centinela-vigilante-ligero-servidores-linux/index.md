---
title: "Centinela: construyendo un vigilante ligero para servidores Linux"
description: "Estoy construyendo Centinela, una herramienta ligera para vigilar servidores Linux. Qué hace, qué no hace y qué revisión técnica busco."
pubDate: "2026-12-29"
tags: ["linux", "self-hosting", "seguridad", "monitorizacion", "nginx", "centinela"]
image: "/og-centinela.png"
image_alt: "Tarjeta del artículo Centinela: construyendo un vigilante ligero para servidores Linux."
categoria: "linux"
draft: false
---

Administrar un servidor propio tiene una parte que no siempre resulta visible: vigilar lo que sucede cuando no estoy delante.

Accesos SSH, intentos de autenticación, actividad web, servicios que dejan de responder, puertos abiertos, certificados próximos a caducar, actualizaciones pendientes... Son muchas señales pequeñas que, consideradas por separado, parecen poco importantes, pero que juntas ayudan a entender el estado de una infraestructura.

De esa necesidad nace **Centinela**, un proyecto de supervisión técnica ligera que estoy desarrollando dentro de Prueba Pública.

No pretende ser un SIEM, un SOC ni una plataforma de ciberseguridad que prometa protegerlo todo. Su propósito es más concreto: observar, reunir señales técnicas, identificar comportamientos que merecen atención y presentar la información de forma comprensible.

Ahora quiero abrir el proyecto a una primera revisión técnica externa.

## ¿Qué es Centinela?

Centinela es una herramienta de vigilancia técnica orientada inicialmente a servidores Linux.

Su filosofía es sencilla: aprovechar la información que ya proporciona el propio servidor, procesarla y convertirla en una visión conjunta de su actividad y estado.

En lugar de obligarme a consultar diferentes registros y herramientas por separado, Centinela reúne información de distintos componentes y permite observarla desde un punto común.

Lo he desarrollado con una arquitectura ligera, utilizando Python, SQLite y servicios del propio sistema operativo. Actualmente trabaja sobre una infraestructura Ubuntu/Debian y se integra con servicios habituales de administración y alojamiento web.

## ¿Qué puede hacer actualmente?

El sistema ya dispone de distintas capacidades operativas:

**1. Supervisión de accesos SSH**

Recoge información sobre accesos administrativos, intentos de autenticación y actividad que puede requerir revisión.

**2. Integración con fail2ban**

Permite observar señales relacionadas con los mecanismos de protección y bloqueo de accesos.

**3. Actividad web**

Analiza registros de Nginx para identificar actividad anómala, exploraciones automatizadas y determinados patrones de acceso.

**4. Inventario técnico**

Consulta puertos, servicios, dominios, certificados y componentes presentes en el servidor.

**5. Supervisión de aplicaciones**

Integra información de procesos gestionados mediante PM2 y contenedores Docker.

**6. Correlación de eventos**

Agrupa señales relacionadas para evitar que cada petición o registro se interprete como un incidente independiente.

**7. Alertas e informes**

Dispone de notificaciones mediante Telegram, resúmenes periódicos e histórico de eventos.

**8. Comprobación externa de disponibilidad**

He incorporado un componente independiente mediante Cloudflare Workers que comprueba periódicamente la disponibilidad de distintos servicios web. Cuando detecta una caída o una recuperación, puede generar notificaciones por correo electrónico.

Esta última función es especialmente interesante: si el servidor supervisado deja de responder, la comprobación externa puede seguir funcionando desde una infraestructura independiente.

## Una herramienta defensiva, no un sistema mágico

Conviene explicar también qué no hace Centinela.

No bloquea automáticamente atacantes, no sustituye a un firewall, no es un antivirus ni un sistema EDR y no garantiza que una infraestructura esté libre de intrusiones.

Tampoco ofrece vigilancia humana permanente ni dispone todavía de una arquitectura multiempresa preparada para comercializar instalaciones independientes de forma automatizada.

Una señal sospechosa no significa necesariamente que exista un ataque. La clasificación de falsos positivos y la interpretación correcta de los acontecimientos son aspectos fundamentales que todavía quiero mejorar.

Precisamente por eso me interesa que otras personas puedan examinar el proyecto.

## ¿Por qué busco colaboradores?

Centinela ha crecido a partir de necesidades reales de administración y supervisión de servidores. Ya existe una implementación funcional, documentación técnica, pruebas automatizadas y diferentes componentes desplegados.

Pero desarrollar una herramienta y demostrar que resulta útil para otras personas son dos cosas diferentes.

Quiero contrastar el trabajo con administradores de sistemas, usuarios de Linux y profesionales de seguridad defensiva que puedan utilizar su experiencia para cuestionar decisiones, detectar limitaciones y proponer mejoras.

No busco simplemente personas que digan que la idea es interesante. Busco opiniones técnicas honestas.

## ¿A quién me gustaría encontrar?

Especialmente a personas con experiencia en alguno de estos ámbitos:

- Administración de servidores Linux, especialmente Debian y Ubuntu.
- Nginx y servicios web.
- Python y automatización.
- Docker y gestión de aplicaciones.
- Ciberseguridad defensiva y análisis de registros.
- Sistemas de monitorización y observabilidad.
- Pruebas de software y documentación técnica.

No es necesario dominar todas estas áreas. Una persona con experiencia administrando su propio VPS puede aportar observaciones muy valiosas.

## Qué propongo —y qué no pido todavía

La primera colaboración sería una evaluación técnica independiente de Centinela.

La idea es organizar un grupo pequeño de dos o tres colaboradores y realizar una revisión de aproximadamente cuatro a seis semanas.

Las tareas podrían incluir:

- Revisar la arquitectura y su planteamiento.
- Evaluar la utilidad de las alertas.
- Identificar falsos positivos.
- Comprobar la claridad de los informes.
- Examinar la facilidad de instalación y mantenimiento.
- Identificar problemas de seguridad o privacidad.
- Proponer mejoras justificadas.

La primera fase se realizaría sobre documentación, arquitectura y un entorno controlado, sin necesidad de acceder a servidores de producción ni a información privada.

Todavía no propongo instalar Centinela en VPS ajenos. Antes quiero cerrar un paquete instalable y desinstalable, probado en un servidor limpio, y dejar claro qué datos recoge y cuáles no. Si esa primera revisión tiene sentido, el siguiente paso sería una prueba de instalación en un laboratorio acotado.

La colaboración es voluntaria y no remunerada. El alcance de cada aportación se acordaría antes de empezar; las contribuciones se reconocerían solo con consentimiento expreso de quien las haga.

No pretendo crear una comunidad artificial ni reunir desarrolladores sin una tarea concreta. Quiero empezar con una evaluación pequeña, útil y técnicamente seria.

## El proyecto está abierto a críticas

Hay muchas herramientas de monitorización y seguridad disponibles. Algunas son extraordinariamente completas, pero también pueden resultar complejas o excesivas para quien administra una infraestructura pequeña.

Centinela explora otra aproximación: una supervisión ligera, comprensible y orientada a identificar aquello que merece la atención del administrador.

No sé todavía hasta dónde merece la pena llevarlo. Quizá algunas funciones deban simplificarse, otras desaparezcan y otras evolucionen. También puede que descubra que determinadas decisiones arquitectónicas no son adecuadas para instalaciones externas. Eso forma parte del propósito de esta fase.

## Contacto

<div style="margin:1.8rem 0;padding:1.2rem 1.4rem;border:1px solid #99f6e4;border-radius:14px;background:#f0fdfa">
<p style="margin:0 0 .45rem;font-weight:700;color:#0f766e">¿Quieres revisar Centinela?</p>
<p style="margin:0 0 .8rem;color:#134e4a">Si administras servidores Linux o trabajas en seguridad defensiva, cuéntame brevemente tu experiencia y qué tipo de revisión puedes aportar. La primera fase es voluntaria, sin acceso a producción y con alcance acordado.</p>
<p style="margin:0"><a href="https://indie.pruebapublica.com/contacto/" style="display:inline-block;background:#0d9488;color:#fff;text-decoration:none;font-weight:700;padding:.55rem .9rem;border-radius:999px">Escribir a indie →</a></p>
</div>

Si administras servidores Linux, trabajas con infraestructura web o tienes experiencia en ciberseguridad defensiva y te apetece examinar una herramienta en desarrollo, puedes escribirme a través del [formulario de contacto de indie](https://indie.pruebapublica.com/contacto/).

Indica brevemente tu experiencia y qué tipo de colaboración podrías aportar. No hace falta enviar datos personales que no sean necesarios.

**Proyecto:** Centinela  
**Iniciativa:** Prueba Pública  
**Estado:** funcional, en fase de evaluación y mejora técnica.

No busco aplausos. Busco criterio, experiencia y pruebas que me ayuden a construir una herramienta que realmente resulte útil.

---

*Centinela es un desarrollo propio de Prueba Pública. Sus capacidades y limitaciones se describen según el estado actual del proyecto, no según funcionalidades futuras previstas.*
