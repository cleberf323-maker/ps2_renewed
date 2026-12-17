# Estado atual — 2026-12-17

## Inventário informado
- PS2 FAT, guardado há bastante tempo.
- Leitor óptico inoperante.
- Desbloqueio por chip (modelo desconhecido).
- OPL anteriormente utilizado com Memory Card de boot.
- Adaptador para HD SATA interno; marca e capacidade do HD desconhecidas.
- Estado elétrico, boot atual, integridade do HD e saves ainda não verificados.

## Fase 1 — diagnóstico
- [ ] Identificar SCPH e adaptador SATA por fotos.
- [ ] Identificar HD e Memory Card.
- [ ] Inspecionar cabos, ventilação e condições externas; ligar e registrar tela inicial.
- [ ] Testar boot existente sem alterar arquivos.
- [ ] Avaliar SMART do HD quando acessível e preservar dados antes de qualquer alteração; cancelar pedidos de inicialização/formatação no PC.

## Fases posteriores
- [ ] Manutenção preventiva conforme diagnóstico.
- [ ] Backup do HD e saves; identificar formato APA ou outro.
- [ ] Verificar versões e compatibilidade de OPL, wLaunchELF, FreeMCBoot e alternativas.
- [ ] Avaliar exFAT e PSBBN Definitive somente após confirmar suporte do adaptador e plano de recuperação.
- [ ] Testar jogos próprios, vídeo, controles e estabilidade.

## Diagnóstico ReNavi — 2026-12-17
- Usuário relata tentativas de rodar ReNavi sem sucesso; método, versão, mídia, cor de travamento e modelo do adaptador ainda não informados.
- README oficial consultado: v0.1.1 Preview, SATA de terceiros exige BB_GAMESTAR.ELF, mídia USB exige exFAT e PSBBN/psbbn.img + BB_USB.ELF. O boot por cores permite localizar a falha.
- Próximo passo: identificar o método usado e estágio de falha; não solicitar nova formatação ou sobrescrita de HD antes disso.
- Fonte: https://github.com/ReNavi-ps2/renavi#bug-reports-and-known-issues

Nenhuma intervenção física foi executada pelo assistente; os testes relatados pelo usuário ainda não foram detalhados.
