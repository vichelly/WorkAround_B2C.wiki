![Diagrama_de_dominio (2)](https://github.com/vichelly/WorkAround_B2C/assets/92118734/70a8d27d-70af-4384-b912-f6f163b02a43)


| *Classe* | *Descrição* |
| ---------------- | ------------------------------ |
| *Perfil* | A classe Perfil é responsável por armazenar as informações relacionadas ao Cliente e Worker; |
| *Cliente* | A classe Cliente é responsável por armazenar o nome, CPF, e-mail e senha do Cliente. O Cliente possui Perfil; O Cliente pode preencher Formulário; O Cliente pode acessar Catalogo; |
| *Worker* | A classe Worker é responsável por armazenar o nome, CPF, e-mail, senha e área de atuação do Worker. O Worker possui Perfil; O Worker pode assinar Premium; O Worker realiza Validação; O Worker provem serviços do Pedido; |
| *Premium* | A classe Premium é a que possibilita o Worker de assinar um plano de assinatura mensal e se tornar um Worker Premium, que permite o ganho de Badges exclusivas para seu perfil, a possibilidade de procurar clientes e estar sempre no topo do catalogo da lista de serviços. O Premium acessa Catalogo Premium; |
| *Catalogo Premium* | A classe Catalogo Premium permite ao Worker Premium procurar por clientes. O Catalogo Premium procura Formulário; |
| *Formulário* | A classe Formulário permite que um Cliente preencha um formulário, com descrição, data e hora, do trabalho do qual ele necessita. O Formulário cria um Pedido; |
| *Catalogo* | A classe Catalogo é onde o Cliente fará a busca por um Worker que deseja contratar. O Catalogo cria um pedido; |
| *Pedido* | A classe Pedido é onde o Cliente ira criar uma descrição sobre o trabalho que deseja que o Worker preste, ou caso o Cliente tenha escolhido preencher um formulário, as informações serão adicionadas automaticamente e postadas no Catalogo Premium. O pedido é postado no Catalogo Premium; O Pedido permite Agendamento; O Pedido leva á Finalização; O Pedido possui Orçamento; |
| *Agendamento* | A classe Agendamento é onde o Cliente irá escolher a data e hora que deseja que o trabalho seja realizada. O Agendamento é enviado ao Worker; |
| *Validação* | A classe Validação é para o Worker verificar a descrição, data e hora do(s) pedido(s) enviado(s) ou postado(s) a ele. A Validação permite Aprovação; |
| *Aprovação* | A classe Aprovação permite o Worker aceitar o(s) pedido(s) enviado(s) ou postado(s). Aprovação permite Comunicação; Aprovação cria Orçamento; |
| *Comunicação* | A classe Comunicação permite que o Worker e o Cliente tenham contato entre si por meio de mensagens no próprio app; |
| *Orçamento* | A classe Orçamento é onde o Worker vai criar um orçamento para o pedido do cliente colocando o valor e descrição. O Orçamento pode ser Orçamento Prévio; |
| *Orçamento Prévio* | A classe Orçamento Prévio permite ao Worker criar um orçamento com um valor prévio, que pode conter custos adicionais durante o serviço, os quais devem ser justificados. |
| *Finalização* | A classe Finalização é responsável pela finalização do serviço, que deve ser aprovada por ambos Worker e Cliente; A Finalização realiza o Pagamento; |
| *Pagamento* | A classe Pagamento ocorre quando o serviço foi finalizado, e o Cliente deve realizar o pagamento ao Worker. O Pagamento possui Avaliação; |
| *Avaliação* | A classe Avaliação permite ao Worker e ao Cliente avaliarem um ao outro, utilizando de nota e comentário(s).