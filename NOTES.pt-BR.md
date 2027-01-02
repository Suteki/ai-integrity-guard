# AI Integrity Guard 0.25.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · **Português do Brasil** · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guia do usuário](https://suteki.github.io/ai-integrity-guard/0.25.1/pt-BR/)** · [README](README.pt-BR.md)

O AI Integrity Guard para macOS acompanha o que os agentes de programação com IA fazem e permite desfazer alterações indesejadas nos arquivos.

## Novidades da versão 0.25.1

- Veil → **Verificação de privacidade → Exclusões do projeto → Usar regras do .gitignore** · As regras valem também para subpastas e arquivos rastreados pelo Git. Desmarque a opção para verificar esses arquivos também.

## Verificações de segurança e privacidade

**Testes** · 452 aprovados · 5 ignorados

**Segurança e privacidade** · 8/8 · `guard-privacy-0.25.1.zip`

## Siga uma sessão

- Conecte Codex, Antigravity, Gemini CLI ou Claude Code. Use Protected Run para um comando personalizado.
- No Agent Pulse, acompanhe processos, ferramentas e conexões. Revise habilidades marcadas e atividades suspeitas. Compare o uso de tokens relatados e as estimativas de RTK.
- Pergunte antes de uma chamada para rede compatível ou bloqueie um destino. As regras abrangem os hooks compatíveis e o túnel HTTPS gerenciado. Esta versão não possui filtro de rede do sistema.
- Visualize um rollback em uma ou mais sessões, exporte um relatório em PDF ou TXT, ou combine com o Veil para monitorar uma cópia mascarada.

## Controle uma tarefa em execução

- O snapshot e a preparação para rollback exibem o passo atual e o tempo decorrido. Cancele ou pressione Esc antes que a restauração comece. O Guard finaliza um commit no journal ou a restauração de arquivo assim que iniciar.
- O início de um CLI ou MCP protegido exige uma base de dados completa e uma decisão local dentro de 90 segundos. Um chamador desconectado perde a solicitação pendente.
- Cancelar a espera do Time Machine retorna o controle para o Guard. O backup pode continuar no macOS. Os outros agentes mantêm suas gravações.

## Tente agora

Use o [Moonpost](examples/moonpost-guard.zip) para acompanhar cinco alterações em arquivos e desfazer apenas duas. O guia também explica as regras de destino, as habilidades sinalizadas e a integração com o Veil.

## Idiomas

A interface, avisos, relatórios, guias e demonstrações do Moonpost estão disponíveis em todos os 15 idiomas. Use os links no topo desta página para alternar entre idiomas.

## Instale

Use o ID do Desenvolvedor DMG no Apple Silicon com macOS 14 ou posterior. Finalize os gravações primeiro. O aplicativo exibe 0.25.1. O download utiliza a versão de quatro partes 0.25.1.0 para atualizações automáticas. Verifique a imagem no seu pasta de download com o arquivo de somador adjacente.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.1.0-arm64-DeveloperID.dmg.sha256
```

Verifique o espaço livre e a cobertura das snapshots após a instalação. Um log de atividades sozinho não pode restaurar um arquivo.
