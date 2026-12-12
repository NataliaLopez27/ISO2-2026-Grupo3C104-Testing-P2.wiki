# Informes de pruebas

Unidad probada: `Problema2.calcularBeca(Estudiante)`. Casos diseñados en el Paso 2 e implementados con JUnit 6 en la rama `hotfix`.

| Fecha | Commit | Tests | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|---|---|---|---|---|---|
| 2026-12-12 | 3e470f5 | 86 | 0 | 0 | 100 % (25/25) | 100 % (22/22) |

## Casos ejecutados

| Conjunto | Casos |
|---|---|
| Each use | 8 |
| Pairwise (352 parejas) | 64 |
| Decisiones y MC/DC (mismos casos) | 14 |

## Observaciones

- MC/DC: se demuestra la independencia de 10 de las 11 condiciones. `notaMedia < 8.5` (Residencia) no se puede independizar porque Excelencia se evalúa antes.
- El programa no valida datos fuera de rango (nota 11, renta -1...). Los tests comprueban el comportamiento actual.
- Ningún test ha fallado, así que no hay issues abiertas.

## Cómo reproducirlo

```
mvn clean verify site
```

## Surefire

![Informe de Surefire](surefire.png)

## JaCoCo

![Informe de JaCoCo](jacoco.png)
