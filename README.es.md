# El mapa de una Galicia fortificada

[English](README.md) · **Español**

**[Leer el reportaje →](https://samuelcalseoane.github.io/castros_galicia/)**

Reportaje interactivo de periodismo de datos sobre los castros de Galicia, los poblados fortificados de la Edad del Hierro que marcaron el paisaje del noroeste peninsular durante casi mil años. Sitúa 50 enclaves en el mapa y explica cómo se defendían, cómo se habitaban y cómo cambiaron con la romanización.

## Contexto

Lo hice durante el Máster Universitario en Producción Periodística y Audiovisual de la Universidade da Coruña (MPXA, especialidad en Periodismo Avanzado Multiplataforma, 2025–2026), para la materia de periodismo de datos. El encargo era producir un reportaje de periodismo de datos. Me encargué de la pieza completa: documentación, recogida y verificación de datos, redacción, diseño visual y desarrollo.

Vengo de la ingeniería informática, así que construí la pieza desde cero en código en lugar de usar una herramienta de visualización. Cada elemento de la página es una decisión de diseño y editorial.

## Qué contiene

- **Mapa interactivo** de 50 castros sobre los límites provinciales de Galicia. 30 enclaves tienen ficha completa (localización, tipo de paisaje, cronología, descripción y fuente), que se abre al pulsar sobre ellos; otros 20 aparecen como puntos de contexto.
- **Patrones de asentamiento**: distribución por provincia y por paisaje (costa, ría, interior, montaña, urbano, santuario, gran citania).
- **Cronología** del modelo castreño desde la Edad del Hierro hasta los primeros siglos de nuestra era.
- **Anatomía del poblado**: diagrama de murallas, fosos, viviendas circulares y accesos.
- **Tres casos** a tres escalas distintas: Baroña (sobre el mar), Santa Trega (sobre la desembocadura del Miño) y San Cibrao de Las (gran citania de interior).
- **Fuentes y metodología** al final de la página.

## Datos y verificación

- Cada uno de los 50 enclaves lleva su propia fuente en el fichero de datos (`src/data/castros.ts`). Las principales son las fichas de Turismo de Galicia (27 enclaves) y OpenStreetMap (19), y para el resto, bibliografía arqueológica publicada y fuentes de turismo local.
- Las coordenadas se revisaron una a una. Cuando un dato no estaba bien establecido, la pieza usa la versión más prudente.
- Cartografía base y límites provinciales: Instituto Geográfico Nacional (IGN) y OpenStreetMap. Fotografías de Baroña, Santa Trega y San Cibrao de Las: Wikimedia Commons, con la atribución al pie de cada imagen.

## Decisiones editoriales

La primera versión se leía como un panel de datos: "este trabajo analiza la distribución…", "caso 01", etiquetas sin verbos, instrucciones de interfaz como "haz scroll". Reescribí los textos para que se leyeran como un reportaje:

- Títulos de sección que cuentan la historia en lugar de nombrar el formato.
- Pies de foto redactados como frases.
- Ninguna jerga de interfaz.
- El método explicado dentro del texto, no en un despiece técnico aparte.

El bloque "en colaboración con RUELA" es parte del ejercicio: simula un patrocinio editorial con RUELA, una app de descubrimiento de cultura local que es un proyecto mío. No es una colaboración comercial real.

## Tecnología

- React 19, TypeScript y Vite.
- D3 para el mapa y los gráficos, con los límites provinciales en GeoJSON.
- Módulos CSS, uno por componente.
- Despliegue automático en GitHub Pages con GitHub Actions en cada push a `main`.

```bash
npm ci
npm run dev      # desarrollo en local
npm run build    # versión de producción en dist/
```

## Estructura

```text
src/
  data/castros.ts         los 50 enclaves: coordenadas, tipo, cronología, descripción y fuente
  data/galicia.geojson    límites provinciales
  components/             un componente por sección del reportaje (mapa, cronología, diagrama, casos…)
public/assets/            fotografías y logotipos
.github/workflows/        compilación y despliegue en GitHub Pages
```
