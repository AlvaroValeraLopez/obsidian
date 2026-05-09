# Obsidian Custom Configurations

Repositorio **plantilla** para guardar configuraciones personalizadas de [Obsidian](https://obsidian.md) (themes, snippets, ajustes) y poder reutilizarlas entre vaults o entre máquinas.

## Contenido

- [`themes/Light Blue/`](themes/Light%20Blue/) — theme custom **Light Blue**.

## Cómo usarlo

### Instalar un theme

Copia la carpeta del theme dentro de `.obsidian/themes/` de tu vault y actívalo desde **Settings → Appearance → Themes**.

```bash
cp -R "themes/Light Blue" /ruta/a/tu-vault/.obsidian/themes/
```

## Estructura prevista

A medida que crezca, el repo podrá incluir:

- `themes/` — themes custom (ya en uso).
- `snippets/` — CSS snippets para `.obsidian/snippets/`.
- `plugins/` — configuraciones o data de plugins que merezca la pena versionar.
- Otros JSON (`hotkeys.json`, `workspaces.json`, etc.) caso por caso.
