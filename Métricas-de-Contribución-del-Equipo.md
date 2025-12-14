# Métricas de Contribución del Equipo

**Periodo de análisis:** Septiembre 2024 - Presente  
**Última actualización:** 14 de diciembre de 2024

## Resumen de Contribuciones

| Miembro    | Commits | LoC Añadidas | LoC Eliminadas | LoC Netas | Archivos |
|------------|---------|--------------|----------------|-----------|----------|
| Sergio     |      69 |       16,561 |          1,638 |    14,923 |      227 |
| Urbano     |      XX |          992 |            322 |       670 |       35 |
| Daniel     |      XX |          384 |            122 |       262 |       18 |
| Iván       |      XX |          326 |             26 |       300 |        9 |
| Germán     |      XX |          835 |            541 |       294 |       34 |
| Javier     |      XX |          761 |            499 |       262 |       13 |

> **Nota:** Estas métricas incluyen solo código fuente productivo (Python, JavaScript, HTML, CSS) excluyendo migraciones, dependencias y entornos virtuales.

## Comandos de Verificación

Para reproducir estas métricas, ejecuta los siguientes comandos en el directorio del proyecto:

### Contar Commits

git log --author="NOMBRE" --since="2024-09-01" --all --oneline | wc -l

text

### Calcular LoC (Líneas de Código)

git log --author="NOMBRE" --pretty=tformat: --numstat --since="2024-09-01" --all --
'app//*.py' 'rosemary//.py' 'app/**/.js' 'app//*.html' 'app//*.css'
':!migrations/' ':!node_modules/' ':!fifaenv/' ':!venv/' |
awk '{ add += $1; subs += $2; loc += $1 - $2 } END { printf "Añadidas: %d | Eliminadas: %d | Netas: %d\n", add, subs, loc }'

text

### Contar Archivos Modificados

git log --author="NOMBRE" --name-only --since="2024-09-01" --all --
'app//*.py' 'rosemary//.py' 'app/**/.js' 'app//*.html' 'app//*.css' |
grep -E '.(py|js|html|css)$' | sort | uniq | wc -l

text

## Script Automatizado

Para generar el informe completo del equipo, ejecuta:

#!/bin/bash

metricas_equipo.sh
echo "| Miembro | Commits | LoC Añadidas | LoC Eliminadas | LoC Netas | Archivos |"
echo "|------------|---------|--------------|----------------|-----------|----------|"

AUTHORS=("Sergio" "Urbano" "Daniel" "Ivan" "German" "Javier")

for author in "${AUTHORS[@]}"; do
commits=$(git log --author="$author" --since="2024-09-01" --all --oneline | wc -l)

stats=$(git log --author="$author" --pretty=tformat: --numstat --since="2024-09-01" --all --
'app//*.py' 'rosemary//.py' 'app/**/.js' 'app//*.html' 'app//*.css'
':!migrations/' ':!node_modules/' ':!fifaenv/' ':!venv/' |
awk '{ add += $1; subs += $2; loc += $1 - $2 } END { printf "%d|%d|%d", add, subs, loc }')

files=$(git log --author="$author" --name-only --since="2024-09-01" --all --
'app//*.py' 'rosemary//.py' 'app/**/.js' 'app//*.html' 'app//*.css' |
grep -E '.(py|js|html|css)$' | sort | uniq | wc -l)

IFS='|' read -r added removed net <<< "$stats"
printf "| %-10s | %7d | %12d | %14d | %9d | %8d |\n" "$author" "$commits" "$added" "$removed" "$net" "$files"
done

text

## Exclusiones

Las siguientes categorías están **excluidas** de las métricas:

- ❌ Archivos de migración de base de datos (`migrations/`)
- ❌ Dependencias (`node_modules/`, `venv/`, `fifaenv/`)
- ❌ Archivos de configuración (`.env`, `.gitignore`, etc.)
- ❌ Archivos binarios y assets
- ❌ Cache de Python (`__pycache__/`)

## Metodología

### Definiciones

- **LoC Añadidas:** Total de líneas de código añadidas en commits
- **LoC Eliminadas:** Total de líneas de código eliminadas en commits
- **LoC Netas:** Diferencia entre líneas añadidas y eliminadas
- **Archivos:** Número de archivos únicos modificados

### Tipos de Archivo Incluidos

- `.py` - Código Python
- `.js` - JavaScript
- `.html` - Templates HTML
- `.css` - Hojas de estilo
