# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · **Português do Brasil** · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · [Türkçe](NOTES.tr.md) · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Guia do usuário](https://suteki.github.io/ai-integrity-guard/0.25.0/pt-BR/)** · [README](README.pt-BR.md)

O AI Integrity Guard para macOS acompanha o que os agentes de programação com IA fazem e permite desfazer alterações indesejadas nos arquivos.

## Novidades da versão 0.25.0

- **Configurar agentes** · O Guard fará backup dos arquivos de configuração existentes antes das alterações. Após a atualização, reinicie o cliente ou reconecte o MCP.
- **Pausar monitoramento** → **Retomar monitoramento** · Conclua as tarefas protegidas antes de pausar. Os agentes continuam rodando sem monitoramento, novos snapshots ou verificações. O monitoramento permanece pausado após reiniciar.
- A porta 443 é usada com frequência para HTTPS. Só o endereço e a porta não revelam a finalidade exata.
- Em **Todos os grupos**, ative **Ativo apenas** para ver os ramos ativos e seus nós superiores. Mova a janela para o monitor desejado e abra um cartão em tela cheia. Esc volta à visualização anterior. **Minimizar para faixa** mantém o monitoramento. Clique no grupo minimizado ou escolha **Restaurar tudo**.
- Abra o cartão RTK ou bash para ver o resumo do comando e o nome do teste, se disponível. As reticências indicam argumentos ocultos. Confira o PID e o protocolo da conexão. Uma correspondência de endereço e porta ou uma solicitação simultânea ao modelo é apenas um indício do motivo do tráfego. Desative **Mostrar detalhes da tarefa no Agent Pulse** antes de compartilhar a tela.
- Use os favoritos para definir A e B. Em **Comparar → Arquivos**, clique em um evento de arquivo para ir até ele mesmo sem instantâneo. O total de riscos e o relatório acompanham o intervalo. A comparação de conteúdo exige instantâneos. Os filtros não restringem a reversão aos arquivos visíveis.
- `guard_set_goal` · Atualize o mesmo cartão a cada etapa. Informe o ID de 24 caracteres ou um tipo único no grupo. Reutilize o ID retornado. Omita `target` para o próprio servidor MCP. O campo opcional `subject` aceita até 96 caracteres e 240 bytes UTF-8. Não inclua prompts, segredos, caminhos ou dados pessoais. A etiqueta desaparece após cinco minutos ou ao enviar `clear` sem assunto.

## Verificações de segurança e privacidade

**Testes** · 451 aprovados · 5 ignorados

**Segurança e privacidade** · 8/8 · `guard-privacy-0.25.0.zip`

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

Use o ID do Desenvolvedor DMG no Apple Silicon com macOS 14 ou posterior. Finalize os gravações primeiro. O aplicativo exibe 0.25.0. O download utiliza a versão de quatro partes 0.25.0.0 para atualizações automáticas. Verifique a imagem no seu pasta de download com o arquivo de somador adjacente.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Verifique o espaço livre e a cobertura das snapshots após a instalação. Um log de atividades sozinho não pode restaurar um arquivo.
