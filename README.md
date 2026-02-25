# Monitor de Contexto Situacional · Venezuela 2026
**PNUD Venezuela** · Análisis de escenarios semanales

## Estructura
```
venezuela-monitor/
├── index.html              ← Shell (header + tabs) — nunca cambia
├── data/
│   └── semanas.js          ← ⭐ ACTUALIZAR CADA SEMANA
└── tabs/
    ├── dashboard.html      ← Editar independientemente
    ├── sitrep.html
    ├── matriz.html
    ├── monitor.html
    └── conflictividad.html
```

## Actualización semanal
1. Abrir `data/semanas.js` en GitHub → lápiz → editar
2. Añadir nuevo bloque al final de `weeks[]` y `WEEKS[]`
3. Actualizar `META.semana_actual` y `META.label`
4. **Commit** → GitHub Pages publica en ~30 segundos

## GitHub Pages
Settings → Pages → Source: main → / (root)
URL: `https://[usuario].github.io/venezuela-monitor`

## Modificar un tab
- Entrar al archivo en `tabs/`
- Clic en el lápiz → editar → commit
- Solo ese tab se actualiza, los demás no se afectan
