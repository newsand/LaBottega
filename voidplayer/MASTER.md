# MASTER — Void Player (guia de uso)

> Paleta "Void silencioso", vinda de `VoidPlayer/docs/DESIGN.md` (a fonte única da UI do player).
> Estrutura e mecanismo de modo: `../reference.md`. Aqui só a interface de tokens desta página.

## Tese visual
Vazio quase preto, grafite em camadas, acento único ciano com o degradê violeta→ciano do anel só em filetes
(hero e títulos de seção). Display largo (Michroma) para marca e títulos no Dev; Inter no resto.

## Tese de interação
Do formato: porta `cubic-bezier(.7,0,.2,1)` 280 + 280 ms; hover 220 ms; passo 360 ms, stagger 70 ms;
easing de entrada `cubic-bezier(.22,1,.36,1)` (o `out` do DESIGN.md). Modo IA: 0 ms. `prefers-reduced-motion`
zera tudo. Proibido: mola, parallax, loop, brilho.

## Tokens (iguais nos dois modos — o IA só muda densidade)
| token | valor | papel |
|---|---|---|
| `--bg` | `#05070A` (void-0) | fundo |
| `--surface` | `#0B0F15` (void-1) | barra, cards, código |
| `--surface2` | `#141A23` (void-2) | passo ativo, avisos |
| `--line` | `#222B38` | filetes decorativos (1,35:1, não é borda de controle) |
| `--line-ui` | `#5A6575` | borda de controle (busca, pílula, botão ghost, copiar) |
| `--fg` / `--muted` | `#E6EAF0` / `#8A94A3` | texto / apoio |
| `--accent` | `#22D3EE` | foco, rótulos, números |
| `--key` / `--str` | `#A78BFA` / `#22D3EE` | código |
| `--ok` / `--err` | `#22D3EE` / `#F87171` | estado |
| `--btn-bg` `--btn-fg` `--btn-line` `--btn-hover` | `#6D28D9` `#FFF` `#8B5CF6` `#7C3AED` | botão primário |
| `--method-bg` / `--method-fg` | `#141A23` / `#22D3EE` | selo |
| `--hero-fade` | `rgba(5,7,10,.96)` | fim do degradê do hero |
| `--door-bg` / `--door-line` | `#0B0F15` / `#8B5CF6` | porta |

Famílias: Dev `--f-head` Michroma (peso único 400); `--f-body` Inter; IA usa Inter também no título.
Escala: IA h1 26 / h2 20 / corpo 15 / código 13; Dev h1 46 / h2 26 / corpo 16 / código 13,5. Raio: IA 4, Dev 8.
Espaço `s1–s9`: 4 8 12 16 24 32 48 64 96.

## Contrastes (calculados, WCAG)
| par | razão |
|---|---|
| `--fg` sobre bg / surface / surface2 | 16,70 / 15,91 / 14,47 |
| `--muted` sobre bg / surface / surface2 | 6,57 / 6,26 / 5,70 |
| `--accent` sobre bg / surface / surface2 | 11,16 / 10,63 / 9,67 |
| `--key` sobre bg / surface2 | 7,41 / 6,42 |
| `--err` sobre bg / surface2 | 7,29 / 6,32 |
| `#FFF` sobre `--btn-bg` / `--btn-hover` | 7,10 / 5,70 |
| `--line-ui` sobre surface (borda de controle) | ≥ 3:1 |
