---
description: Reglas de privacidad y sincronización para el repositorio público entrenador-visor (GitHub Pages).
---
# Reglas de Proyecto — `entrenador-visor` (REPOSITORIO PÚBLICO)

> **ATENCIÓN:** Este repositorio es **PÚBLICO** en GitHub Pages.

1. **No editar manualmente el HTML:** `index.html` es un artefacto generado automáticamente desde el repositorio privado hermano `../entrenador-ai` mediante:
   - `python3 scripts/coach.py reconstruir --require-visor` (o `python3 scripts/generar_visor.py --require-visor`)
2. **Privacidad estricta (cero datos clínicos):** Nunca incluyas ni commitees medicación (p. ej. atorvastatina, ezetimiba), diagnósticos, analíticas, peso corporal exacto, perímetros abdominales ni notas clínicas en este repositorio.
3. **Verificación obligatoria antes de push:** Ejecuta `python3 -m unittest discover -s ../entrenador-ai/tests -v` (cuando `../entrenador-ai` esté disponible) y revisa `git diff` antes de publicar cambios.
