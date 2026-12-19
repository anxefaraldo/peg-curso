# Recursos

Referencias para todo el curso. Las lecturas y materiales específicos de cada tema se enlazarán en su sesión.

## Sitios de referencia

- El sitio oficial de Pd es [puredata.info](https://puredata.info/), donde puedes descargar las últimas versiones y acceder a documentación, tutoriales, referencias y guías de programación. Merece la pena visitar las subpáginas [documentation](https://puredata.info/docs) y [tutorials](https://puredata.info/docs/tutorials).
- Cuando te quedes atascada, puedes consultar el [Pure Data forum~](https://forum.pdpatchrepo.info/) y el [GitHub de Pure Data](https://github.com/pure-data).
- Puedes encontrar todo tipo de patches en [Patchstorage](https://patchstorage.com/platform/pd-vanilla/).
- La ayuda incluida (*Ayuda > Ayuda Pd*) contiene una introducción a Pd y a sus principios de programación. **Recomiendo especialmente leer su capítulo 2.**

## Utilidades

[Descarga las utilidades del curso (zip)](patches/peg-utilidades.zip). De momento, `grabadora~`: graba en wav lo que suena en Pd, en mono o estéreo y a 16, 24 o 32 bits. Úsala para las grabaciones de tus encargos.

## Para seguir por tu cuenta

plugdata trae dos fuentes de aprendizaje independientes, sin instalar nada más y sin salir del programa. Las dos se abren desde el navegador de la ayuda.

- **La documentación de Pd** (`2.control.examples`, `3.audio.examples`…). Escrita por Miller Puckette, solo con objetos de vanilla y muy breve: cada ejemplo enseña una idea con lo mínimo. Acompaña a su libro, *The Theory and Technique of Electronic Music*.
- **El *Live Electronics Tutorial* de Alexandre Porres** (`12.live-electronics-tutorial`, en inglés; también [en GitHub](https://github.com/porres/Live-Electronics-Tutorial)). Más amplio y más explicado: va de lo básico al procesado espectral. Se apoya en ELSE, la biblioteca del mismo autor que viene con plugdata, así que a menudo resuelve en un objeto lo que en clase construimos a mano. Úsalo para ver otra manera de hacerlo, después de haber entendido la nuestra.


| Sesión | Documentación de Pd | Live Electronics Tutorial |
|---|---|---|
| [S1](sesiones/s1.md) · Lógica | `2.control.examples` 01–11, 17 | *Pd Quickstart* · *Intervals-Tuning* · *MIDI* |
| [S2](sesiones/s2.md) · MIDI y tiempo | `2.control.examples` 15–16, 18–19, 23–24 · `3.audio.examples` A01–A06, D01–D02, C01 | *Sequencing* · *clock.metronome* · *Oscillators* · *Lines* · *Envelopes* |
| [S3](sesiones/s3.md) · Sonido grabado | `3.audio.examples` B01–B04, B07–B12, B15–B16, C05 | *Sampling(buffer)* · *Fade.in.out* · *SampleRate* |
| [S4](sesiones/s4.md) · Delay y filtros | `3.audio.examples` G01–G03, G05–G09, H01–H05, H15 | *Delay(Ring-Buffer)* · *Filters.types* · *Reverberation* · *Karplus-Strong* |
| [S5](sesiones/s5.md) · Distorsión y modulación | `3.audio.examples` E01–E02, E05–E06, E08–E10, C02, F04 | *Modulation.Synthesis* · *Waveshaping* · *Dynamics* · *Band.Limited* |
| [S6](sesiones/s6.md) · Aditiva | `2.control.examples` 12–14 · `3.audio.examples` A07–A08, D07–D09, D13 | *Additive.Synthesis* · *Wavetable* · *Beatings* · *Subpatch-Abstraction* |


## Bibliografía

- Miller Puckette, [*The Theory and Technique of Electronic Music*](http://msp.ucsd.edu/techniques.htm). Libro fundamental sobre sonido digital. Aunque es matemáticamente exigente, todos sus ejemplos se corresponden con los ejemplos de programación incluidos en la ayuda de Pd (*Ayuda > Navegador > Pure Data > 3.audio.examples*). Es una buena manera de profundizar en técnicas de audio concretas.
- Johannes Kreidler, [*Loadbang: Programming Electronic Music in Pd*](http://pd-tutorial.com/). Manual muy accesible, disponible gratuitamente en inglés, alemán y español. Se centra en la descripción de varias técnicas de síntesis.
- Andy Farnell (2010), [*Designing Sound*](https://mitpress.mit.edu/9780262014410/designing-sound/). Tratado de audio procedimental basado en Pd: física y teoría del sonido digital, introducción a Pd y diseño de sonido. Todos los patches están disponibles en la [web del libro](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/8375/designing_sound.zip/index.html) en el MIT.

## Tutoriales

- Los [tutoriales sobre Pd](https://www.youtube.com/watch?v=rtgGol-I4gA&list=PL12DC9A161D8DC5DC&index=2&t=0s) de Rafael Hernández presentan tanto conocimientos básicos como temas avanzados; incluso enseñan a [crear tus propios externos de Pd en C](https://www.youtube.com/watch?v=QjLKhQ_QIcc&list=UU-RatzHn1ukuuINLqnbBYeg). Se centran en control y MIDI.
- Los [Rich Synthesis PureData Tutorials](https://reallyusefulplugins.tumblr.com/richsynthesis) de Really Useful Plugins: 18 tutoriales en vídeo sobre técnicas de síntesis medias y avanzadas, con patches descargables.
- [Learning Synthesis with Pure Data](https://www.youtube.com/playlist?list=PLQpnOqsrcBuq3JVvn4nQP90jv_rAs2cDQ), de Lawrence W. Moore: otra serie para familiarizarse con distintas técnicas de síntesis.
- Vídeos [MUS171](http://pd-la.info/pd-media/miller-puckette-mus171-videos/): 20 vídeos de la clase de Miller Puckette en la UCSD (2011), desde lo más básico hasta filtros y procesamiento de imagen con GEM.
