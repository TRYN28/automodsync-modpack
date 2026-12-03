# automodsync-modpack

Repositorio central de distribución de modpacks para **AutoModSync**.

## Estructura
- `manifest.json`: Manifiesto versionado y firmado del modpack.
- `releases/`: Metadatos de releases (los `.jar` binarios se suben como assets en **GitHub Releases**, nunca al historial Git).
- `signatures/`: Clave pública de confianza y firmas digitales Ed25519.
- `metadata/`: Metadatos descriptivos del pack.
