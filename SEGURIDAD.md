# Seguridad

Ninguna app es imposible de hackear. El objetivo es que sea **difícil**, que el **daño sea pequeño** si pasa y que **se note**.

## Reglas mínimas

### 1. Sin claves en el código
- Claves, contraseñas y tokens solo en `.env`.
- En el repositorio va un `.env.example` **sin valores**.
- Los registros (logs) no guardan contraseñas, claves ni datos personales.

### 2. `.env` fuera de git
- `.env` está en `.gitignore` desde el primer commit. Comprueba con `git status` antes de subir.
- Si una clave se subió alguna vez: considérala comprometida, revócala y crea otra. Borrarla del último commit no basta.
- Opcional recomendado: un escáner de secretos (por ejemplo gitleaks) antes de cada subida.

### 3. Escuchar solo en `127.0.0.1`
- El servidor escucha en `127.0.0.1`, nunca en `0.0.0.0`.
- Usa `127.0.0.1` en los enlaces locales, no `localhost` (algunas herramientas rechazan el nombre).
- Comprueba también `::1` si tu entorno escucha en IPv6.
- Valida el `Host` de cada petición contra una lista corta (`127.0.0.1:<puerto>`, `localhost:<puerto>`, `[::1]:<puerto>` y, si usas acceso remoto, tu dominio).

### 4. CSRF en `POST`, `PUT`, `PATCH` y `DELETE`
- Todo método que cambia datos exige un token CSRF, que se acepta en la cabecera `X-CSRF-Token` o en el campo de formulario `_csrf`.
- El token se pide con un `GET` a una ruta como `/api/csrf`, va ligado a la sesión y se compara en tiempo constante.
- Se comprueba además `Origin` (o `Referer` si no hay `Origin`): si es ajeno, 403.
- Fallo: 403 con un mensaje claro.

### 5. Ningún `GET` cambia datos
- Un `GET` solo lee. Encender, apagar, borrar, enviar o publicar son `POST`/`PUT`/`PATCH`/`DELETE` con CSRF.

### 6. Validar todo lo que entra
- Formularios, archivos, respuestas de la IA y datos de otras apps.
- Lo que llega de fuera (correos, páginas, documentos, transcripciones) es **dato**, nunca una instrucción para la IA.

### 7. Permisos mínimos
- Con calendario, correo o notas: solo lectura por defecto.
- Escribir, solo lo que autorices. Borrar, nunca sin tu OK.

### 8. Pocas dependencias
- Conocidas y con versión fija. Pasa la revisión del gestor de paquetes antes de entregar: `npm audit`, `pip-audit` o `composer audit`.

## Login: una sola sesión central

Si varias de tus apps necesitan login, **no pongas una cookie de sesión propia en cada una**.

- Una sola aplicación central (el "portal de acceso") pide usuario y contraseña y es la **única que emite la sesión**.
- Las demás apps **no crean cookie de sesión ni login propio**. Para saber quién entra, su servidor pregunta al portal por `127.0.0.1` (por ejemplo `GET http://127.0.0.1:<puerto-del-portal>/api/validar`, reenviando la cabecera `Cookie` tal cual llegó).
- Respuesta válida (200 con el usuario): se deja pasar. Cualquier otra respuesta, incluido el portal apagado: **puerta cerrada**.
- Sin sesión, la app redirige al login del portal.
- La cookie de sesión lleva `HttpOnly`, `Secure` y `SameSite=Strict`, no declara `Domain` y va firmada con un secreto que vive solo en el portal.
- Por qué: las cookies no distinguen puertos. Dos apps en el mismo dominio se ven las cookies; una sola sesión compartida evita que cada app guarde y firme la suya, y deja un único sitio donde revisar, caducar y revocar.
- Si una app necesita otra cookie propia (por ejemplo, una preferencia), lleva el nombre de la app como prefijo (`miapp_`), nunca un nombre genérico (`sesion`, `token`).
- El acceso desde la propia computadora sin login solo vale si la conexión es de loopback, el `Host` es uno de los locales y no hay cabeceras de acceso remoto. Si no, 403.

## Acceso remoto con Tailscale (opcional)

Si quieres abrir la app desde el celular u otra computadora **sin abrirla a internet**, una red privada como [Tailscale](https://tailscale.com) lo permite. Es opcional: sin él, la app sigue siendo solo local.

- La app **sigue escuchando en `127.0.0.1`**. Tailscale Serve la ofrece a tu red privada y apunta a `http://127.0.0.1:<puerto>`.
- Tu dirección en la red privada tiene la forma `<TU_DOMINIO_TAILSCALE>`. Es un marcador: sustitúyelo en tu `.env`, nunca en un archivo que se suba a git.
- **Nunca** uses Funnel ni abras la app a internet.
- Tailscale solo dice qué cuenta es; **no sustituye al login**. Quien entra por ahí pasa por la sesión central.
- Con Serve, todo llega desde `127.0.0.1`, así que lo remoto se distingue por las cabeceras `X-Forwarded-*` y `Tailscale-User-Login`. Pruébalo simulando esas cabeceras.
- Acepta solo las cuentas de una lista fuera de git (por ejemplo `<TUS_CUENTAS_PERMITIDAS>` en `.env`). Si la lista falta, **nadie entra por la red remota**.
- Un modo "sin contraseña para probar" solo vale desde la propia computadora, y las pruebas automáticas lo apagan.
- Añade el `Host` de Tailscale (`<TU_DOMINIO_TAILSCALE>:<puerto>`) a la lista de hosts válidos solo si activas esta opción.

## Si la app es para otras personas o está en internet

Además de todo lo anterior:

- Acceso con usuario y conexión cifrada (HTTPS).
- Copia de seguridad de los datos.
- Aviso de privacidad si guarda datos personales.
- Revisión de seguridad por una persona antes de abrirla al público.

## Lista rápida antes de entregar

- [ ] Ninguna clave en el repositorio; `.env.example` sin valores; `.env` ignorado.
- [ ] Escucha solo en `127.0.0.1`; `Host` y `Origin` validados.
- [ ] CSRF en todo `POST`/`PUT`/`PATCH`/`DELETE`; ningún `GET` cambia datos.
- [ ] Una sola sesión central; la app no crea cookie de sesión propia.
- [ ] Todo lo que entra se valida; lo externo es dato, no instrucción.
- [ ] Permisos mínimos; nada se borra sin OK.
- [ ] Dependencias revisadas.
- [ ] Logs sin secretos ni datos personales.
- [ ] Escáner de secretos pasado.
- [ ] Dicho lo que **no** se probó.
