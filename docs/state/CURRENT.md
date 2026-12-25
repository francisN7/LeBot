# Estado atual

> Handoff entre sessões. Atualizar no fim de toda sessão. Manter ≤60 linhas.
> `Retorno:` é o hash do commit em que a sessão começou (ponto de retorno).

## Sessão

- **Última concluída:** S14k — backlog em duas partes e check (2026-12-25).
- **Próxima:** S14d — prova Skia (`docs/sessions/S14d-prova-skia.md`).
- **Ciclo:** pós-MVP em `docs/roadmap/main.md` (Fase 14); MVP em `0001-mvp.md`.
- **Retorno:** `7f0233e` — docs: hook dos subagentes, agentes e regras de design 1.4.

## Pronto

- MVP completo e `v0.2.1` no GitHub Releases (APK assinado, arm64 + armv7).
- Docs por tipo (ADR 0028) com `npm run docs:check` no CI; README com telas
  fictícias (`docs/assets/screenshots/`).
- Backlog em duas partes em `docs/roadmap/main.md`: os 10 itens são do ciclo.
- Release manual (`tag` publica, ADR 0026); medidores em `scripts/measure-*.sh`.
- Tour, convenções e linha de base do `code:report`: `docs/guide/code-tour.md`.
- Desempenho: `reference/performance.md` + ADR 0029 (adendo S14c); gate de
  animação `useAmbientMotion` (foco + "reduzir movimento").

## Próximo passo

Abrir a S14d: instalar a Skia, protótipo `SpineCanvas` e interruptor A/B.

## Decisões abertas

- Mascote (S14g): Rive (MCP só no editor Windows/macOS) ou Skia.

## Arquivos-chave

- `.github/workflows/release.yml` — build, conferência e publicação do APK.
- `docs/guide/release.md` — passo a passo e versões publicadas.
- `docs/guide/code-tour.md` — tour, convenções e linha de base do código.

## Armadilhas

- Sem build local (ADR 0026). **Expo Go serve para bug funcional, não para
  medir** (dev exagera; `gfxinfo` não vale).
- `v0.2.1` medido na S14b é o asset `e44b2c…3ab6` (build `2d66d62`).
- `expo install` com `app.config.ts` dinâmico não grava plugins e pode pôr
  `jest-expo` em `dependencies`: conferir à mão (ocorreu na S13f).
- CPU parada ≥ ~10% (custo fixo do RN 0.88); `measure-wheel` ainda não mede.
- Backups **reais** só no celular/nuvem, nunca aqui. Restaurar fixture apaga o
  acervo real: pedir backup ao dono. Fixture não tem capa (só lombadas).
- Husky só dá `+x` ao criar: hook sem permissão → `rm -rf .husky/_ && npx husky`.
- Node 26 / npm 12: o npm bloqueia scripts de instalação (`allowScripts`); a
  suíte passa assim. Timeout de 5 s no Jest = RAM curta (5,6 GB aqui): rodar
  `npx jest --maxWorkers=4` antes de investigar (S14a: 517/517 assim).
- Há 26 imports profundos entre features (ver tour): não criar novos.
- Social preview (`docs/assets/social-preview.png`): subir à mão em Settings.

## Como rodar

```bash
npm run lint && npm run typecheck && npm run test && npm run docs:check
npm run doctor
```
