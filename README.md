# NOVA Browser — Releases

<p align="center">
  <strong>Actualizaciones oficiales de NOVA Browser</strong>
  <br>
  Descargas, versiones y notas de lanzamiento.
</p>

---

## Acerca de NOVA Browser

NOVA Browser es un navegador para Windows desarrollado con Rust, Slint y Microsoft WebView2.

Este repositorio está dedicado exclusivamente a distribuir las versiones oficiales del navegador y proporcionar la información necesaria para su sistema de actualización automática.

**Repositorio de distribución:**  
https://github.com/Alejandro-Sol0k/nova-browser-releases

## Descargas

Puedes encontrar las versiones disponibles en la sección:

[**GitHub Releases**](https://github.com/Alejandro-Sol0k/nova-browser-releases/releases)

Cada publicación incluye el instalador correspondiente y sus notas de lanzamiento.

## Actualizaciones automáticas

NOVA Browser utiliza un manifiesto JSON para comprobar si existen nuevas versiones.

**Archivo de actualización:** `latest.json`

URL pública:

https://raw.githubusercontent.com/Alejandro-Sol0k/nova-browser-releases/main/latest.json

El manifiesto contiene información como:

- Número de versión disponible.
- URL de descarga del instalador.
- Hash SHA-256 para verificar su integridad.
- Indicador de actualización obligatoria.
- Notas de lanzamiento.

## Estructura del repositorio

```text
nova-browser-releases/
├── latest.json
└── README.md
```

Los instaladores se distribuyen como archivos adjuntos de GitHub Releases.

## Versiones

| Versión | Estado |
|---|---|
| v0.2.0 | Primera versión publicada |

Consulta [GitHub Releases](https://github.com/Alejandro-Sol0k/nova-browser-releases/releases) para conocer las versiones disponibles.

## Seguridad

- Las descargas se distribuyen mediante GitHub Releases.
- El actualizador utiliza SHA-256 para verificar la integridad de los instaladores.
- Descarga NOVA únicamente desde este repositorio oficial.

## Información técnica

| Tecnología | Uso |
|---|---|
| Rust | Lógica principal |
| Slint | Interfaz gráfica |
| Microsoft WebView2 | Motor de navegación |
| Inno Setup | Instalador de Windows |
| GitHub Releases | Distribución de versiones |

## Código fuente

El repositorio de distribución está separado del código fuente de NOVA Browser.

## Licencia

Consulta los términos de distribución y licencia incluidos en el proyecto principal de NOVA Browser.

---

<p align="center">
  <strong>NOVA Browser</strong>
  <br>
  Navega a tu manera.
</p>
