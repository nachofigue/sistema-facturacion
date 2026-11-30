---
name: actualizar-version
description: Guía y automatiza el flujo completo para compilar, publicar y actualizar una nueva versión del sistema de facturación en GitHub para que las computadoras con el ejecutable puedan actualizarse.
---

# Skill: Actualizar Versión (actualizar-version)

Esta skill define el procedimiento paso a paso para empaquetar, verificar y desplegar una nueva versión del sistema de facturación (`AutomatizacionFacturas`).

## Cuándo usar esta skill
Úsala cada vez que el usuario te pida:
- "Actualizar la versión del programa"
- "Subir una nueva versión"
- "Publicar los cambios para que se actualice la compu"
- "Lanzar una release"

---

## Procedimiento de Actualización

### 1. Verificar cambios y consistencia
Antes de publicar, verificar que el código no tenga errores de sintaxis y que las pruebas básicas pasen:
```powershell
python -c "import gui, arca_bot, pdf_generator, base_datos; print('Imports OK')"
```

Asegurarse de que `git status` muestre los archivos modificados que corresponden (archivos `.py`, `config.json`, etc.) y que no se suban archivos con claves privadas o temporales innecesarias.

### 2. Guardar cambios en Git y Pushear a GitHub
El repositorio cuenta con un flujo automatizado de CI/CD en `.github/workflows/build-and-release.yml`.
Cada push a la rama `main` compila el ejecutable `.exe` con PyInstaller en un entorno Windows limpio y crea un nuevo Release en GitHub automáticamente:

```powershell
git status
git add .
git commit -m "Mensaje descriptivo del cambio o nueva versión"
git push origin main
```

### 3. Monitorear la compilación en GitHub Actions
Comprobar el estado del build mediante la API de GitHub o PowerShell:
```powershell
python -c "
import urllib.request, json
url = 'https://api.github.com/repos/nachofigue/sistema-facturacion/actions/runs'
req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0'})
with urllib.request.urlopen(req) as res:
    data = json.loads(res.read().decode())
run = data.get('workflow_runs', [])[0]
print(f'Último Build: {run.get(\"status\")} | Resultado: {run.get(\"conclusion\")} | Versión: {run.get(\"head_commit\", {}).get(\"message\")[:40]}')
"
```
El build suele tardar entre 2 y 4 minutos en completarse y dejar listo el nuevo `AutomatizacionFacturas.exe` en los Releases.

### 4. Instrucción para el usuario final (computadora cliente)
Una vez finalizado el build en GitHub:
1. Abrir el programa en la computadora cliente.
2. Hacer clic en el botón superior derecho **"Buscar Actualización"** (o esperar que el chequeo automático al inicio detecte la nueva versión).
3. Confirmar con **"Sí, actualizar"**. El programa descargará el nuevo ejecutable, se reiniciará automáticamente y aplicará la versión actualizada.
