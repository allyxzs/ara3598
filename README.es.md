# Proyectos fotográficos y narrativa · Planificador de impresión · ARA 3598

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica imprimir fotogramas del proyecto: megapíxeles necesarios, área de papel, píxeles del borde largo y proporción.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica imprimir fotogramas del proyecto: megapíxeles necesarios, área de papel, píxeles del borde largo y proporción. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Los megapíxeles de impresión salen del tamaño por DPI, en ambos bordes.
- 300 DPI es estándar de cerca; una impresión grande vista de lejos pide menos.
- La proporción decide el recorte antes que la impresora.
- Imprime una copia de prueba, convive un día y luego imprime el resto.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35980> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Ancho de impresión (cm)** = `30.0`
- **Alto de impresión (cm)** = `20.0`
- **Resolución (DPI)** = `300.0`
- **Copias** = `5.0`

Salidas:

- **Megapíxeles necesarios**: `8.37`
- **Área de papel, todas las copias (m2)**: `0.3`
- **Píxeles del borde largo**: `3543.31`
- **Proporción (a/a)**: `1.5`

```console
$ ./bin/ara3598 demo
Photo Projects & Storytelling Print Planner
{"agent": "ara3598", "name": "Photo Projects & Storytelling Print Planner", "inputs": [30.0, 20.0, 300.0, 5.0], "result": [8.37, 0.3, 3543.31, 1.5]}
$ ./bin/ara3598 calculate 30.0 20.0 300.0 5.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3598","port":35980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
