# Guia de Cores Legíveis · ARA 3809

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Cores Legíveis logo">

**Guia interativo de boas práticas de contraste e cores com exemplos e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de boas práticas de contraste e cores com exemplos e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Exemplos de boa prática devem mostrar o antes e o depois, não só a regra.
- Perguntas frequentes nascem melhor de perguntas reais que as pessoas fizeram.
- Linguagem simples é recurso de acessibilidade, não simplificação gratuita.
- Ligue cada recomendação a um jeito de testá-la com as pessoas afetadas.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38090> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Tópicos do guia** = `9.0`
- **Minutos por tópico** = `36.0`
- **Perguntas frequentes** = `20.0`
- **Exemplos resolvidos** = `10.0`

Saídas:

- **Tempo de leitura (min)**: `324.0`
- **Tópicos + perguntas + exemplos**: `39.0`
- **Exemplos por tópico**: `1.11`
- **Tempo de leitura (horas)**: `5.4`

```console
$ ./bin/ara3809 demo
Readable Color Guide
{"agent": "ara3809", "name": "Readable Color Guide", "inputs": [9.0, 36.0, 20.0, 10.0], "result": [324.0, 39.0, 1.11, 5.4]}
$ ./bin/ara3809 calculate 9.0 36.0 20.0 10.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3809","port":38090}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
