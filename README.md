# Casa en Orden

App para organizar la limpieza y el orden del departamento de a poquito, sin volverse loca: cada día te dice qué hacer según el tiempo que tenés.

La app es una página HTML (`www/index.html`) empaquetada como APK de Android con [Capacitor](https://capacitorjs.com), igual que Fat-Ale.

## Qué hace

- **Mapa** (lo primero que se ve al abrir la app): el plano del departamento pintado igual que Hoy: amarillo si el ambiente tiene algo para hoy, rojo si hace rato que no se atiende y verde si no hay nada para hoy. Tocando un ambiente podés ponerlo **fuera de servicio** y deja de generar tareas.
- **Hoy**: las tareas del día, armadas según cuánto podés hacer ese día (oficina, en casa, finde o afuera). No se muestran tiempos: cada tarea es chica, mediana o grande, y las que hace rato no se hacen avisan que pueden llevar más. Lo que no hiciste pasa solo al día siguiente (o se reparte, si ese día no podés); en oficina pasa solo lo más urgente y el resto espera al próximo día en casa. La basura y lo de Milo entran siempre que les toque.

  Las primeras dos semanas las tareas van por **sectores completos**, para ponerse al día: pocos ambientes por día, cada uno con todo lo pendiente (si no entra entero, se termina al día siguiente). En oficina van solo tareas chicas y lo pesado queda para casa. Después van mezcladas, lo más atrasado primero. En **Ajustes → Cómo repartir las tareas** se elige el modo o se empiezan otras dos semanas.
- **Tocar el nombre de una tarea** muestra qué hacer con ella: ya la hice, la hizo otra persona, pasarla a mañana y más.
- **＋ Agregar tarea**: creás una tarea nueva, sumás una tarea a la lista de hoy, o anotás algo que hiciste (vos o quien te ayuda) aunque no te tocara, y el plan se recalcula.
- **Hoy no puedo**: con un toque, lo de hoy se reparte en los próximos días. También sirve para marcar varios días afuera (vacaciones).
- **Vienen visitas**: arma una lista corta con lo que más se nota (living, baño social, cocina y la entrada) para hoy o mañana, y deja el resto para otro día.
- **Aviso diario**: una notificación a la hora que elijas con lo que toca ese día; si ya terminaste, no avisa. Se activa en Ajustes (Android pide permiso para notificaciones). Al tocarla se abre Hoy.
- **Días anteriores**: tocando un día de la racha se ve qué se hizo y qué quedó sin hacer.
- **Semana**: los próximos 7 días (cada día se achica o agranda al tocarlo, y lo ya hecho hoy queda tachado) y la **limpieza profunda** de la semana, que rota de ambiente.
- **Milo**: peinarlo y cepillarle los dientes 3 veces por semana, lavar su cama, juguetes y comedero, y un interruptor de **época de muda**. Los paseos se muestran pero no restan tiempo.
- **Racha suave**: cuenta los días que hiciste algo, con un día libre por semana y sin contar los días afuera.
- **Ajustes**: un menú corto donde cada opción abre su pantalla: cuánto hacer por tipo de día, rotación de oficina de tres semanas (A, B, C), día de limpieza profunda, nombre de quien ayuda, todas las tareas (frecuencia, tamaño, agregar o apagar), copia de seguridad y **Empezar de cero**, que borra todo (lo hecho, las tareas propias y los ajustes) y deja la app como recién instalada.

Los días de oficina salen de la rotación cargada en Ajustes (semana A: martes y viernes; B: miércoles; C: lunes y jueves; la semana del 21/12/2026 es B). La app no lee Google Calendar: si un día cambia, se toca "Cambiar" en Hoy o el lápiz de ese día en Semana, y vale solo para ese día.

## Cómo se arma el APK

Cada vez que se sube un cambio a `main`, GitHub Actions arma el APK solo:

1. En la pestaña **Actions** esperá a que termine **Armar APK** (unos 5 minutos).
2. En **Releases** → **Casa en Orden (última versión)** descargá `Casa-en-Orden.apk` desde el celular.
3. Abrilo. Android va a pedir permiso para instalar apps de origen desconocido: aceptalo.

En los pull requests el workflow solo comprueba que el APK se arme, sin publicarlo.

## Actualizaciones desde la app

Al abrirla, la app se fija si hay una versión nueva en Releases:

- **Si solo cambió `www/index.html`**, baja la página nueva y se recarga sola.
- **Si cambió algo nativo** (plugins, ícono, firma, workflow), baja el APK y abre el instalador: hay que tocar **Instalar** y después **Abrir**.

Esto necesita que el repositorio sea **público**, porque la app consulta Releases sin iniciar sesión.

## Firma del APK

Android solo instala una versión nueva encima de la anterior si las dos tienen la misma firma. La llave está en `firma/debug.keystore` y el workflow la usa siempre. **No la borres ni la cambies**: si cambia, hay que desinstalar la app (y se pierden los datos).

## Datos

Se guardan solo en el celular. En **Ajustes → Copia de seguridad** podés guardar una copia en un archivo (Drive, WhatsApp, Archivos) y abrirla en otro celu, o copiarla como texto. Si pasan dos semanas sin guardar una, aparece un puntito en **Ajustes** hasta que la guardes. Si desinstalás la app, se borran.

## Ícono

Una casita con un tilde y destellos sobre verde petróleo, en `icono/`. Los SVG son los originales (`fg.svg` frente, `bg.svg` fondo, `c.svg` completo) y `icono/res` tiene los PNG para Android. El workflow los copia al proyecto Android antes de compilar.

## Armarlo en la compu (opcional)

Requiere Node 22, JDK 21 y Android SDK.

```bash
npm install
npx cap add android
npm run build:apk
```
