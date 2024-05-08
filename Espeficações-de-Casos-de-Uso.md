| Identificação | UC-01 Realizar Cadastro |
| ---------------- | ------------------------------ |
| *Função* | Realizar cadastro no app |
| *Atores* | Cliente e Worker |
| *Pré-Condição* | - |
| *Pós-Condição* | Armazenar dados pessoais do usuário, concedendo a conta criada acesso ao aplicativo |
| *Fluxo Principal* | 1c. Cliente solicita cadastro no app como cliente <br>2c. O sistema requisita os dados do cliente (Nome, CPF, e-mail, senha e confirmar senha) <br>3c. O cliente insere as informações requisitadas <br>4c. O sistema faz a validação dos dados do cliente e os armazena <br><br>1w. Worker solicita cadastro no site como funcionário <br>2w. O Sistema requisita os dados do Worker (Nome, CPF, e-mail, senha, confirmar senha e área de trabalho) <br>3w. O Worker insere as informações requisitadas <br>4w. O sistema faz a validação dos dados do Worker e os armazena |
| *Fluxo Alternativo* | 1a.c. O cliente realiza o cadastro a partir de uma conta Google, uma conta Apple ou uma conta Facebook já existentes <br>2a.c. Retorna ao passo 4c do fluxo principal <br><br> 1a.w O Worker realiza o cadastro a partir de uma conta Google, uma conta Apple ou uma conta Facebook já existentes <br>2a.w. Retorna ao passo 4w do fluxo principal|
| *Fluxo de Exceção* | 1e.c. O cliente não finaliza o preenchimento dos dados corretamente <br>2e.c. O sistema informa que os dados não foram preenchidos corretamente <br>3e.c. O cliente corrige os dados preenchidos de forma errada <br>4e.c. Retorna ao passo 4c do Fluxo Principal <br><br> 1e.w. O Worker não finaliza o preenchimento dos dados corretamente <br>2e.w. O sistema informa que os dados não foram preenchidos corretamente <br>3e.w. O Worker corrige os dados preenchidos de forma errada <br>4e.w. Retorna ao passo 4w do Fluxo Principal <br><br> 5e.c. O cliente não finaliza o preenchimento de todas as etapas de cadastro <br>6e.c. O sistema informa que nem todos os dados necessários foram preenchidos <br>7e.c. Retorna ao passo 2c do Fluxo Principal <br><br> 5e.w. O Worker não finaliza o preenchimento de todas as etapas de cadastro <br>6e.w. O sistema informa que nem todos os dados necessários foram preenchidos <br>7e.w. Retorna ao passo 2w do Fluxo Principal |

| Identificação | UC-02 Logar |
| ---------------- | ------------------------------ |
| *Função* | Conceder acesso a conta cadastrada e ao aplicativo |
| *Atores* | Cliente e Worker |
| *Pré-Condição* | Cliente/Worker deve possuir uma conta cadastrada |
| *Pós-Condição* | Acesso a conta pessoal do usuário e ao aplicativo |
| *Fluxo Principal* | 1c. O cliente acessa a pagina de login do app <br>2c. O sistema requisita e-mail e senha <br>3c. O cliente fornece as informações requisitadas <br>4c. O sistema faz a verificação dos dados fornecidos e concede acesso ao usuário                    <br><br> 1w. O Worker acessa a pagina de login do app <br>2w. O sistema requisita e-mail e senha <br>3w. O Worker fornece as informações requisitadas <br>4w. O sistema faz a verificação dos dados fornecidos e concede acesso ao usuário|
| *Fluxo Alternativo* | 1a.c O cliente acessa a conta a partir de sua conta do Google, Apple ou Facebook <br>2a.c Retorna ao passo 4c do fluxo principal <br><br> 1a.w O Worker acessa a conta a partir de sua conta do Google, Apple ou Facebook <br>2a.w Retorna ao passo 4w do fluxo principal|
| *Fluxo de Exceção* | 1e.c O sistema informa que as credencias inseridas são invalidas <br>2e.c O cliente corrige e informa os dados corretos <br>3e.c Retorna ao passo 4c do Fluxo Principal <br><br>1e.w O sistema informa que as credencias inseridas são invalidas <br>2e.w O Worker corrige e informa os dados corretos <br>3e.w Retorna ao passo 4w do Fluxo Principal |

| Identificação | UC-03 Procurar Serviços |
| ---------------- | ------------------------------ |
| *Função* | Fornecer a opção de procurar serviços |
| *Atores* | Cliente e Worker Premium |
| *Pré-Condição* | Cliente/Worker deve estar logado |
| *Pós-Condição* | Acessar catalogo para procura de serviços |
| *Fluxo Principal* | 1c. O cliente acessa o catalogo de serviços <br>2c. O cliente filtra pelo serviço que esta procurando <br>3c. O cliente seleciona o perfil do Worker que mais lhe interessou <br>4c. O sistema fornece ao cliente acesso ao perfil do Worker <br><br>1w. O Worker Premium acessa o catalogo de serviços sendo requisitados por clientes que sejam compatíveis com sua área de atuação  <br>2w. O Worker filtra pelo tipo de serviço que deseja fornecer <br>3w. O Worker seleciona o perfil do contratante do serviço que mais lhe interessou  <br>4w. O sistema fornece ao Worker acesso ao perfil do cliente |
| *Fluxo Alternativo* | 1a. O cliente acessa seu perfil e seleciona a opção Serviços Postados <br>2a. Dentro de Serviços Postados, o cliente seleciona o + no canto da tela <br>3a. O cliente cria um formulário detalhado, especificando o serviço que ele precisa que seja feito, assim como datas e horas de disponibilidade <br>4a. O sistema posta o formulário do cliente para que Workers Premium possam ver <br>5a. Retorna ao passo 1 do fluxo principal |
| *Fluxo de Exceção* | 1e.c. O cliente escolhe algum tipo de serviço que não haja nenhum Worker realizando <br>2e.c. Retorna ao passo 1c do Fluxo Principal <br><br>1e.w. O Worker Premium acessa a parte de serviços postado e não haja nenhum serviço para sua área de atuação <br>2e.w. Retorna ao passo 1w do Fluxo Principal |

| Identificação | UC-04 Agendar Serviço |
| ---------------- | ------------------------------ |
| *Função* | Agendar a data e hora para a prestação do serviço |
| *Atores* | Cliente |
| *Pré-Condição* | Cliente deve ter selecionado um Worker |
| *Pós-Condição* | Acesso a agenda do Worker |
| *Fluxo Principal* | 1c. O cliente acessa a agenda do Worker <br>2c. O sistema informa por meio de um calendário as datas e horarios de disponibilidade do Worker <br>3c. O cliente seleciona a(s) data(s) e hora(s) desejada(s) <br>4c. O cliente faz um breve resumo sobre o serviço que deseja que seja feito, com opção de inserir imagens caso necessário <br>5c. O sistema envia ao Worker as informações sobre o serviço que o cliente quer contratar |
| *Fluxo Alternativo* | 1a. O cliente é contatado pelo worker que aceitou o seu formulário postado préviamente (Criado no "UC-03 Procurar Serviços - Fluxo Alternativo") |
| *Fluxo de Exceção* | 1e. O cliente seleciona uma data e/ou horário indisponíveis para o Worker. <br>2e. Retorna ao passo 3 do fluxo principal |

| Identificação | UC-05 Verificar Serviço |
| ---------------- | ------------------------------ |
| *Função* | Analisar o resumo/formulário do cliente |
| *Atores* | Worker / Worker Premium |
| *Pré-Condição* | Worker deve selecionar um formulário (Worker Premium) ou receber uma proposta de serviço |
| *Pós-Condição* | Acesso ao formulário / resumo do cliente |
| *Fluxo Principal* | 1w. O Worker recebe o(s) resumo(s) enviado(s) pelo(s) cliente(s) que deseja contratar seus serviços <br>2w. O Worker acessa e verifica o(s) resumo(s) <br>3w. O Worker aceita o(s) serviço(s) |
| *Fluxo Alternativo* | 1a. O Worker Premium acessa o formulário que escolheu de certo cliente <br>2a. O Worker verifica o formulário <br>3a Retorna ao item 3 do Fluxo Principal |
| *Fluxo de Exceção* | 1.1e. O Worker não aceitar o pedido de serviço do cliente. <br> 1.2e. Retorna ao passo 1 do fluxo principal <br><br>2.1e. O Worker não responder ao pedido do cliente dentro de 24 horas <br> 2.2e. Retorna ao passo 1 do fluxo principal |

| Identificação | UC-06 Orçamento |
| ---------------- | ------------------------------ |
| *Função* | Fornecer um orçamento ao cliente |
| *Atores* | Worker e cliente |
| *Pré-Condição* | Worker deve aceitar o serviço |
| *Pós-Condição* | Contato direto entre o Worker e o cliente |
| *Fluxo Principal* | 1. O Worker fornece um orçamento fixo ao cliente <br>2. O cliente avalia o orçamento proposto pelo Worker <br>3. O cliente aprova o orçamento |
| *Fluxo Alternativo* | 1a. O Worker fornece um orçamento prévio ao cliente, que permite que sejam feitas cobranças adicionais opcionais <br>2a. O sistema informa ao cliente que um orçamento prévio pode incluir possíveis custos adicionais no preço final. <br>3a. O cliente decide se aceita o orçamento prévio com os custos adicionais. Retorna ao item 2 do Fluxo Principal |
| *Fluxo de Exceção* | 1e. O cliente não aceitar o orçamento proposto pelo Worker. <br> 2e. O sistema informa que ao Worker que o cliente rejeitou o orçamento <br> 3e. Retorna ao item 1 do Fluxo Principal ou ao item 1a do Fluxo Alternativo |

| Identificação | UC-07 Finalização serviço |
| ---------------- | ------------------------------ |
| *Função* | Finalização do serviço prestado |
| *Atores* | Worker e cliente |
| *Pré-Condição* | Serviço contratado deve ter sido finalizado |
| *Pós-Condição* | Cliente pagar o Worker pelo serviço prestado |
| *Fluxo Principal* | 1. O Worker finaliza o serviço contratado pelo cliente <br>2. O cliente verifica se o serviço foi concluido <br>3. O Worker envia a cobrança do orçamento para o cliente pelo app. <br>4. O cliente realiza o pagamento ao Worker <br>5. O Worker informa ao app que o serviço foi finalizado <br>6. O sistema coloca o serviço como finalizado |
| *Fluxo Alternativo* | 1a. O Worker fornece a descrição dos custos adicionais <br>2a. O Worker envia ao cliente o orçamento final, já com os custos adicionais e sua descrição <br>3a. O cliente verifica o custo final junto a descrição das cobranças adicionais <br>4a. Retorna ao item 4 do Fluxo Principal |
| *Fluxo de Exceção* | 1.1e. O Worker não ter finalizado o serviço <br>1.2e. Retorna ao item 1 do Fluxo Principal para o Worker finalizar o serviço. <br><br> 2.1e. O pagamento do cliente não ser aprovada e não houver outra maneira de pagar <br> 2.2e. Vai para "1e.w." do "UC-08 Avaliação e Report" |

| Identificação | UC-08 Avaliação e Report |
| ---------------- | ------------------------------ |
| *Função* | Avaliar ou reportar Worker/Cliente |
| *Atores* | Worker e cliente |
| *Pré-Condição* | Sistema deve já estar considerando o serviço como finalizado |
| *Pós-Condição* | Avaliar ou reportar Worker/Cliente |
| *Fluxo Principal* | 1c. O cliente é levado a parte de avaliação do Worker <br>2c. O cliente avalia o Worker de 1 a 5 estrelas, podendo também deixar um comentário <br>3c. O cliente recebe a avaliação do Worker <br>4c. O perfil do cliente é atualizado <br><br>1w. O Worker é levado a parte de avaliação do cliente <br>2w. O Worker avalia o cliente de 1 a 5 estrelas, podendo também deixar um comentário <br>3w. O Worker recebe a avaliação do cliente <br>4w. O perfil do Worker é atualizado |
| *Fluxo Alternativo* | 1a.c. O cliente decide pular a avaliação do Worker <br>2a.c. Retorna ao passo 4c do fluxo principal <br><br>1a.w. O Worker decide pular a avaliação do cliente <br>2a.w. Retorna ao passo 4w do fluxo principal |
| *Fluxo de Exceção* | 1e.c. O cliente reporta o Worker, justificando seus motivos <br>2e.c O sistema envia o report do cliente para os responsáveis pela WorkAround, que irão se aprofundar no assunto e resolver da melhor forma possível o problema <br>3e.c Retorna ao passo 1c do fluxo principal <br><br>1e.w. O Worker reporta o cliente, justificando seus motivos <br>2e.w. O sistema envia o report do Worker para os responsáveis pela WorkAround, que irão se aprofundar no assunto e resolver da melhor forma possível o problema <br>3e.w Retorna ao passo 1w do fluxo principal |