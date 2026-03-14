### Diagrama
<img width="644" height="1601" alt="Diagrama Casos de Uso drawio(1)" src="https://github.com/user-attachments/assets/d33e4f0c-3099-4e3e-877f-7b5527f50380" />


***

### Requisitos Funcionais e Não Funcionais
&nbsp;&nbsp;&nbsp;**Requisitos Funcionais**
* **RF1:** O sistema deve permitir que os clientes verifiquem o catálogo.
* **RF2:** O sistema deve permitir que os clientes escolham uma sessão de um filme.
* **RF3:** O sistema deve permitir que os clientes reservem assentos e ao fazer isso recebam ingresso físicos ou digitais
* **RF4:** O sistema deve permitir que clientes comprem meia-entradas.
* **RF5:** O sistema deve dar um ingresso grátis no mês de aniversário dos clientes que fazem parte do programa de fidelidade.
* **RF6:** O sistema deve permitir que o administrador selecione filmes da lista oficial da ANCINE para disponibilizá-los nas salas de cinema.
* **RF7:** O sistema deve permitir que os administradores gerenciem filmes.
* **RF8:** O sistema deve permitir que os administradores cadastrem filmes.
* **RF9:** O sistema deve permitir que os administradores gerenciem sessões.
* **RF10:** O sistema deve permitir que os administradores cadastrem sessões.
* **RF11:** O sistema deve permitir que os clientes no programa de fidelidade comprem ingressos 2 dias antes das pessoas que não fazem parte do programa.
* **RF12:** O sistema deve permitir que os clientes no programa de fidelidade escolham os melhores assentos, se comprarem com 2 dias de antecedência conforme o RF11.

<br>

&nbsp;&nbsp;&nbsp;**Requisitos Não Funcionais**
* **RNF1:** O sistema não deve permitir que assentos sejam reservados em duplicidade por sessão.
* **RNF2:** O sistema deve garantir o controle de disponibilidade de forma confiável.
* **RNF3:** O sistema deve controlar a disponibilidade de assentos em tempo real.
* **RNF4:** O sistema deve permitir a compra de meia-entrada somente para: estudantes devidamente identificados, pessoas maiores de 65 anos, professores.
* **RNF5:** O sistema deve gerar relatórios automáticos de venda e renda após o término de cada sessão.
* **RNF6:** O sistema deve registrar quais filmes estão disponibilizados por sala de acordo com a lista oficial da ANCINE.
* **RNF7:** O administrador só pode selecionar filmes da lista oficial da ANCINE.
* **RNF8:** O programa de fidelidade deve aplicar de forma correta seus benefícios.
* **RNF9:** O sistema deve se integrar com um serviço da ANCIEN para obter a lista de filmes disponíveis e disponibilizá-los por sala.
* **RNF10:** O sistema deve manter histórico de reservas e vendas para auditoria.
* **RNF11:** O sistema deve registrar a quantidade de ingressos de meia-entrada vendidos por categoria (estudantes, maiores de 65 anos, professores).
* **RNF12:** O sistema deve registrar, para cada sessão, a quantidade de ingressos vendidos e a renda obtida.
***

### Descrição dos Casos de Uso

#### Casos de Uso do Cliente

| Caso de Uso | Descrição | Requisitos Relacionados |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| UC-01: Cadastrar usuário                   | O prospecto fornece dados pessoais (nome, e-mail, senha, data de nascimento) para criar um perfil. No diagrama de classes, isso alimenta a classe Usuario e define se o cliente pertence ao programa de fidelidade. | RF5, RF11               |
| UC-02: Verificar catálogo                  | O cliente consulta a lista de filmes disponíveis. O sistema acessa a classe Catalogo, que lista objetos da classse Filme.                                                                                           | RF1                     |
| UC-03: Escolher sessÃ£o                     | Após escolher o filme, o cliente filtra as sessões disponáveis. O diagrama de classes mostra que a Sessao exibe um Filme em uma Sala específica.                                                                | RF2                     |
| UC-04: Reservar assento                     | O cliente seleciona um lugar no mapa da sala. Ponto Crítico: Este UC deve validar em tempo real se o assento está livre para evitar duplicidade.                                                                  | RF3, RNF1, RNF2, RNF3   |
| UC-05: Comprar ingresso                     | Fluxo principal que consolida a reserva. Inclui o pagamento e a geração do objeto Ingresso. Depende da autenticação (UC-09).                                                                                    | RF3                     |
| UC-06: Receber ingresso grátis             | Extensão do UC-05. Se a data atual for o mês de aniversário do cliente e fidelidade == true, o valor do ingresso é zerado.                                                                                      | RF5, RNF8               |
| UC-07: Comprar meia-entrada                 | Extensão do UC-05. Aplica 50% de desconto. O sistema deve registrar a categoria (estudante, idoso, professor) para auditoria.                                                                                      | RF4, RNF4, RNF11        |
| UC-08: Reservar com 2 dias de antecedência | Extensão do UC-04. Exclusivo para membros fidelidade, permitindo acesso prioritário ao mapa de assentos.                                                                                                          | RF11, RF12              |
| UC-09: Autenticar usuário                  | Verificação de credenciais (e-mail/senha) necessÃ¡ria para finalizar compras ou acessar benefícios de fideliddade.                                                                                                | Geral                   |

#### Casos de Uso do Administrador

| Caso de Uso | Descrição | Requisitos Relacionados |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| UC-10: Selecionar Filmes da ANCINE    | O administrador acessa a lista oficial via SistemaANCINE (conforme diagrama de classes) para escolher quais títulos ppodem ser exibidos. | RF6, RNF7, RNF9         |
| UC-11/14: Cadastrar/Gerenciar Filmes  | InclusÃ£o de metadados do filme (sinopse, duração, gênero) no banco de dados local após a seleção oficial.                         | RF7, RF8 |
| UC-12/16: Cadastrar/Gerenciar Sala    | Configuração das salas físicas, definindo tipo (3D, IMAX) e a quantidade/disposição de objetos Assento. | RF9 (implícito) |
| UC-13/15: Cadastrar/Gerenciar Sessão | Criação do vínculo entre Filme, Sala e Horário. É aqui que a disponibilidade é aberta para o cliente. | RF9, RF10               |


#### Casos de Uso do Sistema Ancine

| Caso de Uso                          | Descrição | Requisitos Relacionados |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- | ----------------------- |
| UC-17: Enviar relatório para ANCINE | O SistemaRelatorio consolida os dados de Ingresso e Renda de cada Sessão e envia para o SistemaANCINE.    | RNF5, RNF6, RNF9, RNF12 |
| Auditoria Interna (Automático)      | O sistema deve manter o histórico de todas as transações da classe Ingresso para fins de conferência. | RNF10                   |


***