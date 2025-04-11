# Farmagnus 
## Qual o objetivo do projeto?
Este projeto tem como objetivo transformar a experiência de venda e entrega de medicamentos, rompendo com os métodos tradicionais baseados em ligações telefônicas e mensagens, que muitas vezes dificultam um atendimento ágil e eficiente. A ideia é desenvolver uma solução digital que permita ao cliente, de forma simples e intuitiva, acessar um extenso catálogo de produtos, realizar seu pedido online, efetuar o pagamento – seja via PIX ou em dinheiro – e definir se prefere o recebimento em domicílio ou a retirada na própria farmácia. Essa abordagem é pensada para atender a pessoas que, por limitações físicas, rotina intensa ou outros desafios, não conseguem acessar os serviços farmacêuticos de maneira presencial, proporcionando uma experiência mais prática e conveniente.

Ao mesmo tempo, a plataforma integra uma robusta ferramenta de gestão para a farmácia, que facilita o acompanhamento dos pedidos, o controle do estoque e a comunicação direta com os clientes, sem complicações ou processos burocráticos. Essa centralização dos processos administrativos contribui para uma operação mais organizada, permitindo que a equipe da farmácia gerencie as solicitações com maior rapidez e precisão, ao mesmo tempo em que oferece suporte e informações de forma transparente e em tempo real. Com isso, o sistema se torna um aliado tanto para os clientes quanto para os gestores, promovendo a melhoria contínua do serviço prestado.

Em resumo, este projeto combina tecnologia e simplicidade para facilitar a compra e entrega de medicamentos. Ao atender as necessidades do consumidor moderno com uma plataforma prática e eficiente para a gestão, o sistema moderniza o processo de atendimento, tornando-o mais seguro, rápido e satisfatório para todos.

###Fluxogramas dos processos
### Processo a ser melhorado
![Escopo do processo atual](https://github.com/user-attachments/assets/758c5069-3947-4da5-a666-7d371c9e011c)

##Processo após implementação do projeto
![Processo melhorado](https://github.com/user-attachments/assets/833b5cd2-d9ae-4bb9-bf43-7aba4d96c726)


## Quem é a persona do projeto?
### Cliente - consumidor da farmácia
O cliente é a pessoa que necessita de medicamentos e, por diversos motivos, não consegue ir até a farmácia para adquiri-los. Pode ser alguém com limitações físicas, falta de tempo devido à rotina agitada ou qualquer outra dificuldade que impeça a compra presencial. 

### Usuário - gestor do site
O gestor do aplicativo é o farmacêutico responsável por administrar o sistema, garantindo o bom funcionamento da plataforma e a correta gestão dos pedidos. Possui conhecimentos básicos de informática e compreende o funcionamento de sistemas semelhantes. Além disso, ele deve assegurar que todas as operações estejam em conformidade com as normas regulatórias, proporcionando um serviço eficiente e seguro tanto para os clientes quanto para a farmácia.

## Requisitor Funcionais
###FARMAGNUS GESTOR
1. Cadastro e Controle de Acesso
Cadastro da Empresa:
 O gestor (representante da empresa/farmácia) realizará o cadastro utilizando os seguintes dados:


Nome da empresa
Responsável
CNPJ
Telefone
E-mail
Senha


Validação de Acesso por CNPJ:


Será utilizada uma lista dinâmica de CNPJs autorizados, permitindo adicionar ou remover entradas conforme necessário.


Caso o CNPJ informado não esteja na lista, o sistema exibirá uma mensagem padrão "CNPJ não autorizado".


Observação: Não existe um fluxo específico para tentativas repetidas de cadastro com CNPJs não autorizados, apenas a mensagem padrão.



2. Autenticação e Recuperação de Senha
Login:


O acesso será realizado utilizando o CNPJ e a senha cadastrada, representando o gerenciamento da empresa no sistema.


Recuperação de Senha:


O fluxo de recuperação envolve o envio de um código para o e-mail cadastrado.


O usuário deverá inserir esse código para validar sua identidade e, em seguida, poderá alterar a senha.
3. Tela de Pedidos
Fluxo dos Pedidos:


Pedidos Pendentes:


Exibição dos pedidos com as informações do cliente (nome, endereço, WhatsApp), produtos escolhidos e, se necessário, a receita médica.


Dois botões para a farmácia: "Aceitar" ou "Recusar" o pedido.


Se o pedido for recusado, a farmácia deverá enviar um motivo ao cliente por meio de notificação padrão.


Pedidos "Aguardando Pagamento":


Após a farmácia aceitar o pedido, este fica com o status "Aguardando pagamento".


Quando o cliente efetua o pagamento (via PIX ou dinheiro), o status muda para "Não faturado".


Pedidos Não Faturados:


Além das informações padrão, serão exibidos os números do código de barras de cada produto, facilitando a busca no outro sistema já existente para a emissão da nota fiscal.


Notificações:


O sistema enviará notificações padrão para informar as mudanças de status (por exemplo, ao recusar um pedido ou ao confirmar o pagamento).



4. Tela de Estoque (Medicamentos)
Funcionalidades:


Criação de Medicamento:


Será possível criar um medicamento, porém os campos necessários ainda estão em discussão com o PO. (Inserir um comentário informando que os campos serão definidos futuramente.)


Visualização Detalhada:
 O sistema deve permitir a visualização de todos os detalhes inseridos na criação ou edição de um medicamento.


Edição:


Será possível editar as informações do medicamento, respeitando eventuais restrições em campos específicos (ainda a serem definidos).


Exclusão:


A exclusão de um medicamento não será permitida caso ele esteja associado a um pedido em aberto.



5. Tela de Histórico de Compras
Informações Exibidas:


Todos os dados do pedido (incluindo data, status, valor total, se aplicável).


Informações do cliente (dados do usuário, endereço, etc.).


Receita médica, quando houver.


Forma de pagamento utilizada.


Integração com WhatsApp:


Ao clicar no número do cliente, o sistema iniciará uma conversa no WhatsApp com uma mensagem pré-definida sobre o pedido.


Por enquanto, não há parâmetros adicionais para personalização dessa mensagem, ficando a definir futuramente.



6. Sugestões de Melhoria (para futuras versões)
Segurança:


Implementar autenticação de dois fatores (2FA) no login.


Recuperação de Senha:


Além do fluxo atual via e-mail, adicionar futuramente a opção de recuperação via telefone.

