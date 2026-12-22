# Histórico e decisões

## 2026-12-11 — abertura
- Objetivo: recuperar PS2 FAT para uso familiar, com leitor defeituoso e ambiente OPL/HD SATA previamente funcional.
- Decisão inicial: aproveitar o hardware existente; nenhuma compra ou formatação nesta fase.
- Pesquisa preliminar identificou alternativas de software e armazenamento a verificar.
- Próxima ação: inventário físico e teste de boot existente.
- Estrutura documental inicial criada na branch padrão. Nenhuma intervenção física realizada.

## 2026-12-17 — diagnóstico ReNavi
- Usuário relata tentativas de execução sem sucesso, ainda sem detalhes do sintoma ou procedimento.
- README oficial do projeto consultado diretamente: v0.1.1 Preview; BB_GAMESTAR.ELF para adaptadores SATA terceiros; boot com códigos de cor para diagnóstico.
- Próxima ação: identificar a mídia e última etapa de boot observada antes de recomendar alterações. Preservar dados e via de boot existente.
- Referência: https://github.com/ReNavi-ps2/renavi#bug-reports-and-known-issues

- Hardware confirmado pelo usuário: adaptador GameStar e HD SATA 320 GB.
- Guia oficial de instalação v0.1.1 consultado: gravar imagem bruta no disco inteiro, sem formatação prévia necessária; iniciar BB_GAMESTAR.ELF. Espaço além de 11,5 GiB não é ampliado automaticamente. Não foi realizada gravação pelo assistente; preservar dados. https://github.com/ReNavi-ps2/renavi/blob/main/docs/INSTALL.md

- Usuário informou cartão antigo FMCB/uLaunchELF/HDLoader/OPL e HD em formato específico PS2 (provável APA/HDL). Objetivo: atualizar e reduzir aplicações, ReNavi como possível interface principal.
- Proposta, não teste: FMCB 1.966 + wLaunchELF R3Z 4.78 + OPL 1.2.0 beta recente + BB_GAMESTAR.ELF. Manter recuperação por cartão e considerar inicialização automática de ReNavi após testes; não trocar bootloader desnecessariamente. Preservar cartão original e saves.
- Pendente: confirmar cartão alternativo/backup, boot funcional e aproveitamento dos 320 GB (Preview não expande automaticamente). Fontes oficiais no STATUS.md.

- Arquivos oficiais verificados na seção Assets em 2026-12-17: https://github.com/israpps/FreeMcBoot-Installer/releases/download/latest/FMCB-1966.7z ; https://github.com/saildot4k/wLaunchELF_R3Z/releases/download/4.80/WLE-R3Z.ELF (4.80 substitui indicação anterior de 4.78, variante normal sem DS34); https://github.com/ps2homebrew/Open-PS2-Loader/releases/download/latest/OPNPS2LD.ELF (v1.2.0-Beta-2271-b3a2199, link rolling). Não instalados/testados ainda. ReNavi: https://archive.org/details/renavi-ps2 .

- Usuário confirma downloads dos aplicativos completos e que já tentou colocar ReNavi 0.1.1 e BB_GAMESTAR.ELF no HD sem sucesso; não confirmado se foi gravação bruta da imagem ou cópia de arquivos. Próximo teste não destrutivo: pendrive FAT32 com WLE-R3Z.ELF, OPNPS2LD.ELF, BB_GAMESTAR.ELF e pacote FMCB extraído; iniciar WLE-R3Z pelo uLaunchELF antigo antes de modificar cartão. Alternativa de distribuição consultada: https://hardlevel.com.br/download/renavi-renavi-psbbn-renavi-v0-1-1-preview-zip/ e https://hardlevel.com.br/download/renavi-renavi-psbbn-bb_gamestar-elf/ ; hashes dos arquivos do usuário ainda não conferidos.

- Segundo Memory Card disponível confirmado pelo usuário. Plano: manter cartão legado inalterado no slot 1; instalar FMCB 1.966 normalmente no segundo cartão no slot 2, preservar quaisquer saves existentes, testar novo cartão sozinho no slot 1 antes de atualizar aplicativos. Não usar Multi-Install/FHDB/Format HDD. Instalação ainda não confirmada. Fonte: https://github.com/israpps/FreeMcBoot-Installer .

## Teste confirmado pelo usuário
- FMCB-1966.7z apresentou extração em arquivos de 0 KB com WinRAR, mesmo após novo download; extração com 7-Zip funcionou.
- Segundo Memory Card recebeu FMCB 1.966; reinicialização bem-sucedida, LaunchELF 4.43 disponível no menu. Cartão legado deve permanecer preservado.
- Próximo teste: executar WLE-R3Z.ELF 4.80 pelo pendrive via LaunchELF 4.43; se funcionar, copiar para mc0:/BOOT/WLE-R3Z.ELF sem sobrescrever BOOT.ELF antes de configurar o menu. Ainda não testado.

## 2026-12-18 — organização do novo Memory Card
- Usuário confirma atualização para wLaunchELF 4.80; rótulo antigo permanece no menu FMCB. Nome e caminho do atalho podem ser ajustados pelo FMCB Configurator (Configure OSDSYS Options / Configure Item / Save CNF to MC0). Caminho atual do ELF ainda não informado.
- Objetivo: menu mínimo com Browser, System Configuration, PlayStation BB Navigator (BB_GAMESTAR.ELF), Open PS2 Loader, wLaunchELF e Free McBoot Configurator, sem versões nos rótulos. Proposta ainda não validada.
- Próximos passos: conferir pastas e espaço livre em mc0: e BOOT; copiar/testar OPNPS2LD.ELF e configurar atalhos. BB_GAMESTAR.ELF no cartão se houver espaço suficiente, senão executável no USB. Preservar núcleo FMCB, configurações, saves e cartão legado; não apagar arquivos sem identificação. ReNavi/OPL ainda não testados nesta configuração.

- Foto do novo MC confirma wLaunchELF v4.80_R3Z em execução, 4,5 MB livres, pasta BOOT com OPNPS2LD.ELF (1332 KB), WLE-R3Z.ELF (446 KB), BOOT.icn (5704 B), icon.sys (964 B). Cópia de BB_GAMESTAR.ELF falhou (Paste Failed), relatada por falta de espaço. Preservar os quatro arquivos, verificar raiz mc0: antes de qualquer limpeza; testar launcher pelo USB (mass:/BB_GAMESTAR.ELF) como alternativa. OPL instalado como arquivo, execução ainda não confirmada.

- Foto de mc0:/APPS/ confirma OPNPS2LD.ELF padrão (1147 KB), APPS.icn (34808 B), icon.sys (964 B); OPL duplicado. Proposta: confirmar atalho do FMCB e execução do OPL atualizado em BOOT, fazer backup da pasta APPS em USB e só então removê-la, liberando cerca de 1,15 MiB para o BB_GAMESTAR.ELF. Remoção e nova cópia ainda não confirmadas.

## 2026-12-22 — instalação do ReNavi no GameStar
- Usuário relata compreender configuração OSDSYS. Não confirmou ainda remoção do OPL duplicado nem cópia do launcher ao MC.
- Documentação oficial passou a indicar v0.1.2-preview (16/12), imagem atualizada com hotfix 001-002-005 de 21/12. Download oficial: https://archive.org/details/renavi-ps2 ; guia https://github.com/ReNavi-ps2/renavi/blob/main/docs/INSTALL.md ; changelog https://github.com/ReNavi-ps2/renavi/blob/main/CHANGELOG.md .
- GameStar: gravar imagem bruta psbbn.img (12.348.030.976 bytes) no dispositivo SATA inteiro via balenaEtcher ou Rufus modo DD, sem formatação prévia. Operação destrutiva: confirmar backup/consentimento e alvo correto antes de gravar. BB_GAMESTAR.ELF deve ser iniciado por homebrew, preferencialmente mc0:/BOOT/BB_GAMESTAR.ELF com atalho OSDSYS (ou USB se espaço insuficiente). O HD não precisa de arquivos copiados manualmente para iniciar. Espaço além de 11,5 GiB não expande automaticamente nesta preview; não usar ferramentas de formatação do OPL antes de avaliar coexistência. Teste físico pendente.

- Usuário confirma gravação da nova imagem pelo balenaEtcher concluída normalmente; Windows não reconhece partições (compatível com APA, não comprova boot). MC agora mostra 5,5 MB livres, mas tentativa de copiar BB_GAMESTAR.ELF produz arquivo de 0 KB. Tamanho exato do ELF novo ainda não conferido. Orientação: não inicializar/formatar HD, apagar apenas arquivo vazio identificado, testar launcher válido diretamente no pendrive FAT32 pelo wLaunchELF com HD interno instalado; em caso de travamento, registrar última cor/log conforme README oficial. Boot ainda não confirmado.

## 2026-12-22 — primeiro boot bem-sucedido do ReNavi
- Usuário confirma abertura do menu principal do ReNavi após executar BB_GAMESTAR.ELF diretamente do pendrive, com imagem v0.1.2 gravada no HD SATA interno via balenaEtcher e adaptador GameStar. Primeiro boot validado em hardware real pelo usuário. Cópia do launcher para MC ainda falha; estabilidade, versão interna exata, jogos, OPL e aproveitamento do espaço restante ainda pendentes. Não reformatar o HD; preservar instalação funcional. Próximo passo: conferir versão no sistema e investigar armazenamento de jogos e tamanho do launcher.

- Descoberta do usuário: após primeiro boot pelo BB_GAMESTAR.ELF no USB, retirou pendrive e MC e observou ReNavi iniciar sozinho pelo HD interno com GameStar. Não confirmado se houve desligamento completo da energia nem mecanismo exato; testar boot a frio e depois com MC novo inserido, sem USB. Não presumir que o ELF foi instalado no HD ou que esse comportamento vale para todos os GameStar. Se repetível, não é necessário copiar o launcher para MC para uso diário; conservar ELF no USB para recuperação. Próximo objetivo: testar jogos e coexistência com OPL sem alterar instalação funcional.

- Usuário confirma boot normal do ReNavi sem MC e entrada no menu principal do FMCB com MC inserido e R1 pressionado. Prioridade de boot com MC sem botão ainda não relatada. Manter cartão com FMCB, OPL e wLaunchELF; não insistir na cópia do BB_GAMESTAR.ELF, que fica como recuperação no USB. Próxima fase: armazenamento de jogos no HD, compatibilidade ReNavi/OPL e preservação do boot.
