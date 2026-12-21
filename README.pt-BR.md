# Projetos fotográficos e narrativa · Planejador de impressão · ARA 3598

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planeja imprimir quadros do projeto: megapixels necessários, área de papel, pixels da borda longa e proporção.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planeja imprimir quadros do projeto: megapixels necessários, área de papel, pixels da borda longa e proporção. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Megapixels de impressão vêm de tamanho vezes DPI, nas duas bordas.
- 300 DPI é padrão de perto; impressão grande vista de longe pede menos.
- A proporção decide o corte antes da impressora.
- Imprima uma cópia de teste, conviva um dia, depois imprima o resto.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:35980> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Largura da impressão (cm)** = `30.0`
- **Altura da impressão (cm)** = `20.0`
- **Resolução (DPI)** = `300.0`
- **Cópias** = `5.0`

Saídas:

- **Megapixels necessários**: `8.37`
- **Área de papel, todas as cópias (m2)**: `0.3`
- **Pixels da borda longa**: `3543.31`
- **Proporção (l/a)**: `1.5`

```console
$ ./bin/ara3598 demo
Photo Projects & Storytelling Print Planner
{"agent": "ara3598", "name": "Photo Projects & Storytelling Print Planner", "inputs": [30.0, 20.0, 300.0, 5.0], "result": [8.37, 0.3, 3543.31, 1.5]}
$ ./bin/ara3598 calculate 30.0 20.0 300.0 5.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3598","port":35980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não fotômetro: a matemática de exposição é exata para o modelo (EV, stops, pares equivalentes), mas cena real, medição e gosto decidem o quadro. Armazenamento e impressão são estimativas - verifique backups e impressões de teste. Suas fotos nunca saem desta máquina.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
