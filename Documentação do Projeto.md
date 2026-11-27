# Documentação do Projeto — Sistema de Gestão de Processos Jurídicos

|                           |                                                 |
| ------------------------- | ----------------------------------------------- |
| **Projeto / Sistema**     | Sistema de Gestão de Processos Jurídicos (SGPJ) |
| **Cliente / Solicitante** | Escritório de advocacia do IFSul                |
| **Responsável**           | Matheus Polese                                  |
| **Disciplina**            | Análise e Projeto de Sistemas — 2026/2          |
| **Data**                  | 04/11/2026                                      |
| **Versão**                | 1.0                                             |

## 1. Descrição e delimitação do escopo

### 1.1 Cenário

Um escritório de advocacia atende um grande volume de clientes em ações semelhantes e com etapas padronizadas. Depois que o cliente assina o contrato de honorários, o caso passa por uma sequência de etapas internas até a petição inicial ser protocolada no tribunal:

1. **Documentação** — a equipe de documentação entra em contato com o cliente e reúne os documentos necessários para a ação.
2. **Pré-processual** — com a documentação completa, o caso é distribuído a um advogado, que elabora a petição inicial.
3. **Protocolado** — a petição inicial foi protocolada; a partir daí o caso passa a ser acompanhado também pelo setor financeiro, pois a cobrança dos honorários depende do protocolo.
4. **Análise de renúncia / Renunciado** — quando o cliente deixa de responder ou manifesta desistência, o caso é analisado e pode ser encerrado por renúncia.

Hoje essa coordenação é feita em planilhas compartilhadas, com uma aba por etapa. Os casos são movidos manualmente entre abas (ou por automações externas), a prioridade é calculada por fórmulas e os indicadores de produtividade são montados à mão.

### 1.2 Problema

Hoje, o escritório trabalha com diversas planilhas e ferramentas rígidas que dispersam informações em alto volume. O sistema tem como propósito individualizar, melhorar a visualização e garantir o controle de cada processo. Além disso, o sistema de gestão automatizará rotinas repetitivas, organizará, impedirá que prazos sejam perdidos com alertas e quantificará o desempenho do escritório, evidenciando os pontos de melhoria.

### 1.3 Propósito

O SGPJ centraliza o ciclo de vida do caso, do contrato assinado até o protocolo da petição inicial ou a renúncia, em um sistema web multiusuário. Ele oferece fluxo de status controlado, distribuição de trabalho entre os advogados, priorização automática, histórico completo de cada caso e indicadores de produtividade.

### 1.4 Público-alvo (atores)

| Ator                           | Descrição                                                                                                              |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **Coordenador**                | Acompanha a operação, distribui os casos entre os advogados, decide as análises de renúncia e consulta os indicadores. |
| **Advogado**                   | Elabora e protocola as petições iniciais dos casos atribuídos a ele.                                                   |
| **Assistente de Documentação** | Cadastra clientes e casos, faz o contato com o cliente e controla o recebimento dos documentos.                        |
| **Financeiro**                 | Registra e acompanha a situação do pagamento dos honorários dos casos protocolados.                                    |
| **Administrador**              | Gerencia usuários, perfis de acesso e parâmetros do sistema.                                                           |

### 1.5 Funcionalidades contempladas

- Cadastro de clientes e de casos (contratos), com honorários e dados da ação.
- Controle da etapa de documentação: registro de contatos e checklist de documentos.
- Cálculo automático da pontuação e da classe de prioridade de cada caso.
- Distribuição de casos aos advogados e fila de trabalho individual.
- Controle do fluxo de status do caso, com histórico.
- Fluxo de análise de renúncia.
- Registro da situação de pagamento dos honorários.
- Painel de indicadores por etapa, relatório de produtividade por advogado e tempos médios entre etapas.
- Sistema de tarefas para os atores.

### 1.6 Fora do escopo

- Captação de clientes e atendimento comercial.
- Gestão financeira completa (emissão de boletos, conciliação bancária, fluxo de caixa): o sistema apenas registra a situação do pagamento.
- Integração com plataformas de assinatura eletrônica: o cadastro do contrato é manual.
- Integração com sistemas de tribunais e acompanhamento do processo após o protocolo.

### 2 Fase de análise

### 2.1 Requisitos Funcionais

| ID     | Descrição                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Prioridade | Depende de                             |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | -------------------------------------- |
| RF 001 | O sistema deve permitir a autenticação por e-mail e senha e liberar a cada perfil apenas as suas funções: o Administrador gerencia usuários e parâmetros da operação (documentos obrigatórios, formas de pagamento e feriados); o Coordenador distribui casos e acompanha painel e relatórios; o Advogado trabalha os seus casos e protocola petições; o Assistente de Documentação cadastra clientes e casos, controla contatos e documentos; o Financeiro controla os pagamentos.                                                                                | Alta       | —                                      |
| RF 002 | O sistema deve permitir cadastrar clientes (nome, CPF, telefone, e-mail e UF) e casos vinculados a eles (data de assinatura do contrato, valor da causa, honorários, forma de pagamento, data de pagamento, descrição da ação, prioridade e indicação de réu federal). O caso é criado na etapa Documentação e pode assumir as situações Pré-processual, Protocolado e Renunciado.                                                                                                                                                                                 | Alta       | RF 001                                 |
| RF 003 | O sistema deve permitir registrar as tentativas de contato com o cliente (data, meio e observação) e controlar o checklist de documentos obrigatórios do caso, registrando a data de recebimento de cada documento.                                                                                                                                                                                                                                                                                                                                                | Alta       | RF 002                                 |
| RF 004 | O sistema deve permitir encaminhar o caso da etapa Documentação para a etapa Pré-processual e permitir que o coordenador distribua e redistribua o caso a um advogado, definindo a data prevista de entrega da petição inicial.                                                                                                                                                                                                                                                                                                                                    | Alta       | RF 003                                 |
| RF 005 | O sistema deve exibir ao advogado a sua fila de casos, ordenada pela data prevista de entrega, e permitir que ele atualize a situação da petição inicial (Em andamento, Em correção, Protocolada), exigindo a data do protocolo ao protocolar e movendo o caso para a etapa Protocolado.                                                                                                                                                                                                                                                                           | Alta       | RF 004                                 |
| RF 006 | O sistema deve permitir que o financeiro registre e atualize a situação do pagamento dos honorários (Pendente, Pago, Atrasado, Êxito) dos casos protocolados, tendo a data do protocolo como base para o controle dos prazos.                                                                                                                                                                                                                                                                                                                                      | Média      | RF 005                                 |
| RF 007 | O sistema deve manter o histórico de cada caso, gravando automaticamente mudanças de etapa, situação e responsável (data, hora e usuário), permitir anotações livres e permitir pesquisar e filtrar casos por cliente, etapa, situação, advogado, pagamento e período.                                                                                                                                                                                                                                                                                             | Alta       | RF 002                                 |
| RF 008 | O sistema deve apresentar ao coordenador um painel por etapa e situação (quantidade, percentual, soma de honorários e valores de causa, filtrável por mês) e gerar relatórios de produtividade dos advogados e de tempos médios entre as etapas em um período informado.                                                                                                                                                                                                                                                                                           | Média      | RF 005                                 |
| RF 009 | O sistema deve se integrar aos tribunais para acompanhar os processos dos casos protocolados e identificar novidades.                                                                                                                                                                                                                                                                                                                                                                                                                                              | Média      | RF 005                                 |
| RF 010 | O sistema deve se integrar aos meios de contato do escritório e avisar o cliente por e-mail ou WhatsApp quando houver novidades no processo ou documentos pendentes.                                                                                                                                                                                                                                                                                                                                                                                               | Média      | RF 003, RF 009                         |
| RF 011 | O sistema deve apresentar a cada usuário um painel de tarefas com os casos que exigem ação do seu perfil, gerado automaticamente a partir da situação de cada caso: o Assistente de Documentação vê os casos com documentos pendentes ou sem contato recente; o Coordenador vê os casos aguardando distribuição; o Advogado vê as petições a entregar, ordenadas pela data prevista; o Financeiro vê os casos protocolados com pagamento pendente ou atrasado. O painel deve destacar as tarefas atrasadas e permitir abrir o caso diretamente a partir da tarefa. | Média      | RF 001, RF 003, RF 004, RF 005, RF 006 |
| RF 012 | O sistema deve permitir que o advogado, em qualquer etapa do caso, inclusive após o protocolo, solicite ao setor de documentação a obtenção de documentos adicionais exigidos pelo juiz, informando o documento pedido, a descrição e o prazo. O assistente de documentação deve receber a solicitação em seu painel de tarefas, registrar o contato com o cliente e a data de recebimento do documento, e marcar a solicitação como atendida, o que deve notificar o advogado.                                                                                    | Média      | RF 003, RF 005, RF 007, RF 011         |

### 2.2 Requisitos Não Funcionais

| ID      | Descrição                                                                                                                                                                                                                                 | Categoria       | Prioridade | Depende de |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ---------- | ---------- |
| RNF 001 | O sistema deve verificar o perfil do usuário no servidor antes de cada operação, permitindo que o advogado altere apenas os casos atribuídos a ele.                                                                                       | Segurança       | Alta       | —          |
| RNF 002 | O sistema deve suportar ao menos 30 usuários simultâneos editando casos diferentes sem perda de dados. Se dois usuários alterarem o mesmo caso ao mesmo tempo, o segundo deve ser avisado do conflito em vez de sobrescrever a alteração. | Confiabilidade  | Alta       | —          |
| RNF 003 | As telas de listagem e pesquisa devem carregar em até 2 segundos com uma base de até 10.000 casos.                                                                                                                                        | Desempenho      | Alta       | —          |
| RNF 004 | A interface deve ser responsiva, funcionando nos navegadores atuais (Chrome, Firefox e Edge) em computadores e celulares.                                                                                                                 | Usabilidade     | Média      | —          |
| RNF 005 | Os campos de seleção (etapa, situação, forma de pagamento e perfil) devem usar listas fechadas, nunca texto livre, e o sistema deve validar CPF, datas e valores monetários antes de salvar.                                              | Usabilidade     | Alta       | —          |
| RNF 006 | O sistema deve estar disponível em 99% do horário comercial (segunda a sexta, das 8h às 19h).                                                                                                                                             | Disponibilidade | Média      | —          |
| RNF 007 | O sistema deve realizar backup automático diário da base de dados, com retenção mínima de 30 dias.                                                                                                                                        | Confiabilidade  | Alta       | —          |

### 2.3 Regras de negócio

| ID     | Descrição                                                                                                                                                                                                                                                               | Prioridade | Depende de             |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------- |
| RN 001 | O caso só pode ser distribuído a um advogado para elaboração da petição inicial depois que todos os documentos obrigatórios do checklist estiverem recebidos. Enquanto houver documento pendente, o sistema deve bloquear o encaminhamento para a etapa Pré-processual. | Alta       | RF 003, RF 004         |
| RN 002 | O financeiro só pode cobrar o cliente e registrar a situação do pagamento dos honorários em casos que já tenham sido protocolados, com a data do protocolo preenchida.                                                                                                  | Alta       | RF 005, RF 006         |
| RN 003 | Se a data de vencimento da primeira parcela passar sem que o caso tenha sido protocolado, o sistema deve sinalizar o caso como atrasado por falta de protocolo. Nessa situação o cliente não é considerado inadimplente, pois ainda não pode ser cobrado.               | Alta       | RN 002, RF 002, RF 008 |
| RN 004 | Se a data de vencimento da parcela passar com o caso já protocolado e o pagamento não tiver sido registrado como Pago, o sistema deve marcar o pagamento como Atrasado e sinalizar o cliente como inadimplente.                                                         | Alta       | RN 002, RF 006         |

### 3 Documentação dos casos de uso

#### Visão geral e rastreabilidade

| Caso de uso                              | Ator(es)                    | Requisitos     | Regras                 |
| ---------------------------------------- | --------------------------- | -------------- | ---------------------- |
| UC01 Autenticar usuário                  | Usuário                     | RF 001         | RNF 001                |
| UC02 Cadastrar cliente                   | Usuário                     | RF 002         | RNF 005                |
| UC03 Pesquisar e consultar casos         | Usuário                     | RF 007         | RNF 003                |
| UC04 Consultar painel de tarefas         | Usuário                     | RF 005, RF 011 | —                      |
| UC05 Cadastrar caso                      | Assistente de Documentação  | RF 002, RF 007 | RNF 005                |
| UC06 Controlar documentação do caso      | Assistente de Documentação  | RF 003, RF 012 | —                      |
| UC07 Encaminhar caso para pré-processual | Assistente de Documentação  | RF 004, RF 007 | RN 001                 |
| UC08 Distribuir caso                     | Coordenador / Administrador | RF 004, RF 007 | —                      |
| UC09 Solicitar documento adicional       | Advogado                    | RF 012         | RNF 001                |
| UC10 Cadastrar processo                  | Advogado                    | RF 005, RF 007 | RNF 001                |
| UC11 Atualizar situação do processo      | Advogado                    | RF 005, RF 007 | RNF 001, RNF 002       |
| UC12 Registrar situação de pagamento     | Financeiro                  | RF 006         | RN 002, RN 003, RN 004 |
| UC13 Consultar indicadores e relatórios  | Coordenador / Administrador | RF 008         | —                      |
| UC14 Gerenciar usuários                  | Coordenador / Administrador | RF 001         | RNF 001                |
| UC15 Manter parâmetros                   | Coordenador / Administrador | RF 001         | —                      |
| UC16 Registrar histórico do caso         | Sistema (incluído)          | RF 007         | —                      |

---

#### UC01 — Autenticar usuário

| Item              | Descrição                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| **Ator(es)**      | Usuário (qualquer perfil)                                                                           |
| **Descrição**     | Permite que o usuário acesse o sistema com e-mail e senha e receba apenas as funções do seu perfil. |
| **Pré-condições** | O usuário está cadastrado e ativo no sistema.                                                       |

**Fluxo principal**

1. O usuário acessa a tela de login.
2. O usuário informa e-mail e senha.
3. O sistema valida as credenciais.
4. O sistema identifica o perfil do usuário.
5. O sistema exibe a tela inicial com o painel de tarefas (UC04) e as funções liberadas para o perfil.
   **Fluxos alternativos**

- **A1 – Credenciais inválidas (passo 3):** o sistema informa que e-mail ou senha estão incorretos e retorna ao passo 2.
- **A2 – Usuário inativo (passo 3):** o sistema nega o acesso e informa que o usuário está inativo.
  **Pós-condições:** sessão iniciada com as permissões do perfil; o sistema verifica o perfil no servidor a cada operação (RNF 001).

---

#### UC02 — Cadastrar cliente

| Item              | Descrição                                                                                                |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Ator(es)**      | Usuário (qualquer perfil)                                                                                |
| **Descrição**     | Cadastra um novo cliente. Também é acionado a partir do UC05 quando o cliente ainda não existe (extend). |
| **Pré-condições** | O usuário está autenticado.                                                                              |

**Fluxo principal**

1. O usuário seleciona a opção de cadastrar cliente.
2. O usuário informa nome, CPF, telefone, e-mail e UF.
3. O sistema valida o CPF e os demais campos (RNF 005).
4. O sistema verifica se já existe cliente com o mesmo CPF.
5. O sistema salva o cliente e confirma o cadastro.
   **Fluxos alternativos**

- **A1 – CPF inválido (passo 3):** o sistema destaca o campo e solicita a correção.
- **A2 – Campo obrigatório vazio (passo 3):** o sistema indica os campos pendentes e retorna ao passo 2.
- **A3 – CPF já cadastrado (passo 4):** o sistema exibe o cliente existente e não cria duplicidade.
- **A4 – Cancelamento:** o usuário cancela e nenhum dado é salvo.
- **A5 – Chamado a partir do UC05:** concluído o cadastro, o sistema retorna ao UC05 com o cliente já selecionado.
  **Pós-condições:** cliente cadastrado e disponível para vínculo com casos.

---

#### UC03 — Pesquisar e consultar casos

| Item              | Descrição                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------- |
| **Ator(es)**      | Usuário (qualquer perfil)                                                                |
| **Descrição**     | Pesquisa casos com filtros, consulta seus dados e histórico e registra anotações livres. |
| **Pré-condições** | O usuário está autenticado.                                                              |

**Fluxo principal**

1. O usuário acessa a pesquisa de casos.
2. O usuário informa os filtros desejados: cliente, etapa, situação, advogado, pagamento e período.
3. O sistema exibe a lista de casos encontrados (RNF 003).
4. O usuário seleciona um caso.
5. O sistema exibe os dados do caso, contatos, documentos, processo, pagamento e o histórico de alterações.
6. O usuário, se desejar, escreve uma anotação livre no caso.
7. O sistema registra a anotação com data, hora e usuário no histórico do caso.
   **Fluxos alternativos**

- **A1 – Nenhum resultado (passo 3):** o sistema informa que nenhum caso foi encontrado e permite alterar os filtros.
- **A2 – Anotação vazia (passo 6):** o sistema não registra e solicita o texto.
- **A3 – Advogado em caso de outro advogado (passo 6):** o sistema permite a consulta, mas não permite alterar o caso (RNF 001).
  **Pós-condições:** casos exibidos; se houve anotação, ela fica gravada no histórico.

---

#### UC04 — Consultar painel de tarefas

| Item              | Descrição                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------- |
| **Ator(es)**      | Usuário (qualquer perfil)                                                                                       |
| **Descrição**     | Exibe os casos que exigem ação do perfil do usuário, gerados automaticamente a partir da situação de cada caso. |
| **Pré-condições** | O usuário está autenticado.                                                                                     |

**Fluxo principal**

1. O usuário acessa o painel de tarefas (aberto por padrão após o login).
2. O sistema monta a lista conforme o perfil:
   - **Assistente de Documentação:** casos com documentos pendentes ou sem contato recente, e solicitações de documento adicional;
   - **Coordenador / Administrador:** casos aguardando distribuição;
   - **Advogado:** petições a entregar, ordenadas pela data prevista de entrega;
   - **Financeiro:** casos protocolados com pagamento pendente ou atrasado.
3. O sistema destaca as tarefas atrasadas.
4. O usuário seleciona uma tarefa.
5. O sistema abre o caso correspondente (UC03).
   **Fluxos alternativos**

- **A1 – Sem tarefas (passo 2):** o sistema exibe a mensagem "Nenhuma tarefa pendente".
  **Pós-condições:** painel exibido; nenhum dado é alterado.

---

#### UC05 — Cadastrar caso

| Item                | Descrição                                                                  |
| ------------------- | -------------------------------------------------------------------------- |
| **Ator(es)**        | Assistente de Documentação                                                 |
| **Descrição**       | Cadastra o caso de um cliente após a assinatura do contrato de honorários. |
| **Pré-condições**   | O assistente está autenticado; o contrato foi assinado pelo cliente.       |
| **Relacionamentos** | «extend» UC02 (cliente não cadastrado); «include» UC16.                    |

**Fluxo principal**

1. O assistente seleciona a opção de cadastrar caso.
2. O assistente busca e seleciona o cliente (_ponto de extensão: Selecionar cliente_).
3. O assistente informa data de assinatura do contrato, valor da causa, honorários, forma de pagamento, data de pagamento, descrição da ação, prioridade e indicação de réu federal.
4. O sistema valida os dados (datas e valores monetários, RNF 005).
5. O sistema cria o caso na etapa **Documentação** e gera o checklist de documentos obrigatórios (conforme UC15).
6. O sistema registra o histórico do caso (UC16).
7. O sistema confirma o cadastro.
   **Fluxos alternativos**

- **A1 – Cliente não cadastrado (passo 2):** o sistema aciona o UC02; ao concluir, retorna ao passo 2 com o cliente selecionado.
- **A2 – Dados inválidos ou incompletos (passo 4):** o sistema destaca os campos e retorna ao passo 3.
- **A3 – Cancelamento:** nenhum caso é criado.
  **Pós-condições:** caso criado na etapa Documentação, com checklist gerado e histórico registrado.

---

#### UC06 — Controlar documentação do caso

| Item              | Descrição                                                                                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ator(es)**      | Assistente de Documentação                                                                                                                                        |
| **Descrição**     | Registra os contatos com o cliente e o recebimento dos documentos do checklist. Também atende as solicitações de documento adicional feitas pelo advogado (UC09). |
| **Pré-condições** | O assistente está autenticado; o caso está na etapa Documentação **ou** há solicitação de documento adicional aberta (em qualquer etapa).                         |

**Fluxo principal**

1. O assistente abre o caso (pelo painel de tarefas ou pela pesquisa).
2. O assistente registra a tentativa de contato com o cliente: data, meio e observação.
3. O assistente marca como recebidos os documentos entregues, informando a data de recebimento de cada um.
4. O sistema atualiza o checklist do caso e a lista de documentos pendentes.
5. O sistema confirma o registro.
   **Fluxos alternativos**

- **A1 – Atender solicitação de documento adicional (passo 1):** o assistente abre a solicitação em seu painel, registra o contato (passo 2) e a data de recebimento do documento (passo 3) e marca a solicitação como **atendida**; o sistema notifica o advogado solicitante.
- **A2 – Contato sem sucesso (passo 2):** o assistente registra a tentativa sem recebimento de documentos; o caso continua pendente.
- **A3 – Data inválida (passo 3):** o sistema rejeita a data e solicita a correção.
  **Pós-condições:** contatos e recebimentos registrados; checklist atualizado; solicitação marcada como atendida, quando for o caso.

---

#### UC07 — Encaminhar caso para pré-processual

| Item                  | Descrição                                                                            |
| --------------------- | ------------------------------------------------------------------------------------ |
| **Ator(es)**          | Assistente de Documentação                                                           |
| **Descrição**         | Move o caso da etapa Documentação para Pré-processual, após a documentação completa. |
| **Pré-condições**     | O assistente está autenticado; o caso está na etapa Documentação.                    |
| **Relacionamentos**   | «include» UC16.                                                                      |
| **Regras de negócio** | RN 001                                                                               |

**Fluxo principal**

1. O assistente seleciona o caso e escolhe encaminhar para pré-processual.
2. O sistema verifica o checklist: todos os documentos obrigatórios foram recebidos (RN 001).
3. O assistente confirma o encaminhamento.
4. O sistema altera a etapa do caso para **Pré-processual**, sem advogado atribuído.
5. O sistema registra o histórico do caso (UC16).
   **Fluxos alternativos**

- **A1 – Documento pendente (passo 2):** conforme a RN 001, o sistema bloqueia o encaminhamento e lista os documentos pendentes; o caso permanece em Documentação.
- **A2 – Cancelamento (passo 3):** o caso permanece em Documentação.
  **Pós-condições:** caso em Pré-processual, aguardando distribuição, visível no painel do coordenador.

---

#### UC08 — Distribuir caso

| Item                | Descrição                                                                                             |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| **Ator(es)**        | Coordenador / Administrador                                                                           |
| **Descrição**       | Atribui (ou redistribui) o caso a um advogado e define a data prevista de entrega da petição inicial. |
| **Pré-condições**   | O ator está autenticado; o caso está na etapa Pré-processual.                                         |
| **Relacionamentos** | «include» UC16.                                                                                       |

**Fluxo principal**

1. O coordenador seleciona um caso aguardando distribuição.
2. O coordenador escolhe o advogado responsável.
3. O coordenador informa a data prevista de entrega da petição inicial.
4. O sistema atribui o caso ao advogado e registra a data prevista.
5. O sistema registra o histórico do caso (UC16).
6. O caso passa a aparecer na fila do advogado (UC04).
   **Fluxos alternativos**

- **A1 – Redistribuição (passo 1):** o caso já tem advogado; o coordenador escolhe outro advogado, o sistema substitui o responsável e registra a troca no histórico.
- **A2 – Data prevista inválida (passo 3):** o sistema rejeita datas passadas e solicita a correção.
- **A3 – Cancelamento:** a atribuição não é alterada.
  **Pós-condições:** caso atribuído a um advogado, com data prevista de entrega.

---

#### UC09 — Solicitar documento adicional

| Item              | Descrição                                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Ator(es)**      | Advogado                                                                                                                           |
| **Descrição**     | Solicita ao setor de documentação documentos adicionais exigidos pelo juiz, em qualquer etapa do caso, inclusive após o protocolo. |
| **Pré-condições** | O advogado está autenticado e é o responsável pelo caso (RNF 001).                                                                 |

**Fluxo principal**

1. O advogado abre o caso.
2. O advogado escolhe solicitar documento adicional.
3. O advogado informa o documento pedido, a descrição e o prazo.
4. O sistema registra a solicitação com status **aberta**.
5. O sistema a envia ao painel de tarefas do assistente de documentação (UC04).
   **Fluxos alternativos**

- **A1 – Campo obrigatório vazio (passo 3):** o sistema solicita o preenchimento.
- **A2 – Prazo inválido (passo 3):** o sistema rejeita prazo anterior à data atual.
- **A3 – Caso de outro advogado (passo 1):** o sistema nega a solicitação (RNF 001).
  **Pós-condições:** solicitação aberta, aguardando o atendimento do assistente (UC06, fluxo A1).

---

#### UC10 — Cadastrar processo

| Item                | Descrição                                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Ator(es)**        | Advogado                                                                                                                                   |
| **Descrição**       | Cadastra o processo quando a petição inicial é protocolada, registrando a data do protocolo.                                               |
| **Pré-condições**   | O advogado está autenticado e é o responsável pelo caso (RNF 001); o caso está na etapa Pré-processual; a petição inicial foi protocolada. |
| **Relacionamentos** | «include» UC16.                                                                                                                            |

**Fluxo principal**

1. O advogado abre o caso e escolhe cadastrar processo.
2. O advogado informa o número do processo, o tribunal e a data do protocolo.
3. O sistema valida os dados (RNF 005).
4. O sistema cria o processo vinculado ao caso, com situação **Protocolada**.
5. O sistema altera a etapa do caso para **Protocolado**.
6. O sistema registra o histórico do caso (UC16).
7. O caso passa a aparecer no painel do financeiro (UC04).
   **Fluxos alternativos**

- **A1 – Data do protocolo não informada ou inválida (passo 3):** o sistema exige a data e não conclui o cadastro.
- **A2 – Número de processo já cadastrado (passo 3):** o sistema informa a duplicidade e retorna ao passo 2.
- **A3 – Caso de outro advogado (passo 1):** o sistema nega a operação (RNF 001).
  **Pós-condições:** processo cadastrado, caso na etapa Protocolado e data do protocolo disponível para o controle de pagamentos.

---

#### UC11 — Atualizar situação do processo

| Item                | Descrição                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Ator(es)**        | Advogado                                                                                                                  |
| **Descrição**       | Atualiza a situação da petição inicial do caso enquanto ela é elaborada.                                                  |
| **Pré-condições**   | O advogado está autenticado e é o responsável pelo caso (RNF 001); o caso está atribuído a ele e na etapa Pré-processual. |
| **Relacionamentos** | «include» UC16.                                                                                                           |

**Fluxo principal**

1. O advogado consulta a sua fila de casos, ordenada pela data prevista de entrega (UC04).
2. O advogado seleciona um caso.
3. O advogado altera a situação para **Em andamento** ou **Em correção**.
4. O sistema salva a nova situação.
5. O sistema registra o histórico do caso (UC16).
   **Fluxos alternativos**

- **A1 – Petição protocolada (passo 3):** o advogado informa que a petição foi protocolada; o sistema direciona ao cadastro do processo (UC10).
- **A2 – Conflito de edição (passo 4):** outro usuário alterou o caso no mesmo instante; o sistema avisa o conflito, exibe os dados atualizados e não sobrescreve a alteração (RNF 002).
- **A3 – Caso de outro advogado (passo 2):** o sistema nega a alteração (RNF 001).
  **Pós-condições:** situação da petição atualizada e histórico registrado.

---

#### UC12 — Registrar situação de pagamento

| Item                  | Descrição                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Ator(es)**          | Financeiro                                                                                  |
| **Descrição**         | Registra e atualiza a situação do pagamento dos honorários dos casos protocolados.          |
| **Pré-condições**     | O financeiro está autenticado; o caso está protocolado, com a data do protocolo preenchida. |
| **Regras de negócio** | RN 002, RN 003, RN 004                                                                      |

**Fluxo principal**

1. O financeiro seleciona um caso protocolado (pelo painel de tarefas ou pela pesquisa).
2. O sistema exibe os honorários, a forma de pagamento, o vencimento e a data do protocolo.
3. O financeiro informa a situação do pagamento: **Pendente**, **Pago**, **Atrasado** ou **Êxito**.
4. O sistema valida e salva a situação do pagamento.
5. O sistema confirma o registro.
   **Fluxos alternativos**

- **A1 – Caso não protocolado (passo 1):** conforme a RN 002, o sistema não permite registrar o pagamento.
- **A2 – Vencimento passou sem protocolo:** conforme a RN 003, o sistema sinaliza o caso como atrasado por falta de protocolo, sem tratar o cliente como inadimplente.
- **A3 – Vencimento passou com caso protocolado e sem pagamento (RN 004):** o sistema marca o pagamento como **Atrasado** e sinaliza o cliente como inadimplente.
  **Pós-condições:** situação do pagamento registrada; sinalizações de atraso ou inadimplência atualizadas.

---

#### UC13 — Consultar indicadores e relatórios

| Item              | Descrição                                                                               |
| ----------------- | --------------------------------------------------------------------------------------- |
| **Ator(es)**      | Coordenador / Administrador                                                             |
| **Descrição**     | Exibe o painel de indicadores e gera os relatórios de produtividade e de tempos médios. |
| **Pré-condições** | O ator está autenticado.                                                                |

**Fluxo principal**

1. O coordenador acessa indicadores e relatórios.
2. O sistema exibe o painel por etapa e situação: quantidade, percentual, soma de honorários e soma dos valores de causa.
3. O coordenador filtra o painel por mês, se desejar.
4. O coordenador escolhe gerar um relatório (produtividade por advogado ou tempos médios entre as etapas) e informa o período.
5. O sistema gera e exibe o relatório.
   **Fluxos alternativos**

- **A1 – Período inválido (passo 4):** o sistema rejeita datas incoerentes (início maior que o fim) e solicita a correção.
- **A2 – Sem dados no período (passos 2 a 5):** o sistema informa que não há dados.
  **Pós-condições:** indicadores e relatórios exibidos; nenhum dado é alterado.

---

#### UC14 — Gerenciar usuários

| Item              | Descrição                                                                |
| ----------------- | ------------------------------------------------------------------------ |
| **Ator(es)**      | Coordenador / Administrador                                              |
| **Descrição**     | Inclui, edita e inativa usuários e define o perfil de acesso de cada um. |
| **Pré-condições** | O ator está autenticado.                                                 |

**Fluxo principal**

1. O ator acessa a lista de usuários.
2. O ator escolhe incluir, editar ou inativar um usuário.
3. O ator informa nome, e-mail, perfil (Coordenador / Administrador, Advogado, Assistente de Documentação ou Financeiro) e senha inicial.
4. O sistema valida os dados (perfil em lista fechada, RNF 005).
5. O sistema salva e confirma a operação.
   **Fluxos alternativos**

- **A1 – E-mail já cadastrado (passo 4):** o sistema informa a duplicidade e retorna ao passo 3.
- **A2 – Inativar advogado com casos atribuídos (passo 2):** o sistema alerta e exige a redistribuição dos casos (UC08) antes da inativação.
- **A3 – Dados inválidos (passo 4):** o sistema destaca os campos e solicita a correção.
  **Pós-condições:** usuário criado, alterado ou inativado; permissões do perfil passam a valer no próximo acesso (UC01).

---

#### UC15 — Manter parâmetros

| Item              | Descrição                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------ |
| **Ator(es)**      | Coordenador / Administrador                                                                |
| **Descrição**     | Mantém os parâmetros da operação: documentos obrigatórios, formas de pagamento e feriados. |
| **Pré-condições** | O ator está autenticado.                                                                   |

**Fluxo principal**

1. O ator acessa os parâmetros e escolhe o tipo: documentos obrigatórios, formas de pagamento ou feriados.
2. O sistema exibe os itens cadastrados.
3. O ator inclui, edita ou remove um item.
4. O sistema valida e salva a alteração.
5. O sistema confirma a operação.
   **Fluxos alternativos**

- **A1 – Item duplicado (passo 4):** o sistema informa a duplicidade e retorna ao passo 3.
- **A2 – Remoção de item em uso (passo 3):** se o documento ou a forma de pagamento já está em casos em andamento, o sistema apenas o inativa; a mudança vale para os casos novos.
  **Pós-condições:** parâmetro atualizado e usado nos próximos cadastros de caso (UC05).

---

#### UC16 — Registrar histórico do caso

| Item              | Descrição                                                                         |
| ----------------- | --------------------------------------------------------------------------------- |
| **Ator(es)**      | Nenhum direto (caso de uso incluído por UC05, UC07, UC08, UC10 e UC11)            |
| **Descrição**     | Grava automaticamente cada mudança de etapa, situação ou responsável do caso.     |
| **Pré-condições** | Uma operação que altera etapa, situação ou responsável foi validada pelo sistema. |

**Fluxo principal**

1. O sistema identifica o tipo de alteração (etapa, situação ou responsável).
2. O sistema grava a data, a hora, o usuário, o valor anterior e o novo valor.
3. O sistema vincula o registro ao caso.
   **Fluxos alternativos**

- **A1 – Falha na gravação (passo 2):** o sistema desfaz a operação que a originou e informa o erro, para que nenhuma alteração fique sem histórico.
  **Pós-condições:** registro incluído no histórico do caso, visível no UC03.
