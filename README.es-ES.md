

![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Plantilla de Proyecto Verilog de Tiny Tapeout

- [Lee la documentación del proyecto](docs/info.md)

## ¿Qué es Tiny Tapeout?

Tiny Tapeout es un proyecto educativo que tiene como objetivo facilitar y abaratar más que nunca la fabricación de tus diseños digitales y analógicos en un chip real.

Para obtener más información y comenzar, visita https://tinytapeout.com.

## Configura tu proyecto Verilog

1. Agrega tus archivos Verilog a la carpeta `src`.
2. Edita el archivo [info.yaml](info.yaml) y actualiza la información sobre tu proyecto, prestando especial atención a las propiedades `source_files` y `top_module`. Si estás actualizando un proyecto existente de Tiny Tapeout, consulta nuestra [herramienta en línea de migración de info.yaml](https://tinytapeout.github.io/tt-yaml-upgrade-tool/).
3. Edita [docs/info.md](docs/info.md) y agrega una descripción de tu proyecto.
4. Adapta el banco de pruebas (testbench) a tu diseño. Consulta [test/README.md](test/README.md) para obtener más información.

La acción de GitHub generará automáticamente los archivos ASIC utilizando [OpenLane](https://www.zerotoasiccourse.com/terminology/openlane/).

## Habilita las acciones de GitHub para generar la página de resultados

- [Habilitar GitHub Pages](https://tinytapeout.com/faq/#my-github-action-is-failing-on-the-pages-part)

## Recursos

- [Preguntas frecuentes (FAQ)](https://tinytapeout.com/faq/)
- [Clases de diseño digital](https://tinytapeout.com/digital_design/)
- [Aprende cómo funcionan los semiconductores](https://tinytapeout.com/siliwiz/)
- [Únete a la comunidad](https://tinytapeout.com/discord)
- [Genera tu diseño localmente](https://www.tinytapeout.com/guides/local-hardening/)

## ¿Qué sigue?

- [Envía tu diseño para el próximo shuttle](https://app.tinytapeout.com/).
- Edita [este README](README.md) y explica tu diseño, cómo funciona y cómo ponerlo a prueba.
- Comparte tu proyecto en la red social que prefieras:
  - LinkedIn [#tinytapeout](https://www.linkedin.com/search/results/content/?keywords=%23tinytapeout) [@TinyTapeout](https://www.linkedin.com/company/100708654/)
  - Mastodon [#tinytapeout](https://chaos.social/tags/tinytapeout) [@matthewvenn](https://chaos.social/@matthewvenn)
  - X (anteriormente Twitter) [#tinytapeout](https://twitter.com/hashtag/tinytapeout) [@tinytapeout](https://twitter.com/tinytapeout)
