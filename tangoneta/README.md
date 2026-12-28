# Tangoneta, por dentro

**Castellano** · [English](README.en.md)

Web en tres idiomas con inscripción online para un encuentro internacional de tango, y el panel desde el que se gestiona. **Los nombres, textos y datos de estos vídeos son inventados.**

**[Visitar la web](https://tangoneta.com)** · Angular 21 · TypeScript · Firebase

[Inscripciones](#inscripciones) · [Textos](#textos-en-tres-idiomas) · [Programa](#programa) · [Equipo](#equipo) · [Precios](#precios) · [La entrada](#la-entrada) · [Cómo funciona](#cómo-funciona-por-dentro)

---

## Inscripciones

Cada solicitud llega del formulario de la web. Se filtra por estado o por rol, se abre, se deja una **nota interna** y se marca como contestada, pagada o cancelada.

![Se filtran las solicitudes sin contestar, se abre una, se añade una nota y se marca como contestada](panel-inscripciones.gif)

---

## Textos en tres idiomas

Castellano, inglés e italiano se editan **juntos, en la misma pantalla**. Si falta una traducción, el panel lo dice.

![El panel avisa de que falta una traducción, se escribe y el aviso desaparece](panel-textos.gif)

---

## Programa

Al cambiar la fecha, **el nombre del día se corrige solo en los tres idiomas**.

![Se cambia la fecha de un día y su nombre pasa de viernes a jueves en los tres idiomas](panel-programa.gif)

---

## Equipo

Se añade gente y se cambia el orden con las flechas, tal como saldrá en la web.

![Se sube a una persona en la lista y se añade otra](panel-equipo.gif)

---

## Precios

Si alguien intenta salir con cambios sin guardar, **el panel le pregunta antes**.

![Se cambia un precio, se intenta salir y el panel avisa de que hay cambios sin guardar](panel-precios.gif)

---

## La entrada

El panel está en castellano y en italiano, porque lo usan personas de los dos países.

![Se cambia el idioma de la pantalla de entrada y se accede al panel](panel-entrar.gif)

---

## Cómo funciona por dentro

- **Los tres idiomas viven en un mismo documento.** Se guardan a la vez, así que ninguno se queda atrás sin que se note.
- **Cada inscripción se confirma sola.** Una función del servidor envía dos correos: uno a quien se apunta, en el idioma en que leyó la web, y otro a la organización. Si el de confirmación no sale, el panel lo señala en esa solicitud.
- **Cualquiera puede inscribirse, pero nadie de fuera puede leer las inscripciones.** Lo deciden las reglas de la base de datos, no la pantalla. También comprueban cada campo antes de aceptarlo.
- **Tener cuenta no basta para entrar.** Hay que estar en la lista de administradoras, y esa lista no se puede cambiar desde la web.
- **Quien solo visita la web no descarga el panel.** Su código se carga únicamente al entrar en él.

---

[← Volver a mi perfil](https://github.com/GusFDLPBarcelona)
