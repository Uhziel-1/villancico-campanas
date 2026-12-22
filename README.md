# 🔔 04-navidad-villancico: Karaoke y Control de Tempo

Material de ensayo para la presentación navideña de Crediminka basada en *Villancico de las campanas (Carol of the Bells)*. Reúne el audio ligero descargado, la letra sincronizada y una aplicación web móvil (PWA offline) con resaltado discreto sílaba por sílaba calibrado a 161 BPM, contador de entrada `5-4-3-2-1`, control de velocidad sin alterar el tono y calibrador manual.

---

## 📂 Recursos del Ensayo

* 🎤 [index.html](./index.html) — Aplicación web móvil (PWA) con sílabas discretas calibradas, contador de entrada `5-4-3-2-1`, aviso de respiro final, compás 3/4, metrónomo opcional, bucle A-B y calibrador Tap-Sync.
* 🎵 [villancico.mp3](./villancico.mp3) — Pista de audio descargada en calidad ligera (96 kbps, ~1.35 MB) para ensayo local y móvil.
* 📄 [letra.txt](./letra.txt) — Letra completa copiada desde Descargas (`Villancico de las campanas (Carol Of The Bells).txt`).
* ⏱️ [villancico.es.vtt](./villancico.es.vtt) — Subtítulos con marcas de tiempo originales de YouTube usados como referencia de sincronización.
* 📱 [manifest.json](./manifest.json) — Manifiesto PWA para instalar la app en la pantalla de inicio del celular.
* ⚙️ [sw.js](./sw.js) — Service Worker para cachear la app y el audio y funcionar sin internet.
* 🎨 [icon.svg](./icon.svg) — Ícono vectorial de la aplicación instalada.

---

## 👥 Versión cuarteto

Abre `index.html` en la laptop: en pantallas anchas inicia en **modo escenario**, con la letra gigante arriba y una tarjeta por cantante abajo.

* **Voces:** botón para poner los nombres de los cuatro. Se guardan en ese navegador.
* **Con pista / Sin pista:** sin pista, la letra avanza en silencio para cantar a capela y empieza en la cuenta 5-4-3-2-1.
* **Ensayar:** elige una voz para resaltar solo su parte.
* **Dar nota:** hace sonar la nota de la próxima entrada (o las cuatro iniciales, en orden, si no hay una voz elegida).

| Tecla | Acción |
|---|---|
| Espacio | Empezar o pausar |
| ← / → | Retroceder o avanzar un compás |
| R | Reiniciar |
| N | Dar nota |
| F | Pantalla completa |
| E | Cambiar entre escenario y lista |

El reparto está en `PARTS`, dentro de `index.html`: `L` letra, `N` nota larga, `H` boca cerrada, `S` silencio, `A` aleluya. Los textos propios de una voz (el "aleluya" de la voz 3 y el din don a dos ritmos) están en `OWN`. Las entradas salen del espectrograma y del video de referencia; la sílaba "din/don" de las notas largas se dedujo por los labios.
