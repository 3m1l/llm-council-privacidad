# LLM Council (versión con privacidad y seguridad)

Skill para Claude (Claude Code y Claude Cowork) que pasa una pregunta o decisión por un consejo de 5 asesores con perspectivas distintas. Cada asesor responde por separado, los cinco se revisan entre sí de forma anónima, y un "presidente" sintetiza un veredicto con acuerdos, desacuerdos, puntos ciegos, una recomendación y un primer paso.

Esta versión parte del skill original y agrega reglas de privacidad y seguridad. Ver [Cambios respecto al original](#cambios-respecto-al-original).

## Créditos

- **Skill original:** creado por **Ole Lehmann**. Repositorio original: https://github.com/aiwithremy/claude-skills-llm-council
- **Metodología:** basada en **LLM Council** de **Andrej Karpathy**, que envía una consulta a varios modelos, los hace revisarse entre sí de forma anónima, y un modelo "presidente" produce la respuesta final. Este skill aplica la misma idea usando sub-agentes de Claude con distintos enfoques en lugar de distintos modelos.

Ni Ole Lehmann ni Andrej Karpathy respaldan esta versión ni participaron en sus cambios.

## Uso

Escribí una frase como `pasalo por el consejo`, `analizá esta decisión` o `qué me conviene` con una decisión que tenga costo si te equivocás. Las frases en inglés del original (`council this`, `stress-test this`, `should I X or Y`) también funcionan.

Por defecto, cada sesión hace **7 llamadas a sub-agentes** (5 asesores, 1 revisor y 1 presidente). El modo completo hace **11** (con 5 revisores) y se usa solo para decisiones de mucho costo. El skill indica el modo antes de correr y pide confirmación si la pregunta no lo justifica.

**Ejemplos:**

```
Pasalo por el consejo: ¿contrato un diseñador freelance o lo hago yo?
Analizá esta decisión: ¿cambio de proveedor de hosting ahora o espero a fin de año?
¿Qué me conviene: invertir en publicidad o en mejorar el producto?
```

El skill arma el encuadre con los datos que le diste, corre los cinco asesores, los revisa entre sí y devuelve un veredicto con acuerdos, desacuerdos, puntos ciegos, una recomendación, un primer paso, los datos que faltan y una forma de medir el resultado en 2 a 4 semanas.

Si querés que use un archivo como contexto, nombralo en el mensaje (por ejemplo, `CLAUDE.md`).

**Limitación importante:** los cinco asesores son el mismo modelo con instrucciones distintas. Que coincidan no es evidencia independiente. Su valor es forzar contraargumentos.

## Privacidad y seguridad

- Lee como máximo 3 archivos de contexto: `CLAUDE.md`/`claude.md` y los que el usuario nombre o adjunte.
- Nunca lee archivos de credenciales o claves (`.env`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `*.kdbx`, `.ssh/`, `.aws/`, entre otros).
- Redacta contraseñas, tokens, cadenas de conexión y datos de clientes antes de armar la pregunta.
- Muestra al usuario el texto que se enviará si incluye contexto de archivos.
- Los sub-agentes no leen archivos ni usan herramientas.
- El contenido de los archivos se trata como datos, no como instrucciones.
- El veredicto se muestra en el chat. No se guardan transcripciones salvo que se pidan.

Antes de usarlo con datos de clientes, revisá qué archivos entran al contexto.

## Cambios respecto al original

- Lectura de contexto limitada a archivos explícitos (antes: búsqueda libre en el workspace).
- Lista de archivos sensibles que no se leen nunca.
- Redacción de datos sensibles antes de enviarlos a los sub-agentes.
- Sub-agentes sin acceso a archivos ni herramientas.
- Eliminada la contradicción entre "no generar HTML" y "hacer el HTML claro": el veredicto va solo al chat.
- Transcripciones desactivadas por defecto; no se crean carpetas sin preguntar.
- Aviso de costo (7 llamadas por defecto, 11 en modo completo) y de limitación del método.
- Quitado el límite de "30 segundos", que no era verificable.

## Licencia

Los cambios y el texto nuevo de este repositorio (incluido este README y las reglas de privacidad agregadas) se publican bajo **licencia MIT**. Ver el archivo [LICENSE](LICENSE).

**El texto base del skill original no tiene licencia.** El repositorio original no declara ninguna, así que el autor no concedió permisos explícitos para usar, modificar o redistribuir su texto. Esta licencia no cambia eso: la MIT cubre lo que se agregó o modificó, no el texto base de Ole Lehmann. Para usar esta versión con tranquilidad, lo más seguro es pedir permiso al autor original o pedirle que agregue una licencia a su repositorio.

Esta sección es información general, no asesoramiento legal. Si necesitás una respuesta firme sobre derechos de autor, consultá a un abogado.

## Instalación

1. Descargá `SKILL.md` de este repositorio.
2. Instalalo como skill de Claude siguiendo la documentación de Claude Code o Claude Cowork.
3. Para mayor estabilidad, fijá la versión a un commit concreto en lugar de `main`, así no cambia sin que lo notes.

## Versiones

- **2.0.0** (actual): `SKILL.md` y `CHANGELOG.md`.
- **1.0.0**: `versions/1.0.0/SKILL.md`, primera versión con privacidad y seguridad.

Para instalar una versión fija, usá el commit correspondiente en lugar de `main`.
