# Lovarch Skills

Skills per architetti e interior designer che usano **Claude Code** (o un altro
agente con un proprio modello). Le skill fanno eseguire le _personas_ Lovarch dal
**tuo** modello — zero crediti di testo — e chiamano la CLI `lovarch` solo per ciò
che offre **solo la piattaforma**: immagini/render, dati del tuo studio,
deliverable persistiti, verifiche di piattaforma.

## Skill disponibili

| Skill | Cosa fa |
|-------|---------|
| `lovarch-interior-designer` | Progetta interni (layout, materiali, FF&E, palette) personalizzato col tuo brand |
| `lovarch-capitolato` | Redige un Capitolato Speciale d'Appalto (UNI 11337-7, CAM, DPR 380) |
| `lovarch-preventivi` | Prepara preventivi e proposte (DM 17/06/2016 orientativo per i privati) |
| `lovarch-direzione-lavori` | Cronoprogramma, SAL, visite di cantiere, verbali, sicurezza |
| `lovarch-verifica-normativa` | Verifica le citazioni normative con il tuo cervello (tabella canonica) |
| `lovarch-render` | Direzione del prompt + `lovarch do render` per il render |

## Regola d'oro dei costi

> Il **testo** lo genera il tuo modello (0 crediti). La **piattaforma** addebita
> crediti solo per immagini, dati e deliverable. I costi per l'utente sono
> **sempre in crediti** — mai in costo API.

## Installazione

Con la CLI Lovarch (consigliato):

```bash
brew install archprime-official/lovarch/lovarch-cli
lovarch login --premium
lovarch skills install        # → ~/.claude/skills
```

Oppure via hub delle skill:

```bash
npx skills add ArchPrime-official/lovarch-skills
```

Poi, nel tuo agente: descrivi il progetto ("progetto di interni per un attico
90mq, stile caldo minimale…") e la skill giusta parte da sola, nella tua lingua.

## Requisiti

- [`lovarch-cli`](https://github.com/ArchPrime-official/lovarch-cli) ≥ 0.3.1 autenticato (`lovarch login --premium`) per render/dati/verifiche.
- Un account Lovarch con crediti per le operazioni di piattaforma.

## Licenza

MIT — vedi [LICENSE](LICENSE).
