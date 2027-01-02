# AI Integrity Guard

[![Versão 0.25.1](badges/pt-BR/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Testes 457/457](badges/pt-BR/total.svg)](#segurança-e-transparência) [![Testes à parte 5/5](badges/pt-BR/separate.svg)](#segurança-e-transparência) [![Segurança e privacidade 8/8](badges/pt-BR/checks.svg)](#segurança-e-transparência) [![macOS Autenticado](badges/pt-BR/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Relatórios Assinados](badges/pt-BR/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Verificações do desenvolvedor e histórico de versões](#segurança-e-transparência)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · **Português do Brasil** · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Guia do usuário](https://suteki.github.io/ai-integrity-guard/0.25.1/pt-BR/)** · [Baixar para Mac](https://github.com/Suteki/ai-integrity-guard/releases) · [Notas da versão · 0.25.1](NOTES.pt-BR.md)

O **AI Integrity Guard** para macOS acompanha o que os agentes de programação com IA fazem e permite desfazer alterações indesejadas nos arquivos.

O Guard pode realizar um snapshot local do seu projeto antes que o agente inicie. Durante o funcionamento do agente, é possível ver quais arquivos ele modifica, quais ferramentas ele executa e onde ele se conecta. Revise as diferenças de uma ou mais sessões e restaure apenas os arquivos que desejar.

O Guard funciona sozinho. Combine-o com [Veil](https://github.com/Suteki/veil) para monitorar o trabalho em uma cópia mascarada do seu código.

[GateCheck](https://github.com/Suteki/gatecheck) verifica os ajustes de segurança do macOS, o DNS e os repositórios Git sem fazer alterações.

[Primeiro acesso](#instale-e-verifique-a-cobertura) · [Casos práticos](#trabalhar-com-agentes) · [Testar o Moonpost](#mantenha-a-rota-desfaça-a-alteração-do-combustível) · [Veil + Guard](#use-o-guard-com-o-veil) · [CLI / MCP](#terminal-e-mcp)

![De Kiro e cinco trabalhadores a dois arquivos selecionados e um registro de rollback](media/pt-BR/moonpost.gif)

*Moonpost, voo MP-07. Tela real de controle do Guard com agentes fictícios e tráfego. O demonstração altera cinco arquivos no disco e realiza o rollback de dois. Os valores de CPU, cota e token são exemplos.*

Os dados do Moonpost são fictícios, inclusive os identificadores de sessão e de cartão.

## Instale e verifique a cobertura

Para mudar o idioma, abra **Configurações** e use o menu de globo no canto superior direito.

1. Abra o DMG assinado e notarizado para processadores de silício da Apple no macOS 14 ou posterior. Arraste **AI Integrity Guard** para a pasta Aplicações e inicie-o lá. Mantenha uma cópia ativa. Finalize os registros antes de substituir o aplicativo.
2. Em **Configurações → Proteção**, conecte seu cliente. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code podem enviar hooks. Confirme a confiança no cliente, se solicitado, em seguida, inicie uma nova sessão. Para outro ferramenta, use o **Execução Protegida** e escolha o comando desejado.
3. Abra **Health Check** e execute o **Teste de Recuperação** nos arquivos descartáveis. Verifique a pasta do projeto, o espaço de reserva e o status de captura antes de depender de um rollback. Um hook conectado sozinho não prova que um snapshot existe.

[Conexões dos agentes](media/pt-BR/protection.png) · [Histórico de sessões](media/pt-BR/history.png) · [Atividade em tempo real](media/pt-BR/activity.png)

**Ajustes → Proteção → Proteção automática dos agentes**

Em uma instalação nova a caixa já vem marcada. Conecte cada cliente separadamente. Desmarque a caixa para pausar os snapshots automáticos e as verificações de endereços desses clientes. O Guard pede confirmação antes de encerrar gravações ativas. Ao fechar a janela, escolha **Manter em segundo plano** para manter a proteção. Se sair do Guard, abra o app manualmente para reativar o início automático.

![Instale e verifique a cobertura](media/pt-BR/protection.png)

[Proteção automática dos agentes](media/pt-BR/integrations.png) · [Monitoramento](media/pt-BR/monitoring.png)

## Trabalhar com agentes

**Vejo o Codex no mapa. Posso desfazer a próxima edição?** Confira a [conexão do agente](media/pt-BR/protection.png) e inicie outra conversa na pasta do projeto. Aguarde a confirmação do instantâneo dessa pasta. Se faltar espaço, adie a tarefa. Liberar espaço depois não recupera os arquivos originais.

**Dois agentes e eu alteramos o mesmo projeto.** Selecione as duas execuções no [histórico de sessões](media/pt-BR/history.png). Deixe `config.json` desmarcado para preservar suas alterações. Confira na prévia se a reversão inclui apenas os arquivos gerados.

**Uma nova habilidade quer acessar um domínio desconhecido.** Se o Guard pedir permissão, negue a solicitação. Confira [a origem da habilidade e quem a chamou](media/pt-BR/skills.png). Compare o domínio com o serviço esperado. Um IP compartilhado não identifica quem fez a chamada.

**O consumo de tokens disparou durante a noite.** Selecione o dia em [Estatísticas](media/pt-BR/statistics.png) e compare agentes e modelos. Se o aumento veio de entradas em cache, confira o valor cobrado pelo provedor.

![Feed de atividade](media/pt-BR/suspicious.png)

## Segurança e transparência

**0.25.1 · 2027-01-02** · Todos os 457 testes passaram. Os 5 testes ignorados na execução inicial passaram quando executados separadamente. A tabela mostra os resultados originais dos relatórios assinados.

O desenvolvedor assina um resumo dos testes, dos testes de carga e das verificações de segurança e privacidade deste instalador. Os testes ignorados são contados separadamente.

As verificações do desenvolvedor abrangem apenas as compilações e os cenários indicados. Não analisam o conteúdo criptografado nem descartam transferências em outros fluxos. Não constituem uma certificação independente.

| Versão | Compilação | Testes · aprovados | Ignorados | Segurança e privacidade | Relatórios |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Modo offline

Abra **Configurações → Privacidade** para ver o que permanece no seu Mac, quando o aplicativo se conecta e como verificar a cópia instalada. Ative o **modo offline** para pausar os checks de atualização, downloads, verificações de integridade remota e envio de feedback. Você poderá continuar verificando a assinatura local. O Guard também pausa o refresh da lista de ameaças, pesquisas de IP e conexões novas por meio do seu túnel gerenciado.

Habilite-o separadamente em cada aplicativo. Ele não isolará outros agentes, navegadores ou serviços do sistema. Desative para receber atualizações novamente.

![Modo offline](media/pt-BR/privacy.png)

### Verifique o instalador

Baixe o DMG e o `guard-privacy-0.25.1.zip` da mesma versão. Extraia o ZIP em uma pasta vazia e coloque o DMG nessa pasta. Confirme a impressão digital da chave pública por outro canal confiável. Execute os comandos nessa pasta pelo Terminal. Pare se alguma verificação falhar.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Acessibilidade](media/pt-BR/appearance.png)

## Mantenha a rota, desfaça a alteração do combustível

No demonstração do Moonpost, um agente melhora uma rotina de entrega, mas também reduz o reservatório de combustível e deixa um arquivo de depuração. Mantenha a nova rotina e desfaça as duas alterações indesejadas.

[Baixe Moonpost](examples/moonpost-guard.zip) e extraia em uma nova pasta. É possível realizar este exercício sem uma conta de modelo. O README incluído explica o comando de cópia.

1. Press **⌘N**, selecione apenas `Moonpost/Before`, escolha **Comando personalizado** e digite a seguinte linha.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. Escolha **Preparar Execução**. Verifique o caminho e o snapshot inicial, em seguida, escolha **Executar**. Abra a [sessão](media/pt-BR/session.png) e examine a [diferença de arquivo](media/pt-BR/files.png). Há 48 parcelas e três paradas, mas apenas 5% de combustível em reserva.
3. Selecione apenas `flight.json` e `debug.trace`. Escolha **Visualizar Revertimento… → Seguro**. Espera-se uma substituição e uma exclusão. Cancela se você ver outros caminhos.
4. Escolha **Roll Back · 2**. Verifique [o registro de rollback](media/pt-BR/result.png). O resguardo está de volta ao nível de 20%. O rastro desapareceu. A rota, o mapa e o teste permanecem ativos.

![Previsão segura com uma substituição e uma exclusão](media/pt-BR/rollback.png)

Você também pode inspecionar [um lote em execução no Agent Pulse](media/pt-BR/batch.png). Para várias execuções, selecione-as no **Histórico de Sessão** e revise a prévia combinada. O modo seguro ignora conflitos, lacunas e possíveis disputas de propriedade. Verifique edições sobrepostas antes de escolher uma política diferente. Crie um ponto de restauração antes de começar uma operação que envolva múltiplos agentes.

[Execução protegida](media/pt-BR/launch.png)

## Siga o trabalho

![Kiro, RTK, um anônimo e cinco ramificações de trabalhadores no Agent Pulse](media/pt-BR/tree.png)

Em **Agent Pulse**, abra um nó para visualizar seu pai, atividades observadas, tempo e detalhes de arquivo ou rede disponíveis. No replay, Kiro delega através do RTK e de um anonimizador para Codex, Antigravity, Claude Code e dois trabalhadores locais chamados Qwen3 e Qwen4. O exercício downloadável utiliza um único comando local.

- Compare [uso de recursos](media/pt-BR/resources.png) por processo. Use o Timeline para ver quando os trabalhos se sobrepuseram, ou Destinations para agrupar conexões. Esconda vistas não utilizadas no Settings.
- Em [Estatísticas](media/pt-BR/statistics.png), filtre o calendário por agente e modelo. A cor identifica o líder e a intensidade mostra a atividade combinada. Compare entradas, tokens em cache, saídas e quotas relatadas. Os ganhos com RTK são estimativas onde existem medições. Um valor ausente significa que o Guard não possui leitura.
- Revise a atividade [marcada](media/pt-BR/suspicious.png) e [habilidades](media/pt-BR/skills.png). Um download direcionado para um interpretador merece investigação. Verifique a origem, os arquivos e o chamador antes de remover uma habilidade. Um aviso sozinho não pode estabelecer intenção.

Na árvore em tempo real, escolha **Todos os grupos** ou **Por app**. Pressione ⌥⌘L, mova a visão geral para a tela desejada e escolha **Monitorar em tela cheia**. Pressione Esc para voltar.

Na comparação de texto, use **Apenas alterações** e **Mostrar espaços em branco** para encontrar edições invisíveis. Em **Aparência → Acessibilidade**, escolha um perfil de visão de cores ou ative formas e padrões.

Em **Todos os grupos**, ative **Ativo apenas** para ver os ramos ativos e seus nós superiores. Mova a janela para o monitor desejado e abra um cartão em tela cheia. Esc volta à visualização anterior. **Minimizar para faixa** mantém o monitoramento. Clique no grupo minimizado ou escolha **Restaurar tudo**.

Abra o cartão RTK ou bash para ver o resumo do comando e o nome do teste, se disponível. As reticências indicam argumentos ocultos. Confira o PID e o protocolo da conexão. Uma correspondência de endereço e porta ou uma solicitação simultânea ao modelo é apenas um indício do motivo do tráfego. Desative **Mostrar detalhes da tarefa no Agent Pulse** antes de compartilhar a tela.

![Resumo do comando](media/pt-BR/command.png)

![Conexão de rede](media/pt-BR/destination.png)

### Investigar uma alteração entre dois eventos

**Agent Pulse → Mapa → Replay**

Escolha um agente ou projeto. Arraste o cursor até uma alteração de arquivo e mude de visualização para conferir a atividade de rede no mesmo momento. Marque o evento como favorito. **Pausar em riscos** pausa a reprodução enquanto a gravação continua.

**Comparar → Snapshots**

Segure Shift e arraste para marcar A e B. Compare os eventos ou use **Relatório** para exportar os totais em PDF ou TXT. Na janela principal, selecione sessões completas e confira a prévia da reversão. Os snapshots cobrem sessões inteiras. Os filtros de eventos não restringem a seleção de arquivos.

Use os favoritos para definir A e B. Em **Comparar → Arquivos**, clique em um evento de arquivo para ir até ele mesmo sem instantâneo. O total de riscos e o relatório acompanham o intervalo. A comparação de conteúdo exige instantâneos. Os filtros não restringem a reversão aos arquivos visíveis.

![Replay](media/pt-BR/review.gif)

[Visão geral](media/pt-BR/replay.png) · [Replay · Comparar](media/pt-BR/interval.png) · [Replay · Arquivos](media/pt-BR/interval-files.png) · [Atalhos e preferências](media/pt-BR/views.png)

## Decida quais solicitações podem avançar

![Uma solicitação por subdomínio fictício corresponde ao domínio pai](media/pt-BR/prompt.png)

Em **Segurança → Firewall do Agente**, escolha **Proteção Inteligente**. Em **Segurança → Lista de Riscos**, escolha **Perguntar**. Abra a [lista de destinos](media/pt-BR/threats.png), adicione `orbit.example` e escolha a política de prompt para chamadas de ferramentas suportadas. Neste exemplo, `data.orbit.example` corresponde à regra. Bloqueie ou permita a chamada uma única vez, nessa sessão, ou por meio de uma regra salva. Remova uma exceção quando ela não for mais necessária.

- Use **Monitoramento** para observar conexões, **Pergunte Primeiro** para revisar destinos desconhecidos ou **Bloqueio** para restrição de requisições a permissões explícitas. Defina a regra no escopo do host, porta, agente e duração desejada. Use **Arquivo** para importar ou exportar uma lista. Um URL contribui apenas com o seu host. Revise a lista opcional HaGeZi antes de aplicá-la ou ativar o refresh automático.
- Para um comando protegido compatível, habilite **Gerenciar HTTPS**. O cliente precisa de um proxy CONNECT autenticado. [Fechar conexão](media/pt-BR/connection.png) encerra um fluxo gerenciado. Adicione uma regra de bloqueio para impedir uma nova conexão protegida. A imagem utiliza um fluxo simulado.
- Verifique as [regras de arquivos e pastas](media/pt-BR/access.png) separadamente. Confira o [modo de proteção ativo](media/pt-BR/firewall.png) antes de executar um agente.

**Esta versão não inclui um filtro de rede do sistema.** As regras se aplicam aos hooks compatíveis do cliente e ao túnel gerenciado. Outros fluxos de tráfego podem passar. Mantenha as ferramentas de segurança da empresa, as VPNs e o gerenciamento de dispositivos.

## Use o Guard com o Veil

Veil → **Verificação de privacidade → Exclusões do projeto → Usar regras do .gitignore**

As regras valem também para subpastas e arquivos rastreados pelo Git. Desmarque a opção para verificar esses arquivos também.

Prepare uma cópia mascarada no Veil, ative a proteção com o Guard e verifique a sessão no Agent Pulse. [Inspeção da transferência](media/pt-BR/handoff.png) para comandos relatados, tentativas de alcançar a origem e denegações. O exemplo separado do Codex registra três comandos, uma tentativa de alcançar a fonte e uma denegação relatada. O número de acessos depende dos caminhos relatados pelo cliente. Revise os nomes restaurados no Veil e salve a proposta separadamente. Decida o que commitar no seu repositório.

![Use o Guard com o Veil](media/pt-BR/handoff.png)

## Terminal e MCP

Use o executável que possui o canal em execução. Esses comandos verificam a inscrição, o armazenamento e a recuperação.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

Abra **Ajustes → Diagnóstico → Configurar o MCP**, escolha o cliente e confira a configuração. Reinicie o cliente e chame `guard_status`. Para usar `guard_preflight`, ative **Tarefas protegidas com aprovação** e reinicie o cliente. A execução protegida exige um instantâneo completo e sua aprovação em até 90 segundos. Exporte o relatório em PDF ou TXT na prévia.

![Diagnóstico](media/pt-BR/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Atualize o mesmo cartão a cada etapa. Informe o ID de 24 caracteres ou um tipo único no grupo. Reutilize o ID retornado. Omita `target` para o próprio servidor MCP. O campo opcional `subject` aceita até 96 caracteres e 240 bytes UTF-8. Não inclua prompts, segredos, caminhos ou dados pessoais. A etiqueta desaparece após cinco minutos ou ao enviar `clear` sem assunto.

![Meta informada pelo agente](media/pt-BR/goal.png)

[Isolamento](media/pt-BR/isolation.png)

## Mantenha um caminho de recuperação

Em **Pontos de Recuperação**, salve o estado atual de uma pasta antes de uma tarefa longa. Em **Configurações → Armazenamento**, verifique a retenção e o espaço livre ou escolha um armazenamento externo. Um snapshot agendado exige que o Guard esteja em execução. Um backup do Time Machine é uma opção de recuperação separada.

Use **Gerenciar dados…** para exportar o histórico criptografado. Armazene a chave separadamente e verifique o arquivo antes de apagá-lo. Importe apenas arquivos que você confie. Para um relatório, escolha as seções que deseja compartilhar, em vez de exportar o histórico.

![Mantenha um caminho de recuperação](media/pt-BR/storage.png)

[Histórico do Guard](media/pt-BR/archive.png) · [Pontos de restauração](media/pt-BR/point.png)

## Antes de depender do rollback

- Confirme **Snapshot pronto** para o projeto exato. Espaço insuficiente, permissões ausentes ou pasta indisponível podem deixar apenas um registro de atividade. Mantenha um backup independente.
- Um snapshot de pasta pode incluir arquivos ocultos e credenciais. Proteja os arquivos exportados. Leia os relatórios antes de compartilhá-los. Apagar o histórico pode remover as versões necessárias para recuperação.
- Alterações feitas por outro processo no mesmo diretório podem aparecer no mesmo diferencial. O rollback não consegue recuperar dados enviados, desfazer chamadas de API remota ou restaurar o Mac inteiro.
- Uma conexão pode transportar muitas requisições. Tráfego criptografado, processos filhos e ferramentas fora dos hooks suportados podem ser visíveis apenas parcialmente. Use um sistema convidado isolado para trabalhos que não devem atingir o original.

![Antes de depender do rollback](media/pt-BR/space.png)
