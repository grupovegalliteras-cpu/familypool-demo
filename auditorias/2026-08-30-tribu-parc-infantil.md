# Auditoría web · Tribu Parc Infantil

**Sitio auditado:** https://www.tribuparcinfantil.com/ (página de inicio y dominio completo)
**Fecha:** 30 de agosto de 2026
**Autor:** Nexo4Pymes

---

## Veredicto

**El sitio está comprometido.** Dentro del dominio de un parque infantil hay decenas —probablemente miles— de entradas de spam sobre casinos y apuestas online, publicadas con la plantilla del propio sitio e indexadas en Google. Hay evidencia de **dos oleadas de inyección separadas por más de un año**, lo que indica que la vía de entrada nunca se cerró.

Cualquier trabajo de diseño, contenido o posicionamiento es secundario hasta que esto se resuelva. Limpiar y reindexar antes; rediseñar después.

---

## Alcance real de esta auditoría (importante)

El proxy de red de la sesión en la que se elaboró este informe **bloquea el acceso a `tribuparcinfantil.com` y a `share.google`**, así que no se ha podido descargar el HTML, las hojas de estilo ni las imágenes.

Todo lo que sigue está verificado contra **el índice de Google y fichas de terceros**, no contra el código fuente. Es evidencia suficiente para el hallazgo crítico —las URLs de spam están públicamente indexadas— pero deja fuera toda la capa técnica: rendimiento, accesibilidad, responsive y cabeceras. Esa parte está listada al final como pendiente.

---

## Hallazgos

### H1 · CRÍTICO — Inyección masiva de spam SEO (casinos y apuestas)

URLs indexadas en Google, todas bajo el dominio y con el título terminado en `- Tribu Parc Infantil` (es decir, **se renderizan con la plantilla del sitio**, no son redirecciones externas):

**Oleada 1 — 9 de febrero de 2025**
- `/2025/02/09/juegos-casinos-online/`
- `/2025/02/09/spin-casino-bono-sin-depósito-50-giros-gratis-2025/`
- `/2025/02/09/spinsamba-casino-codigo-promocional-y-bonus-code/`

**Oleada 2 — 20 de abril de 2026**
- `/2026/04/20/bono-slots-casino/`
- `/2026/04/20/casinos-con-bonos-gratis-por-registro/`
- `/2026/04/20/casino-que-regalan-dinero-sin-deposito-españa/`
- `/2026/04/20/marca-apuestas-casino-código-exclusivo-bono-sin-depósito-ES/`
- `/2026/04/20/mejor-casino-online-barcelona/`
- `/2026/04/20/n1-casino-55-tiradas-gratis-sin-depósito-bono-ES/`

**Indicador de volumen:** una de las entradas es accesible como `?p=34131`. En WordPress ese número es el ID de la entrada. Un sitio de este negocio debería moverse en decenas de contenidos, no en 34.000: el ID delata una publicación masiva automatizada.

Las URLs con estructura `/AAAA/MM/DD/slug/`, el parámetro `?p=`, y las páginas legales generadas confirman que **el sitio corre sobre WordPress** (inferencia sólida a partir de patrones de URL; conviene confirmarlo con acceso al panel).

Que existan dos oleadas separadas ~14 meses es el dato más relevante: **no fue un incidente puntual, fue una reinfección**. La puerta sigue abierta.

#### Por qué esto es grave aquí más que en otro sitio

| Frente | Impacto |
|---|---|
| **Reputación** | Marca infantil asociada a juego online. Un padre que busque el parque puede encontrar páginas de casino firmadas con el nombre del negocio. |
| **Legal** | Publicidad de juego en un dominio de marca dirigida a menores. La Ley 13/2011 del juego y el RD 958/2020 de comunicaciones comerciales restringen fuertemente esta publicidad, y la LSSICE atribuye responsabilidad al titular sobre el contenido que aloja. **No es asesoramiento jurídico: conviene consultarlo con un abogado.** |
| **SEO** | Riesgo de acción manual por "sitio pirateado", etiqueta *"Este sitio puede estar comprometido"* en resultados, desperdicio de rastreo y pérdida de posiciones en búsquedas locales. |
| **Seguridad y datos** | El vector sigue activo: caben redirecciones selectivas en móvil, malware y captura de los datos enviados por el formulario de contacto. Si se confirma acceso a datos personales, el RGPD (art. 33) obliga a notificar a la AEPD en 72 horas. |

#### Plan de remediación, en orden

1. **Copia forense completa** (ficheros + base de datos) antes de tocar nada. Si hay que denunciar o reclamar al hosting, es la prueba.
2. **Rotar todas las credenciales**: administradores de WordPress, FTP/SFTP, base de datos, panel de hosting, registrador del dominio y correos asociados.
3. **Revisar la lista de usuarios administradores** y eliminar los que no se reconozcan.
4. **Borrar las entradas de spam en bloque**, filtrando por las fechas de las dos oleadas y por autor.
5. **Localizar la puerta trasera**: ficheros PHP modificados o recientes, PHP dentro de `wp-content/uploads/`, `mu-plugins/`, tareas programadas de WP y código ofuscado (`eval(`, `base64_decode`). Si no hay capacidad interna, contratar limpieza profesional —es la opción sensata en este caso.
6. **Reinstalar núcleo, tema y plugins desde origen**; eliminar los inactivos y cualquier plugin o tema *nulled* (vector de entrada habitual).
7. **Devolver 410 Gone** (no 404) en las URLs de spam y pedir su **eliminación urgente en Google Search Console**.
8. **Search Console:** revisar *Problemas de seguridad* y *Acciones manuales*; solicitar revisión una vez limpio.
9. **Endurecer:** 2FA en administración, WAF, bloqueo de ejecución de PHP en `uploads`, actualizaciones automáticas, copias de seguridad fuera del servidor y monitorización de integridad de ficheros.

---

### H2 · ALTA — El title de la home desperdicia su mejor espacio

Actual: `Inicio | Tribu Parc Infantil - Tribu Parc Infantil`

La marca aparece **dos veces** y la palabra que ocupa la posición de más peso es "Inicio", que no la busca nadie. Es el patrón típico de WordPress cuando el título de la página ya incluye el nombre del sitio y la plantilla vuelve a añadirlo.

Propuesta: `Parque infantil cubierto en Palma con cafetería | Tribu`

Y una meta description que use lo que de verdad diferencia al negocio y hoy no se ve en buscadores: zonas separadas por edades, cocina casera, atención a alergias y celiaquía, cumpleaños, Camí dels Reis.

---

### H3 · ALTA — Datos de contacto inconsistentes entre fuentes

Circulan dos correos distintos para el mismo negocio: `info@tribuparcinfantil.com` en unas fichas y `parcinfantiltribu@gmail.com` en otras. El teléfono (635 88 88 33) y la dirección (Camí dels Reis 221, 07011 Palma) sí son consistentes.

Para SEO local conviene una única combinación de nombre, dirección, teléfono y correo, idéntica en la web, Google Business Profile y todos los directorios. Además, un correo del propio dominio transmite más solidez que un Gmail en una ficha de empresa.

---

### H4 · MEDIA — Hay una segunda web del negocio en funcionamiento

Existe `parcinfantiltribu.eatbu.com` operando en paralelo como web del negocio, con su propia carta e idioma inglés. Divide la autoridad del dominio, duplica información que envejece por separado y confunde a quien llega desde buscadores. Hay que elegir una sola web y redirigir o cerrar la otra.

---

### H5 · MEDIA — El nombre de la marca está fragmentado

El dominio y la web usan **"Tribu Parc Infantil"**; Instagram, Google y los directorios usan **"Parc infantil TRIBU"**. Unificar el orden de las palabras concentra las señales de marca en lugar de repartirlas.

---

### H6 · MEDIA — Los cumpleaños no tienen canal de reserva online

Los cumpleaños son el producto de mayor margen y, según las fuentes consultadas, la vía de contacto es WhatsApp o teléfono. Un formulario con fecha, número de niños, franja horaria y alergias captaría solicitudes fuera del horario de atención y ahorraría idas y vueltas.

---

### H7 · BAJA — Idioma único, en un mercado bilingüe y turístico

La web se presenta en español. Palma es un entorno bilingüe catalán/español con demanda turística añadida; la ficha alternativa de eatbu sí ofrece inglés. No hay evidencia de versiones en catalán o inglés ni de etiquetas `hreflang`. **Pendiente de confirmar con acceso al código.**

---

## Lo que ya está bien

- **Páginas legales publicadas**: aviso legal, política de privacidad y política de cookies, con textos que declaran adaptación al RGPD y a la LO 3/2018. Es una base que muchos negocios locales no tienen. *(Falta comprobar el comportamiento real del banner de cookies.)*
- **Reputación sólida**: 4,6 ★ sobre 361 opiniones.
- **Propuesta diferencial real**: cocina casera, formación específica en alergias y celiaquía, zonas separadas por franjas de edad. Nada de esto aparece hoy en el título ni en la descripción que ve el usuario en Google.

---

## Pendiente de auditar (bloqueado por red en esta sesión)

Requiere acceso directo al sitio o que el cliente facilite el HTML:

- Rendimiento y Core Web Vitals; peso y formato de las imágenes
- Accesibilidad: textos alternativos, contraste, foco de teclado, jerarquía de encabezados
- Comportamiento real en móvil
- Banner de cookies: si "Rechazar" está al mismo nivel que "Aceptar", como exige la guía de la AEPD
- Formularios: campos, base legal, casilla de consentimiento
- Cabeceras de seguridad, certificado y redirección a HTTPS
- Versiones de WordPress, tema y plugins
- `sitemap.xml`, `robots.txt` y enlaces rotos

---

## Prioridades

| # | Acción | Plazo |
|---|---|---|
| 1 | Copia forense y rotación de credenciales | Inmediato |
| 2 | Limpieza del spam y cierre de la puerta trasera | Esta semana |
| 3 | 410 en URLs de spam + Search Console | Tras la limpieza |
| 4 | Endurecimiento y copias de seguridad | Tras la limpieza |
| 5 | Title, meta description y NAP unificada | Después |
| 6 | Decidir web única y reserva de cumpleaños | Después |

---

## Fuentes

- [Inicio | Tribu Parc Infantil](https://www.tribuparcinfantil.com/) · [Carta](https://www.tribuparcinfantil.com/carta/) · [Aviso legal](https://www.tribuparcinfantil.com/aviso-legal/) · [Política de privacidad](https://www.tribuparcinfantil.com/politica-de-privacidad/) · [Política de cookies](https://www.tribuparcinfantil.com/politica-de-cookies/)
- [mallorca.com — ficha del parque](https://www.mallorca.com/es/directorio/empresa/parque-infantil-tribu-palma)
- [Parques de Bolas](https://parquesdebolas.es/directory/parc-infantil-tribu/) · [Saltopolix](https://saltopolix.com/places/parc-infantil-tribu/) · [LocalityBiz](https://localitybiz.es/23318850/parc-infantil-tribu-palma) · [Cylex](https://www.cylex.es/palma-de-mallorca/parc-infantil-tribu-14229820.html)
- [Instagram @tribu_parc.infantil](https://www.instagram.com/tribu_parc.infantil/?hl=es) · [Web alternativa en eatbu](https://parcinfantiltribu.eatbu.com/?lang=en)
