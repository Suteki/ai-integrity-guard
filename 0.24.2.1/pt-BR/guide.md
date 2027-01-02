# AI Integrity Guard · 0.24.2.1

[Guia do usuário](https://suteki.github.io/ai-integrity-guard/0.24.2.1/pt-BR/) · [Baixar para Mac](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### Primeiros passos

- [Visão geral](#overview)
- [Instale e verifique a cobertura](#install)
- [Trabalhar com agentes](#cases)
- [Antes de depender do rollback](#limits)

### Projeto de exemplo

- [Mantenha a rota, desfaça a alteração do combustível](#moonpost)

### Guias práticos

- [Proteção automática dos agentes](#g-connect)
- [Execução protegida](#g-run)
- [Feed de atividade](#g-activity)
- [Siga o trabalho](#pulse)
- [Replay](#replay)
- [Histórico de sessões](#g-history)
- [Pontos de restauração](#g-points)
- [Histórico do Guard](#g-storage)
- [Firewall dos agentes](#g-rules)
- [Decida quais solicitações podem avançar](#firewall)
- [Habilidades](#g-skills)
- [Estatísticas](#g-reports)
- [Isolamento](#g-isolation)
- [Diagnóstico](#g-recovery)
- [Use o Guard com o Veil](#connected)
- [Mantenha um caminho de recuperação](#recovery)

### Referência

- [Atalhos e preferências](#shortcuts)
- [Acessibilidade](#accessibility)
- [Terminal e MCP](#terminal)
- [Referência da CLI](#cli-reference)
- [Ferramentas MCP](#mcp-tools)
- [Modo offline](#offline)
- [Controle uma tarefa em execução](#cancel)
- [Notas da versão](#release)

<a id="overview"></a>

## Visão geral

O **AI Integrity Guard** para macOS acompanha o que os agentes de programação com IA fazem e permite desfazer alterações indesejadas nos arquivos.

O Guard pode realizar um snapshot local do seu projeto antes que o agente inicie. Durante o funcionamento do agente, é possível ver quais arquivos ele modifica, quais ferramentas ele executa e onde ele se conecta. Revise as diferenças de uma ou mais sessões e restaure apenas os arquivos que desejar.

O Guard funciona sozinho. Combine-o com [Veil](https://suteki.github.io/veil/0.24.2.1/pt-BR/) para monitorar o trabalho em uma cópia mascarada do seu código.

[GateCheck](https://github.com/Suteki/gatecheck) verifica os ajustes de segurança do macOS, o DNS e os repositórios Git sem fazer alterações.

![De Kiro e cinco trabalhadores a dois arquivos selecionados e um registro de rollback](../media/pt-BR/moonpost.gif)

*Moonpost, voo MP-07. Tela real de controle do Guard com agentes fictícios e tráfego. O demonstração altera cinco arquivos no disco e realiza o rollback de dois. Os valores de CPU, cota e token são exemplos.*

<a id="install"></a>

## Instale e verifique a cobertura

[Baixar para Mac · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Abrir o app novamente leva à janela ativa da mesma conta do macOS. CLI e MCP podem funcionar em paralelo.

Para mudar o idioma, abra **Configurações** e use o menu de globo no canto superior direito.

![Configurações](../media/pt-BR/appearance.png)

1. Abra o DMG assinado e notarizado para processadores de silício da Apple no macOS 14 ou posterior. Arraste **AI Integrity Guard** para a pasta Aplicações e inicie-o lá. Mantenha uma cópia ativa. Finalize os registros antes de substituir o aplicativo.

   ![1 · AI Integrity Guard](../media/pt-BR/welcome.png)

2. Em **Configurações → Proteção**, conecte seu cliente. Codex Desktop e CLI, Antigravity, Gemini CLI e Claude Code podem enviar hooks. Confirme a confiança no cliente, se solicitado, em seguida, inicie uma nova sessão. Para outro ferramenta, use o **Execução Protegida** e escolha o comando desejado.

   ![2 · Proteção automática dos agentes](../media/pt-BR/protection.png)

3. Abra **Health Check** e execute o **Teste de Recuperação** nos arquivos descartáveis. Verifique a pasta do projeto, o espaço de reserva e o status de captura antes de depender de um rollback. Um hook conectado sozinho não prova que um snapshot existe.

   ![3 · Diagnóstico](../media/pt-BR/health.png)

[Conexões dos agentes](../media/pt-BR/protection.png) · [Histórico de sessões](../media/pt-BR/history.png) · [Atividade em tempo real](../media/pt-BR/activity.png)

<a id="cases"></a>

## Trabalhar com agentes

**Vejo o Codex no mapa. Posso desfazer a próxima edição?** Confira a [conexão do agente](../media/pt-BR/protection.png) e inicie outra conversa na pasta do projeto. Aguarde a confirmação do instantâneo dessa pasta. Se faltar espaço, adie a tarefa. Liberar espaço depois não recupera os arquivos originais.

![Proteção automática dos agentes](../media/pt-BR/protection.png)

**Dois agentes e eu alteramos o mesmo projeto.** Selecione as duas execuções no [histórico de sessões](../media/pt-BR/history.png). Deixe `config.json` desmarcado para preservar suas alterações. Confira na prévia se a reversão inclui apenas os arquivos gerados.

![Histórico de sessões](../media/pt-BR/history.png)

**Uma nova habilidade quer acessar um domínio desconhecido.** Se o Guard pedir permissão, negue a solicitação. Confira [a origem da habilidade e quem a chamou](../media/pt-BR/skills.png). Compare o domínio com o serviço esperado. Um IP compartilhado não identifica quem fez a chamada.

![Habilidades](../media/pt-BR/skills.png)

**O consumo de tokens disparou durante a noite.** Selecione o dia em [Estatísticas](../media/pt-BR/statistics.png) e compare agentes e modelos. Se o aumento veio de entradas em cache, confira o valor cobrado pelo provedor.

![Estatísticas](../media/pt-BR/statistics.png)

<a id="limits"></a>

## Antes de depender do rollback

- Confirme **Snapshot pronto** para o projeto exato. Espaço insuficiente, permissões ausentes ou pasta indisponível podem deixar apenas um registro de atividade. Mantenha um backup independente.
- Um snapshot de pasta pode incluir arquivos ocultos e credenciais. Proteja os arquivos exportados. Leia os relatórios antes de compartilhá-los. Apagar o histórico pode remover as versões necessárias para recuperação.
- Alterações feitas por outro processo no mesmo diretório podem aparecer no mesmo diferencial. O rollback não consegue recuperar dados enviados, desfazer chamadas de API remota ou restaurar o Mac inteiro.
- Uma conexão pode transportar muitas requisições. Tráfego criptografado, processos filhos e ferramentas fora dos hooks suportados podem ser visíveis apenas parcialmente. Use um sistema convidado isolado para trabalhos que não devem atingir o original.

![Registro apenas · Sem snapshot](../media/pt-BR/space.png)

<a id="moonpost"></a>

## Mantenha a rota, desfaça a alteração do combustível

No demonstração do Moonpost, um agente melhora uma rotina de entrega, mas também reduz o reservatório de combustível e deixa um arquivo de depuração. Mantenha a nova rotina e desfaça as duas alterações indesejadas.

[Baixe Moonpost](../examples/moonpost-guard.zip) e extraia em uma nova pasta. É possível realizar este exercício sem uma conta de modelo. O README incluído explica o comando de cópia.

1. Press **⌘N**, selecione apenas `Moonpost/Before`, escolha **Comando personalizado** e digite a seguinte linha.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Execução protegida](../media/pt-BR/launch.png)

2. Escolha **Preparar Execução**. Verifique o caminho e o snapshot inicial, em seguida, escolha **Executar**. Abra a [sessão](../media/pt-BR/session.png) e examine a [diferença de arquivo](../media/pt-BR/files.png). Há 48 parcelas e três paradas, mas apenas 5% de combustível em reserva.

   ![2 · Histórico de sessões · Moonpost](../media/pt-BR/session.png) ![2 · Arquivos → Antes / Depois / Diferença](../media/pt-BR/files.png)

3. Selecione apenas `flight.json` e `debug.trace`. Escolha **Visualizar Revertimento… → Seguro**. Espera-se uma substituição e uma exclusão. Cancela se você ver outros caminhos.

   ![3 · Previsão segura com uma substituição e uma exclusão](../media/pt-BR/rollback.png)

4. Escolha **Roll Back · 2**. Verifique [o registro de rollback](../media/pt-BR/result.png). O resguardo está de volta ao nível de 20%. O rastro desapareceu. A rota, o mapa e o teste permanecem ativos.

   ![4 · Histórico de sessões · Moonpost](../media/pt-BR/result.png)

Você também pode inspecionar [um lote em execução no Agent Pulse](../media/pt-BR/batch.png). Para várias execuções, selecione-as no **Histórico de Sessão** e revise a prévia combinada. O modo seguro ignora conflitos, lacunas e possíveis disputas de propriedade. Verifique edições sobrepostas antes de escolher uma política diferente. Crie um ponto de restauração antes de começar uma operação que envolva múltiplos agentes.

![Selecionar sessões → Ver alterações → Prévia da reversão](../media/pt-BR/batch.png)

<a id="g-connect"></a>

## Proteção automática dos agentes

**Ajustes → Proteção → Proteção automática dos agentes** · Ativado por padrão para agentes conectados. Desmarque a caixa para pausar a gravação automática e a verificação de endereços. A escolha permanece ao reconectar.

![Ajustes → Proteção → Proteção automática dos agentes](../media/pt-BR/paused.png)

Teste a integração em um projeto descartável. Peça ao agente que crie apenas `check.txt` e abra o registro correspondente no Guard.

1. **Ajustes → Proteção → Proteção automática dos agentes → Conectar** (⌘,). Conecte os clientes que você usa e inicie uma nova sessão.

2. **Verificar canal**. O teste só confirma a comunicação. Não cria snapshots.

   ![1–2 · Proteção automática dos agentes](../media/pt-BR/protection.png)

3. Antes de usar o projeto real, procure o status **Snapshot pronto**.

   ![3 · Snapshot pronto](../media/pt-BR/session.png)

### Cliente

- **Codex Desktop / CLI** · Aprove os comandos do Guard em Hooks. A gravação vai da solicitação ao aviso de conclusão.
- **Antigravity** · Várias chamadas ao modelo podem pertencer à mesma gravação. Aguarde o fim da solicitação principal.
- **Gemini CLI** · Confira o início e o fim do turno do agente ou o encerramento da sessão.
- **Claude Code** · Confira a solicitação e o evento de parada, falha ou fim da sessão.

**Registro apenas · Sem snapshot**. Confira a reserva de espaço livre ou teste uma pasta menor. Só o registro não permite restaurar arquivos.

![Registro apenas · Sem snapshot](../media/pt-BR/space.png)

**Desconectar**. Aguarde a conclusão da tarefa antes de desconectar o cliente.

<a id="g-run"></a>

## Execução protegida

Escolha uma pasta vazia fora do repositório. Execute `touch check.txt` uma vez. Deve aparecer um único arquivo novo.

1. **⌘N → Escolher Pasta → Comando personalizado**. Escolha um comando não interativo sem senhas ou chaves.

   ![1 · Execução protegida](../media/pt-BR/launch.png)

2. **Proteger outra pasta**. Confira os arquivos ocultos e as pastas adicionais.

   ![2 · Proteger outra pasta](../media/pt-BR/folders.png)

3. **Preparar execução → Executar** → Arquivos → Diferença

   ![3 · Arquivos → Antes / Depois / Diferença](../media/pt-BR/files.png)

**Ajustes → Integrações → Adicionar agente personalizado**. Selecione o executável do agente. Um interpretador compartilhado como o Node.js pode incluir processos não relacionados.

**Cursor / GitHub Copilot** · **Integrações → Copiar Configurações do Evento**. Revise o trecho e incorpore as entradas relevantes aos ajustes do cliente. Apenas copiar não muda nada. Eventos por si só não geram um snapshot.

![Ajustes → Integrações → Adicionar agente personalizado](../media/pt-BR/integrations.png)

**Ajustes → Monitoramento → Detectar processos do agente em segundo plano**. Os eventos de pasta não conseguem identificar quem alterou um arquivo. Crie um ponto de restauração antes de fazer alterações.

![Ajustes → Monitoramento → Detectar processos do agente em segundo plano](../media/pt-BR/monitoring.png)

<a id="g-activity"></a>

## Feed de atividade

Se um processo lê um arquivo enquanto outro envia dados, confira quem iniciou cada um antes de relacionar os eventos.

1. **⇧⌘L → Agent Pulse → Árvore**. Pesquise pelo PID e abra o nó filho. Confira o processo pai e o tempo decorrido.

   ![1 · Agent Pulse](../media/pt-BR/tree.png)

2. **Recursos**. Totais dos agentes incluem processos filhos. Os gráficos são relativos ao valor máximo em cada coluna.

   ![2 · Recursos](../media/pt-BR/resources.png)

3. **Destinos**. Setas indicam a direção do tráfego. Um endereço compartilhado não estabelece comunicação entre agentes.

   ![3 · Destinos](../media/pt-BR/destinations.png)

4. **⇧⌘A → Feed de atividade → 15 min → Pausar**. Só a exibição fica em pausa. A gravação continua.

5. **Exibir apenas entradas marcadas** · Caminho, agente ou endereço

   ![4–5 · Feed de atividade](../media/pt-BR/activity.png)

**Rede → Diagnósticos desta execução** · Recebido / Enviado / Conexões / Solicitações de integração

![Rede → Diagnósticos desta execução](../media/pt-BR/session.png)

<a id="pulse"></a>

## Siga o trabalho

![Agent Pulse](../media/pt-BR/tree.png)

Em **Agent Pulse**, abra um nó para visualizar seu pai, atividades observadas, tempo e detalhes de arquivo ou rede disponíveis. No replay, Kiro delega através do RTK e de um anonimizador para Codex, Antigravity, Claude Code e dois trabalhadores locais chamados Qwen3 e Qwen4. O exercício downloadável utiliza um único comando local.

![Agent Pulse · PID](../media/pt-BR/processes.png) ![Agent Pulse · Siga o trabalho](../media/pt-BR/board.png)


- Compare [uso de recursos](../media/pt-BR/resources.png) por processo. Use o Timeline para ver quando os trabalhos se sobrepuseram, ou Destinations para agrupar conexões. Esconda vistas não utilizadas no Settings.

![Recursos](../media/pt-BR/resources.png) ![Agent Pulse · Feed de atividade](../media/pt-BR/timeline.png) ![Destinos](../media/pt-BR/destinations.png) ![Atalhos e preferências](../media/pt-BR/views.png)

- Em [Estatísticas](../media/pt-BR/statistics.png), filtre o calendário por agente e modelo. A cor identifica o líder e a intensidade mostra a atividade combinada. Compare entradas, tokens em cache, saídas e quotas relatadas. Os ganhos com RTK são estimativas onde existem medições. Um valor ausente significa que o Guard não possui leitura.

![Estatísticas](../media/pt-BR/statistics.png)

- Revise a atividade [marcada](../media/pt-BR/suspicious.png) e [habilidades](../media/pt-BR/skills.png). Um download direcionado para um interpretador merece investigação. Verifique a origem, os arquivos e o chamador antes de remover uma habilidade. Um aviso sozinho não pode estabelecer intenção.

![Segurança → Atividade](../media/pt-BR/suspicious.png) ![Habilidades](../media/pt-BR/skills.png)

<a id="replay"></a>

## Replay

**Todos os grupos → Por app** · Compare todos os grupos ou agrupe os processos por app. Dois PIDs podem pertencer à mesma conversa.

![Agent Pulse · Siga o trabalho](../media/pt-BR/board.png)

**⌥⌘L** · **Monitorar em tela cheia** · Primeiro mova a janela para a tela desejada. Pressione Esc para voltar.

### Agent Pulse → Mapa → Replay

Escolha agente, projeto e canais. Clique na linha do tempo ou use ← e → quando ela estiver em foco. A barra de espaço inicia ou pausa a reprodução. Mudar de visualização mantém a posição.

![Replay](../media/pt-BR/replay.png)

**Pausar em riscos** · Pausa a reprodução nos eventos sinalizados. A gravação continua.

**Adicionar marcador → Marcadores** · Salve o evento atual e volte a ele pelo menu ao lado. Limpar o histórico remove os marcadores.

![Replay](../media/pt-BR/clock.png)

### Intervalo selecionado

**Comparar → Eventos** · Defina A e B ou arraste com Shift pressionado. Os filtros de eventos limitam a lista. Compare o primeiro e o último instantâneo disponíveis no intervalo. A diferença não mostra quem editou o arquivo nem quando.

**Comparar → Snapshots → Prévia da reversão** · Na janela principal, escolha sessões completas com os dois instantâneos. Os filtros de eventos não limitam os arquivos. Confira os caminhos e desmarque as alterações que deseja manter antes de confirmar. O Guard ignora conflitos.

![Comparar → Eventos](../media/pt-BR/interval.png)

**Relatório** · Exporte o intervalo selecionado ou visível em PDF ou TXT.

![Estatísticas · PDF](../media/pt-BR/summary.png)

<a id="g-history"></a>

## Histórico de sessões

Se dois agentes alteraram `route.json`, pause os dois e salve suas próprias alterações à parte.

1. **⌘2 → ⌘F** · Projeto, arquivo, agente ou PID. Sessões sem snapshots estão no log. Elas não podem confirmar que os arquivos permaneceram inalterados.

   ![1 · Histórico de sessões](../media/pt-BR/history.png)

2. **Alterar mapa** → `route.json`

   ![2 · Alterar mapa](../media/pt-BR/session.png)

3. **Arquivos → Antes / Depois / Diferença**. Confira se a versão posterior inclui alguma alteração que você quer manter.

   ![3 · Arquivos → Antes / Depois / Diferença](../media/pt-BR/files.png)

4. **Selecionar sessões → Ver alterações → Prévia da reversão** (⇧⌘R). Selecione as duas execuções. Limpe os filtros e confira todos os caminhos selecionados, inclusive as exclusões, antes de confirmar.

   ![4 · Selecionar sessões → Ver alterações → Prévia da reversão](../media/pt-BR/batch.png)

### Prévia da reversão

- **Seguro**. Ignora conflitos, lacunas e alterações de autoria incerta.
- **Mesclar edições**. Mantém edições de texto compatíveis. Ignora arquivos com conflitos pendentes.
- **Restauração completa**. Restaura os caminhos de cada projeto ao início da primeira sessão selecionada. Alterações posteriores podem ser sobrescritas.

![Histórico de sessões](../media/pt-BR/rollback.png)

**Desfazer reversão**. Para desfazer a reversão, abra o novo registro, revise o plano inverso e confirme. Se houver vários projetos, confira cada registro separadamente.

![Histórico de sessões · Moonpost](../media/pt-BR/result.png)

<a id="g-points"></a>

## Pontos de restauração

Salve o estado inicial antes de uma migração. Inclua a data no nome.

1. **⇧⌘S → Nome do ponto de restauração → Salvar ponto de restauração**. Aguarde o fim das gravações em disco. Confira a pasta e os itens ignorados.

   ![1 · Pontos de restauração](../media/pt-BR/point.png)

2. **Pontos de restauração → Comparar com Mac**. Depois da migração, compare as versões e selecione apenas os caminhos que deseja restaurar.

   ![2 · Arquivos → Antes / Depois / Diferença](../media/pt-BR/files.png)

3. **Ajustes → Armazenamento → Agendar enquanto o Guard estiver em execução → Escolher pasta para agendamento**. Escolha um intervalo e mantenha o Guard em execução.

   ![3 · Ajustes → Armazenamento → Gerenciar dados](../media/pt-BR/storage.png)

4. **Escolher armazenamento externo**. Use uma unidade compatível com capacidade pelo menos igual à do disco interno. Mantenha-a conectada para ler as versões.

   ![4 · Escolher armazenamento externo](../media/pt-BR/drives.png)

**Iniciar backup com Time Machine**. Primeiro, configure um disco Time Machine no System Settings. Os pontos de restauração do Guard funcionam de forma independente.

<a id="g-storage"></a>

## Histórico do Guard

Antes de trocar de Mac, finalize as gravações e conecte as unidades com versões salvas.

1. **Ajustes → Armazenamento → Gerenciar dados** · Histórico do Guard

   ![1 · Ajustes → Armazenamento → Gerenciar dados](../media/pt-BR/storage.png) ![1 · Histórico do Guard](../media/pt-BR/archive.png)

2. **Exportar → Chave salva → Escolha a pasta e exporte**. Salve o arquivo fora do projeto.

   ![2 · Exportar → Chave salva → Escolha a pasta e exporte](../media/pt-BR/export.png)

3. **Importar → Escolha um arquivo de arquivamento → Chave de arquivamento → Verificar arquivação**. Guarde a chave separadamente. Verifique o arquivo antes de limpar o histórico.

4. **Importar**. Importe apenas seus próprios arquivos. Os projetos ficam intactos.

   ![3–4 · Importar → Escolha um arquivo de arquivamento → Chave de arquivamento → Verificar arquivação](../media/pt-BR/import.png)

**Limpar tudo**. A limpeza inclui pontos fixados e versões associadas nas unidades conectadas.

![Limpar tudo](../media/pt-BR/clear.png)

<a id="g-rules"></a>

## Firewall dos agentes

Teste com um domínio fictício antes de decidir por quanto tempo autorizar um serviço real.

1. **Segurança → Firewall dos agentes → Proteção inteligente**. Só há proteção para chamadas de ferramentas compatíveis e o túnel gerenciado.

   ![1 · Firewall dos agentes](../media/pt-BR/firewall.png)

2. **Lista de riscos → Perguntar**. Adicione `orbit.example`. A regra também cobre `data.orbit.example`.

   ![2 · Lista de riscos → Perguntar](../media/pt-BR/threats.png)

3. **Permitir uma vez / Sessão atual**. Uma chamada ou conexão, ou até o fim do turno ou da execução protegida.

   ![3 · Permitir uma vez / Sessão atual](../media/pt-BR/prompt.png)

4. **Exceções → Revogar**. Bloqueios explícitos têm prioridade.

   ![4 · Exceções → Revogar](../media/pt-BR/access.png)

**Adicionar regra → Destino → Porta → Duração** · Por 1 hora / Por 24 horas

![Adicionar regra → Destino → Porta → Duração](../media/pt-BR/firewall.png)

**Lista de riscos → Arquivo** · Importar / Exportar lista pessoal / Exportar lista completa

**HaGeZi TIF Mini** · Download → Aplicar → Atualização a cada 8 horas

![HaGeZi TIF Mini](../media/pt-BR/threats.png)

**Gerenciar HTTPS → Encerrar conexão**. Para um comando protegido, use um cliente compatível com proxy CONNECT autenticado. Isso pode interromper uma transferência. O agente pode se reconectar

![Gerenciar HTTPS → Encerrar conexão](../media/pt-BR/connection.png)

**Lista de bloqueio dos agentes → Bloquear pasta**. A pasta e todo o conteúdo serão bloqueados a partir da próxima execução protegida. As regras se aplicam a todos os agentes em lançamentos protegidos. Permissões para outros aplicativos permanecem iguais.

![Lista de bloqueio dos agentes → Bloquear pasta](../media/pt-BR/blocks.png)

<a id="firewall"></a>

## Decida quais solicitações podem avançar

![Uma solicitação por subdomínio fictício corresponde ao domínio pai](../media/pt-BR/prompt.png)

Em **Segurança → Firewall do Agente**, escolha **Proteção Inteligente**. Em **Segurança → Lista de Riscos**, escolha **Perguntar**. Abra a [lista de destinos](../media/pt-BR/threats.png), adicione `orbit.example` e escolha a política de prompt para chamadas de ferramentas suportadas. Neste exemplo, `data.orbit.example` corresponde à regra. Bloqueie ou permita a chamada uma única vez, nessa sessão, ou por meio de uma regra salva. Remova uma exceção quando ela não for mais necessária.

![Firewall dos agentes](../media/pt-BR/firewall.png) ![Lista de riscos → Perguntar](../media/pt-BR/threats.png)

- Use **Monitoramento** para observar conexões, **Pergunte Primeiro** para revisar destinos desconhecidos ou **Bloqueio** para restrição de requisições a permissões explícitas. Defina a regra no escopo do host, porta, agente e duração desejada. Use **Arquivo** para importar ou exportar uma lista. Um URL contribui apenas com o seu host. Revise a lista opcional HaGeZi antes de aplicá-la ou ativar o refresh automático.
- Para um comando protegido compatível, habilite **Gerenciar HTTPS**. O cliente precisa de um proxy CONNECT autenticado. [Fechar conexão](../media/pt-BR/connection.png) encerra um fluxo gerenciado. Adicione uma regra de bloqueio para impedir uma nova conexão protegida. A imagem utiliza um fluxo simulado.
- Verifique as [regras de arquivos e pastas](../media/pt-BR/access.png) separadamente. Confira o [modo de proteção ativo](../media/pt-BR/firewall.png) antes de executar um agente.

![Gerenciar HTTPS → Encerrar conexão](../media/pt-BR/connection.png) ![Exceções → Revogar](../media/pt-BR/access.png)

**Esta versão não inclui um filtro de rede do sistema.** As regras se aplicam aos hooks compatíveis do cliente e ao túnel gerenciado. Outros fluxos de tráfego podem passar. Mantenha as ferramentas de segurança da empresa, as VPNs e o gerenciamento de dispositivos.

<a id="g-skills"></a>

## Habilidades

Se um script desconhecido for executado, compare o caminho da habilidade no evento com as cópias instaladas.

![Habilidades](../media/pt-BR/groups.png)

1. **⇧⌘K → Habilidades → Biblioteca** · Procurar habilidades

   ![1 · ⇧⌘K → Habilidades → Biblioteca](../media/pt-BR/library.png)

2. **Segurança → Habilidades → Verificar agora**. O Guard analisa instruções e scripts localmente sem executá-los. Revise as flags no contexto. Uma varredura sem correspondências não garante segurança.

3. **Escaneamento no lançamento**. Expanda um alerta. Leia a linha no contexto do arquivo e confira os arquivos ignorados.

   ![2–3 · Habilidades](../media/pt-BR/skills.png)

4. **Biblioteca → Mover para Lixeira**. Aguarde o fim do uso da habilidade. A remoção afeta a pasta inteira e todos os agentes que a compartilham. Se necessário, recupere-a do Lixo.

   ![4 · ⇧⌘K → Habilidades → Biblioteca](../media/pt-BR/library.png)

**Segurança → Atividade** · Baixado direcionado para um interpretador / Alterações no início ou no hook / Endereço na lista de riscos

![Segurança → Atividade](../media/pt-BR/suspicious.png)

<a id="g-reports"></a>

## Estatísticas

Se o consumo disparar, compare o mesmo dia com e sem as entradas em cache.

1. **⇧⌘U → Agentes e modelos → Excluindo cache**. Escolha as Sessões no calendário para fontes sem contagem de tokens.

2. **Calendário de atividade → Diária / Semanal / Cumulativo** · Exibir classificação

3. **Fontes de dados e quotas**. As cotas independem do período escolhido.

   ![1–3 · Estatísticas](../media/pt-BR/statistics.png)

4. **Relatório → Relatar conteúdo → Exibir gráficos → PDF / TXT**

   ![4 · Estatísticas · PDF](../media/pt-BR/summary.png)

**Visão geral → Relatório → Relatório completo**. Escolha as seções necessárias ou o relatório completo. Revise a prévia antes de compartilhar.

![Estatísticas · TXT](../media/pt-BR/text.png)

<a id="g-isolation"></a>

## Isolamento

Reserve espaço para um disco virtual de 64 GiB e uma cópia de trabalho. Use um projeto de teste sem dados sigilosos.

1. **Isolamento → Criar a partir do IPSW → Pasta vazia → Configurar sistema base**. Instale as ferramentas e desligue o sistema convidado.

2. **Escolha o projeto → Executar cópia separada**. Confira os arquivos ocultos em `Input`. Execute o agente no sistema convidado. Salve os resultados em `Export/Project` ou `Export/Other` e desligue o sistema convidado.

   ![1–2 · Isolamento → Criar a partir do IPSW → Pasta vazia → Configurar sistema base](../media/pt-BR/isolation.png)

3. **Revisar seleção → Apenas arquivos do projeto**. Confira os caminhos relativos e o plano de importação antes de confirmar.

4. **Todas as alterações → Escolha o destino para outros resultados**. Escolha uma pasta separada para os resultados adicionais.

   ![3–4 · Revisar seleção → Apenas arquivos do projeto](../media/pt-BR/guest-import.png)

<a id="g-recovery"></a>

## Diagnóstico

Se um agente aparecer sem um snapshot utilizável, verifique a proteção antes da próxima solicitação.

1. **Ajustes → Diagnóstico → Pontuação de Proteção · 24 horas**. Porcentagem das gravações automáticas concluídas com snapshots completos.

2. **Teste de recuperação**. O teste usa um projeto temporário. O sucesso do teste não verifica os snapshots anteriores.

3. **Histórico e Keychain**. Verificar acesso à chave e ao diário.

   ![1–3 · Diagnóstico](../media/pt-BR/health.png)

4. **Exportando diagnósticos**. Apenas verifique resultados e contagens. Sem caminhos, conteúdos de arquivos ou chaves.

   ![4 · JSON · Diagnóstico](../media/pt-BR/diagnostics.png)

**Ajustes → Diagnóstico → Exportar aparência / Importar aparência**

<a id="connected"></a>

## Use o Guard com o Veil

Prepare uma cópia mascarada no Veil, ative a proteção com o Guard e verifique a sessão no Agent Pulse. [Inspeção da transferência](../media/pt-BR/handoff.png) para comandos relatados, tentativas de alcançar a origem e denegações. O exemplo separado do Codex registra três comandos, uma tentativa de alcançar a fonte e uma denegação relatada. O número de acessos depende dos caminhos relatados pelo cliente. Revise os nomes restaurados no Veil e salve a proposta separadamente. Decida o que commitar no seu repositório.

![AI Integrity Guard · Agent Pulse](../media/pt-BR/handoff.png)

<a id="recovery"></a>

## Mantenha um caminho de recuperação

Em **Pontos de Recuperação**, salve o estado atual de uma pasta antes de uma tarefa longa. Em **Configurações → Armazenamento**, verifique a retenção e o espaço livre ou escolha um armazenamento externo. Um snapshot agendado exige que o Guard esteja em execução. Um backup do Time Machine é uma opção de recuperação separada.

![Pontos de restauração](../media/pt-BR/point.png) ![Ajustes → Armazenamento → Gerenciar dados](../media/pt-BR/storage.png)

Use **Gerenciar dados…** para exportar o histórico criptografado. Armazene a chave separadamente e verifique o arquivo antes de apagá-lo. Importe apenas arquivos que você confie. Para um relatório, escolha as seções que deseja compartilhar, em vez de exportar o histórico.

![Histórico do Guard](../media/pt-BR/archive.png) ![Gerenciar dados…](../media/pt-BR/export.png)

<a id="shortcuts"></a>

## Atalhos e preferências

Use estes atalhos no app. Feche os diálogos abertos primeiro. A pesquisa abrange a lista atual.

- `⌘,` · Ajustes
- `⌘1` · Visão geral
- `⌘2` · Histórico de sessões
- `⌘N` · Execução protegida
- `⇧⌘S` · Criar ponto de restauração
- `⌥⌘G` · Central de proteção
- `⌥⌘L` · Abrir a Visão do Agente em uma janela separada
- `⇧⌘L` · Mapa de agente
- `⇧⌘A` · Feed de atividade
- `⇧⌘U` · Estatísticas
- `⇧⌘K` · Habilidades

![Atalhos e preferências](../media/pt-BR/views.png)

### Ajustes → Aparência

Sistema · Claro · Escuro · MIL

![Ajustes → Aparência](../media/pt-BR/appearance.png)

### AI Integrity Guard → Verificar atualizações…

Conclua as tarefas e salve o trabalho antes de atualizar. Abra o app novamente em Aplicativos e confira a versão.

![AI Integrity Guard → Verificar atualizações…](../media/pt-BR/updates.png)

### AI Integrity Guard → Envie feedback…

Informe a versão, os passos e o resultado esperado. Remova caminhos privados, chaves e texto do projeto antes de enviar.

![AI Integrity Guard → Envie feedback…](../media/pt-BR/feedback.png)

<a id="accessibility"></a>

## Acessibilidade

**Ajustes → Aparência → Acessibilidade** · Escolha um perfil de visão de cores ou o modo monocromático. Ative as formas e aumente o contraste. Cada app tem seus próprios ajustes.

![Acessibilidade](../media/pt-BR/appearance.png)

**Paleta de cores**

- Protanopia · vermelho

- Deuteranopia · verde

- Tritanopia · azul

- Monocromático

- Usar formas e padrões

- Aumentar contraste

<a id="terminal"></a>

## Terminal e MCP

Use o executável que possui o canal em execução. Esses comandos verificam a inscrição, o armazenamento e a recuperação.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

Abra **Ajustes → Diagnóstico → Configurar o MCP**, escolha o cliente e confira a configuração. Reinicie o cliente e chame `guard_status`. Para usar `guard_preflight`, ative **Tarefas protegidas com aprovação** e reinicie o cliente. A execução protegida exige um instantâneo completo e sua aprovação em até 90 segundos. Exporte o relatório em PDF ou TXT na prévia.

![Diagnóstico](../media/pt-BR/health.png) ![AI Integrity Guard · MCP](../media/pt-BR/mcp.png)

<a id="cli-reference"></a>

## Referência da CLI

Execute os exemplos no Terminal. Substitua os campos em maiúsculas pelos seus valores. Coloque entre aspas os caminhos com espaços.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| Comando | Resultado |
| --- | --- |
| `--version` · `--help` | Confira a versão instalada e os argumentos aceitos. |
| `--status` | Canal, hooks e espaço em disco. Se aparecer `mismatch`, use a cópia em execução. |
| `--health-json` | Gravações ativas e cobertura dos instantâneos. O registro pode precisar de acesso às Chaves. |
| `--activity [AGENT]` | Gravações automáticas concluídas que começaram nas últimas 24 horas. Se faltarem valores em bytes, não há medição. |
| `--usage` | Tokens de hoje, sessões ativas e cotas em cache. |
| `--recovery-test` | Teste a recuperação com arquivos temporários. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Salve um resumo em um novo arquivo. |
| `--mcp-config [--with-journal] [--workflow]` | Mostre a configuração do cliente. Reinicie o cliente após a alteração. |
| `--mcp [--with-journal] [--workflow]` | Servidor local pela entrada e saída padrão. Control-D encerra um teste manual. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

Um arquivo alterado em duas execuções conta duas vezes. Sem um instantâneo inicial, algumas mudanças podem ficar de fora. Verifique a cobertura antes de interpretar um zero.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Para monitorar um servidor local confiável, guarde a configuração original. Altere apenas o comando e os argumentos, reinicie o cliente e confira o Agent Pulse. Para desconectar o servidor, restaure a entrada original.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

O cliente pode encaminhar os resultados. Não inclua segredos nos argumentos.

<a id="mcp-tools"></a>

## Ferramentas MCP

Mostre a configuração do cliente. Reinicie o cliente após a alteração.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/pt-BR/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Acesso | Resultado |
| --- | --- |
| `guard_status` | Canal, hooks e espaço em disco. Se aparecer `mismatch`, use a cópia em execução. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Resultado |
| --- | --- |
| `guard_coverage` | Gravações ativas e cobertura dos instantâneos. O registro pode precisar de acesso às Chaves. |
| `guard_activity {"agent":"Codex"}` | Gravações automáticas concluídas que começaram nas últimas 24 horas. Se faltarem valores em bytes, não há medição. |
| `guard_usage` | Tokens de hoje, sessões ativas e cotas em cache. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Texto ou PDF em base64. |

![Estatísticas · TXT](../media/pt-BR/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Resultado |
| --- | --- |
| `guard_preflight` | Confira a disponibilidade antes de editar. |
| `guard_start` | Escolha e confirme a pasta. Aguarde `"snapshot": "complete"`. |
| `guard_finish` | Conclua no mesmo servidor e revise as alterações no Guard. Nada é revertido. |

![Histórico de sessões](../media/pt-BR/session.png)

Se aparecer `"ready": false`, confira o app assinado do Guard, o armazenamento e as gravações ativas antes de tentar de novo. Após uma desconexão, confira o instantâneo inicial no Guard. Para o Veil basta `veil_start`.

O cliente pode encaminhar os resultados. Não inclua segredos nos argumentos.

Essas configurações valem apenas para este servidor. Verifique à parte as outras permissões do cliente sobre os arquivos e o shell.

### Se faltar uma ferramenta

Troque os argumentos na entrada existente sem adicionar outro servidor. Reinicie o cliente e liste as ferramentas. Verifique o caminho do executável depois de atualizar. Para desconectar, remova a entrada e reinicie o cliente.

<a id="offline"></a>

## Modo offline

Abra **Configurações → Privacidade** para ver o que permanece no seu Mac, quando o aplicativo se conecta e como verificar a cópia instalada. Ative o **modo offline** para pausar os checks de atualização, downloads, verificações de integridade remota e envio de feedback. Você poderá continuar verificando a assinatura local. O Guard também pausa o refresh da lista de ameaças, pesquisas de IP e conexões novas por meio do seu túnel gerenciado.

![Modo offline](../media/pt-BR/privacy.png)

Habilite-o separadamente em cada aplicativo. Ele não isolará outros agentes, navegadores ou serviços do sistema. Desative para receber atualizações novamente.

<a id="cancel"></a>

## Controle uma tarefa em execução

- O snapshot e a preparação para rollback exibem o passo atual e o tempo decorrido. Cancele ou pressione Esc antes que a restauração comece. O Guard finaliza um commit no journal ou a restauração de arquivo assim que iniciar.
- O início de um CLI ou MCP protegido exige uma base de dados completa e uma decisão local dentro de 90 segundos. Um chamador desconectado perde a solicitação pendente.
- Cancelar a espera do Time Machine retorna o controle para o Guard. O backup pode continuar no macOS. Os outros agentes mantêm suas gravações.

![Controle uma tarefa em execução](../media/pt-BR/cancel.png)

Confira as tarefas ativas antes de sair. Abra o Guard manualmente para retomar a proteção. Autorize o acesso às Chaves na janela principal antes de pedir resumos do registro.

<a id="release"></a>

## Notas da versão

[Notas da versão · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Proteção automática dos agentes](#g-connect) · Ativado por padrão para agentes conectados. Desmarque a caixa para pausar a gravação automática e a verificação de endereços. A escolha permanece ao reconectar.

![Proteção automática dos agentes](../media/pt-BR/protection.png)

[Replay](#replay) · Compare todos os grupos ou agrupe os processos por app. Dois PIDs podem pertencer à mesma conversa.

![Replay](../media/pt-BR/replay.png)

[Acessibilidade](#accessibility) · Escolha um perfil de visão de cores ou o modo monocromático. Ative as formas e aumente o contraste. Cada app tem seus próprios ajustes.

![Acessibilidade](../media/pt-BR/appearance.png)

### Instale


Use o ID do Desenvolvedor DMG no Apple Silicon com macOS 14 ou posterior. Finalize os gravações primeiro. O aplicativo exibe 0.24.2.1. O download utiliza a versão de quatro partes 0.24.2.1 para atualizações automáticas. Verifique a imagem no seu pasta de download com o arquivo de somador adjacente.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Verifique o espaço livre e a cobertura das snapshots após a instalação. Um log de atividades sozinho não pode restaurar um arquivo.

![AI Integrity Guard → Verificar atualizações…](../media/pt-BR/updates.png)
