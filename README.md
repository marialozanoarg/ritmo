# Ritmo

Aplicación web de entrenamiento sin servidor ni dependencias. Incluye perfiles locales de Claudia y María, planificación semanal de 1 a 4 días, fichas, registros por serie, historial, tendencias y copias JSON.

## Ejecutar en el ordenador

En esta carpeta ejecuta `python3 -m http.server 8000` y abre http://localhost:8000. No abras `index.html` directamente: el modo sin conexión necesita un servidor web.

## Publicar para el móvil

Sube **el contenido de esta carpeta** a cualquier alojamiento de sitios estáticos con HTTPS (por ejemplo, GitHub Pages, Netlify o Cloudflare Pages). Conserva todos los archivos juntos. Abre la URL HTTPS resultante en el móvil y visita la app una vez con conexión. Este proyecto no está publicado automáticamente.

- iPhone: en Safari, pulsa Compartir → Añadir a pantalla de inicio → Añadir.
- Android: en Chrome, pulsa ⋮ → Instalar aplicación o Añadir a pantalla de inicio. El texto depende de la versión.

El service worker guarda los archivos necesarios después de la primera visita. Al actualizar la aplicación, cambia el nombre de la caché en `sw.js` para activar una nueva versión. El modo privado, los ajustes del navegador y la disponibilidad de almacenamiento pueden afectar al funcionamiento sin conexión.

## Privacidad y datos

Todo se almacena localmente en el navegador; no hay cuenta, sincronización ni copia automática. Los datos pueden perderse al borrar los datos del sitio, cambiar de navegador/dispositivo o por políticas del sistema. Exporta copias JSON desde Ajustes y guárdalas en un lugar seguro. Importar sustituye todos los datos existentes. Los perfiles no están protegidos por contraseña.

## Planificación

Selecciona hasta cuatro días por semana. Con cuatro se asignan dos sesiones inferiores y dos superiores, intentando separar las inferiores; con tres, dos híbridas de prioridad glúteos y una superior; con uno o dos, cuerpo completo. Una semana de días consecutivos puede limitar la recuperación: modifica los días o reduce la carga si hace falta. Se proponen rangos, no pesos basados en estatura ni peso corporal. Las dos primeras semanas al aumentar frecuencia, mantén cargas conocidas y 2–3 repeticiones en reserva (RIR).

Los dibujos son esquemas originales orientativos, no demostraciones anatómicas exactas. Si un movimiento causa dolor, detente y pide orientación profesional.

## Versión 2

Inicio muestra un calendario mensual por perfil. Los días realizados incluyen los registros individuales de la primera versión. Las sesiones nuevas se guardan por ejercicio y como sesión completa, con sus series reales y fecha local. Los borradores del entrenamiento se guardan automáticamente en el mismo almacenamiento local; al volver, aparece «Continuar entrenamiento». La versión corta enseña los tres ejercicios principales y cualquier otro que ya tenga series guardadas.

La ficha y la sesión en curso muestran alternativas del catálogo, con material y diferencias. «Cambiar solo hoy» afecta al borrador activo; «Cambiar en mi rutina» también cambia las futuras sesiones de ese perfil. El historial de cada ejercicio se mantiene separado. En Ajustes se pueden elegir material, días habituales y restaurar cambios de rutina. Las copias JSON de versión 1 siguen importándose; las nuevas son versión 2 e incluyen preferencias, sesiones y borradores.

Para publicar en GitHub Pages: crea un repositorio, sube todos los archivos de esta carpeta a la raíz (incluidos iconos y `sw.js`), activa Pages desde la rama principal y abre la URL HTTPS que GitHub muestre. Una URL `localhost` solo funciona en el ordenador que esté ejecutando el servidor. Tras publicar una nueva versión, abre la web con conexión para que el iPhone descargue la caché `ritmo-shell-v2`.

La fecha de una sesión en curso puede corregirse antes de finalizarla; el calendario utiliza esa fecha local. Al editar la fecha de un ejercicio que pertenece a una sesión, se mueve también la fecha de los demás ejercicios de esa sesión para mantener el registro agrupado.
