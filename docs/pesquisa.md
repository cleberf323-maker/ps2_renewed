# Pesquisa inicial — 2026-12-11

Linhas de investigação levantadas na conversa; versões, datas e compatibilidade precisam ser verificadas nas fontes oficiais antes de instalar. Não são resultados de testes no equipamento.

- [Open PS2 Loader](https://github.com/ps2homebrew/Open-PS2-Loader): carregador principal; avaliar builds atuais e suporte a HD interno/exFAT.
- [PSBBN Definitive Project](https://github.com/CosmicScale/PSBBN-Definitive-Project): interface alternativa; verificar exigências de adaptador, rede, disco e boot.
- [RiptOPL](https://github.com/NathanNeurotic/RiptOPL): candidato experimental citado na conversa; validar existência, releases e maturidade.
- FreeMCBoot, PS2BBL, wLaunchELF, Neutrino, Ember, GSM: investigar conforme necessidade.
- BlueRetro e cartões inteligentes (MemCard Pro 2, SD2PSX): melhorias opcionais, sem compra inicial.
- Prioridade: SATA interno já disponível. USB 1.1 é opção auxiliar; MX4SIO e SMB são alternativas conforme compatibilidade. SSD não é compra prioritária.
- Preservar uma via independente de recuperação pelo Memory Card. Evitar migração de formato antes de backup e validação.

## ReNavi — pesquisa 2026-12-11
- Projeto: https://github.com/ReNavi-ps2/renavi ; reconstrução aberta do PSBBN baseada em open-bn e Linux 2.4.17, por AKuHAK e colaboradores.
- Public Preview v0.1.0 noticiada em 08/12; v0.1.1 noticiada em 10/12. Fonte oficial não abriu na consulta web; confirmar releases e guia antes de instalar.
- Fonte: https://hardlevel.com.br/renavi-psbbn-para-todos-roda-em-qualquer-ps2-mesmo-sem-hd/ ; https://www.psx-place.com/threads/renavi-public-preview-v0-1-0-sonys-playstation-bb-navigator-rebuilt-from-open-source-ps2-fat-slim-hdd-usb-mmce-boot.51826/
- Suporte anunciado: FAT/Slim, HDD SATA, USB, MMCE, Neutrino, Ember, CoverFlow, FTP, OTA, português. HardLevel relata FAT 50001 funcionando com HDD, falhas USB/MMCE em FAT e MMCE em Slim 90001; USB funcionou no Slim.
- Imagem v0.1.1 (~958 MB), BB_GAMESTAR.ELF, BB_USB.ELF, BB_MMCE.ELF. Adaptador Sony pode permitir boot direto; GameStar exige ELF segundo HardLevel. Confirmar modelo, modchip e compatibilidade real.
- Candidato prioritário a teste em HD SATA separado, preservando HD OPL e Memory Card existentes. Gravação da imagem é destrutiva. Nenhum teste executado em nosso console; nenhuma migração aprovada.
