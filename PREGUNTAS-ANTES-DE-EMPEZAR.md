# Preguntas antes de empezar

Contéstalas **antes** de que el asistente escriba código. Pídele que las haga de una vez, con un máximo de cinco bloques, y que no suponga nada que no hayas dicho. Las respuestas son la base de la estrategia (`docs/estrategia.md` en tu app).

## Las cinco preguntas

1. **¿Para ti o para otra persona?**
   - Si es para otra: ¿quién la va a usar y con qué marca o estilo?
   - Si es para ti: ¿qué estilo visual te gusta? ¿Muestra mucha información (tablas, estados) o poca?
   - ¿Es privada o la van a usar clientes? Una app para clientes necesita además usuario, HTTPS, copia de seguridad y revisión de seguridad.
2. **¿Qué problema resuelve y qué tiene que salir al final?** Una frase para el problema y una para el resultado esperado.
3. **¿Quién la usa y en qué dispositivo?** Computadora, celular o los dos; si es de uso diario y corto o de procesos largos.
4. **¿Qué datos toca y con qué se conecta?** ¿Hay datos personales o de trabajo? ¿Se conecta con calendario, correo, notas u otras apps? Por defecto, solo lectura; escribir solo lo que autorices; borrar, nunca sin tu OK.
5. **¿Dónde vive y lleva IA?** Solo tu computadora, tu red privada o internet. Si lleva IA: ¿con qué modelo hacemos la estrategia y cuál usará la app?

## Después de las respuestas

- El asistente escribe la **estrategia** en la carpeta de la app. Lleva: problema y resultado; quién la usa y dónde; qué hace y qué no; pantallas y recorrido; datos, conexiones y permisos; dónde se aloja y con qué lenguaje; capa de IA; estilo visual; riesgos; fases, empezando por una versión mínima.
- El tamaño va con la app: una herramienta pequeña cabe en una página.
- **No se programa hasta que apruebes la estrategia.** Si algo la cambia durante el desarrollo, se para, se actualiza el documento con tu OK y se sigue.

## Preguntas de apoyo

### Lenguaje y alojamiento
- ¿Qué admite el sitio donde va a vivir? (Un alojamiento web compartido suele admitir solo PHP o páginas estáticas; Node y Python piden tu computadora u otro servidor.)
- Un solo lenguaje por app, salvo motivo escrito en la estrategia.
- Si la app lleva IA y va a un alojamiento web, la clave del modelo se queda en el servidor, nunca en el JavaScript del navegador.

### Estilo y pantallas
- **Modo completo** (procesos de varios pasos, estados, tareas largas, varias apps que se pasan datos) o **modo ligero** (uso diario y corto, pocas pantallas, sobre todo en celular).
- Principios válidos desde la primera pantalla: lo importante arriba; una pantalla, una tarea; botones con verbo ("Aprobar", "Exportar"); siempre se ve el estado de cada cosa; lo que borra, publica o gasta pide confirmación; los errores dicen qué pasó y qué hacer; lo que tarda muestra el avance.
- Avisa al asistente si hay una guía de estilo previa. No debe inventar soluciones gráficas sin consultarte.

### IA sin proveedor fijo
- ¿Puedes cambiar de modelo tocando solo `.env`? (`LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`.)
- ¿Funciona la app sin IA y sin clave, aunque sea a mano?
- ¿Hay un límite de llamadas o de gasto, y se ve cuánto se lleva?
- La IA propone; no escribe sobre tus datos buenos sin tu OK.

### Accesibilidad
- Contraste mínimo 4,5 a 1 en texto normal; todo se usa con teclado; cada campo con su etiqueta; el color nunca es la única señal; funciona en celular y se puede ampliar al 200 %.

### Carpetas
- Decide una carpeta raíz para tus apps y apunta las rutas en `config/rutas.json` (a partir del ejemplo), no repartidas por el código.
