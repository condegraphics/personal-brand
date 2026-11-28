# Personal Brand

Demo front-end de una tarjeta digital profesional B2B para **Personal Brand Bard**, con campaña visual Black Friday.

## Qué incluye

- Tarjeta profesional responsive basada en la referencia visual original.
- Tipografía Graphik cargada desde CDN.
- Banner superior de Black Friday con oferta placeholder editable: `30% de descuento en todo`.
- Cuenta atrás visual HTML/CSS hasta el 1 de diciembre a las 23:59.
- Sección responsive de ofertas destacadas.
- Interacciones nativas sin JavaScript propio: enlaces de email, teléfono, WhatsApp, LinkedIn, vCard y `<details>` para compartir.
- Assets visuales exportados localmente en `client/public/assets/` para que el proyecto sea portable y editable desde GitHub.

## Estructura principal

```text
client/
├── index.html                 # Markup principal y contenido editable
├── public/assets/             # Imágenes, iconos y SVG locales
└── src/index.css              # Tokens, layout responsive, estados y animaciones
ideas.md                       # Dirección visual y especificaciones de la demo
package.json                   # Scripts y dependencias del proyecto
```

## Edición rápida

### Cambiar la oferta

Editar el bloque `.bf-banner` en `client/index.html`. La frase principal aparece como:

```html
30% de descuento en todo
```

También se puede actualizar la fecha de vigencia y el texto de la sección `#ofertas`.

### Cambiar la cuenta atrás

La demo mantiene la restricción original de no utilizar JavaScript propio. Por eso los valores del contador son visuales y editables directamente en `client/index.html` dentro de `.bf-countdown__grid`. Para una cuenta atrás sincronizada con la hora real será necesario habilitar JavaScript mínimo o conectar un servicio externo.

### Cambiar datos de contacto

Editar nombre, cargo, email, teléfono, LinkedIn, sitio, ubicación y el enlace vCard dentro de `client/index.html`.

### Cambiar imágenes e iconos

Reemplazar los archivos dentro de `client/public/assets/` conservando los nombres actuales, o actualizar las rutas `/assets/...` del HTML.

## Desarrollo local

```bash
pnpm install
pnpm dev
```

Para validar la compilación de producción:

```bash
pnpm build
```

## Estado actual

Esta versión es una demo visual. Los datos, imágenes de perfil, marca de referencia y textos comerciales deben reemplazarse por los activos definitivos de Personal Brand antes de una publicación comercial.
