# Treino Livre

App de treino gratuito em **um único arquivo HTML**, em português,
sem conta, sem servidor e sem dependências. Dados ficam no aparelho
(localStorage), com export/import em JSON.

## Recursos
- 62 exercícios em 7 grupos, cada um com manequim animado de execução
  (GIF 3D quando a pasta `assets/gif3d/` está ao lado; sem ela, manequim 2D)
- Treinos A/B/C editáveis (séries, repetições, carga com vírgula)
- Sessão guiada série a série, descanso automático com apito/vibração
- Progressão de carga explicada, histórico, recordes e peso corporal
- Busca e filtros por músculo, equipamento e nível
- Impressão só do treino, acessibilidade (foco visível, reduced-motion)

## Uso
Abra `index.html` no navegador. Para os GIFs 3D, mantenha a pasta
`assets/gif3d/` ao lado do arquivo (47 GIFs + 47 posters, ~12,5 MB;
binários sobem pelo git do notebook — o conector usado aqui só aceita
texto UTF-8 e rejeitou GIF em teste em 14/12/2026; sem a pasta, o app
funciona completo com manequim 2D).

## Estado
Projeto novo (2026), mantido ativamente, ainda sem adoção mensurável.
Manequim esquemático ensina o padrão de movimento; não substitui
profissional de educação física.

## Licença
MIT — veja `LICENSE`.
