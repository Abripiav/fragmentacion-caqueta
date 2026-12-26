# Visor de fragmentación ecológica · Caquetá

Aplicación web para consultar la dinámica de la fragmentación ecológica del paisaje en Caquetá (Colombia), con productos FAD, MESH y FOS Change para el periodo 2012–2026.

## Publicación

El sitio se publicará mediante GitHub Pages desde la rama `main` y la carpeta raíz del repositorio.

La aplicación debe quedar en `index.html`. Los recursos web que se autorice divulgar (por ejemplo, teselas PNG, GeoJSON y tablas de consulta) deben ubicarse en rutas relativas dentro del repositorio y estar referenciados de forma consistente desde el código.

## Estructura prevista

```text
/
├── index.html
├── .nojekyll
├── README.md
├── output/
│   └── xyz/
│       ├── fad/
│       ├── mesh/
│       └── fos_change/
├── data/
│   ├── vector/
│   └── tables/
└── assets/
```

La estructura es orientativa. Se ajustará a las rutas reales que use el visor antes de publicar.

## Protección de información

Este repositorio es **público**. Solo deben incorporarse productos derivados que se haya autorizado divulgar. No subir rásteres originales, insumos confidenciales, archivos de procesamiento, tablas internas ni información restringida.

Las teselas e información servidas por una página pública pueden ser descargadas por sus visitantes. La privacidad del repositorio de origen no vuelve privados los recursos que el navegador necesita para representar el mapa.

## Desarrollo local

Abrir `index.html` mediante un servidor HTTP local para probar las rutas de datos y la carga de teselas. No usar rutas absolutas de Windows en la aplicación publicada.
