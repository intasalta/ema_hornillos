# Estación Meteorológica Automática — Hornillos IPAF NOA (SIGA INTA)

Proyecto independiente listo para publicar en GitHub Pages con actualización automática cada 30 minutos desde el portal **SIGA INTA** (`https://siga.inta.gob.ar/`).

- **Estación:** Hornillos - IPAF NOA (`id: 488`, `idInterno: A872925`)
- **Ubicación:** Hornillos, Jujuy (`-23.66, -65.43, Altitud 2241 msnm`)
- **Modelo:** Nimbus THP (Termo-higro-pluviométrica + Suelo 10 cm + Horas de Frío)
- **Fuente oficial:** https://siga.inta.gob.ar/#/data
- **Serie histórica oficial (.xls):** https://siga.inta.gob.ar/document/series/A872925.xls

## Configuración en GitHub

1. Crear un repositorio en GitHub y subir el contenido completo de esta carpeta.
2. En **Settings → Pages**, habilitar **Deploy from a branch** (`main` / `root`).
3. En **Settings → Actions → General**, habilitar **Read and write permissions** en Workflow permissions.
4. El workflow `.github/workflows/actualizar_clima.yml` actualizará los datos cada 30 minutos automáticamente sin requerir claves ni secrets.
