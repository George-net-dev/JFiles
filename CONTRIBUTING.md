# 🤝 Cómo contribuir a JFile

¡Hola! Soy **Samik**, el creador de JFile. 

JFile es un proyecto que empecé a los 12 años y estoy muy emocionado de que quieras ayudar. Si eres desarrollador, diseñador o simplemente alguien que sabe inglés, ¡tu ayuda es bienvenida!

Aquí tienes las reglas básicas para que no nos pisemos el código.

️## ¿Cómo puedo ayudar?

1. **Reportando Bugs**: Si la app se cierra o falla, abre un *Issue* en la pestaña de "Issues". Explica qué pasó, en qué móvil lo probaste y qué estabas intentando hacer.
2. **Sugiriendo Ideas**: Si tienes una idea genial para una nueva función (como la integración con más IAs), abre un *Issue* y lo discutimos.
3. **Traduciendo**: Actualmente la app está en español. Si quieres traducirla al inglés, ¡avísame!
4. **Escribiendo Código**: Si sabes Java o Kotlin, puedes ayudar a arreglar errores o implementar mejoras.

## Entorno de Desarrollo (Importante)

JFile fue creado originalmente con **Sketchware Pro** y usa **Java 7**. 
* Si vas a escribir código, trata de no usar funciones modernas de Java 11 (como `var` o `Streams`) porque el compilador de Sketchware se rompe.
* Usa `StringBuilder` en lugar de concatenaciones raras en bucles.
* El código debe seguir el estilo clásico de Java (sin lambdas).

## El flujo de trabajo (GitHub)

Si quieres escribir código, sigue estos pasos:

1. Haz un **Fork** de este repositorio.
2. Crea una nueva rama (`git checkout -b feature/nueva-funcion`).
3. Haz tus cambios y haz un **Commit** (`git commit -m 'Añadida función X'`).
4. Sube tus cambios a tu Fork (`git push origin feature/nueva-funcion`).
5. Abre un **Pull Request** (PR) explicando qué has cambiado.

## Reglas de Oro

* **No modifiques la Licencia**: Este proyecto usa la *Cordova License v1.0*.
* **No subas archivos basura**: Si añades imágenes para el README, ponlas en la carpeta `md-images/`.
* **Sé respetuoso**: Acepto críticas y sugerencias, pero siempre con buenos modales.

¡Gracias por querer formar parte de Cordova! 