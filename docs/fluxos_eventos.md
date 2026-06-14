# Fluxos de Eventos - FourBites
O fluxo de eventos descreve a sequência de ações realizadas pelos usuários durante a execução das funcionalidades do sistema.

Cada fluxo é composto por:

- **Fluxo Principal:** representa o comportamento esperado da funcionalidade;
- **Fluxos Alternativos:** representam situações excepcionais, erros de validação ou caminhos alternativos que podem ocorrer durante a interação do usuário;
- **Fluxos de Exceção:** representam situações que impedem a continuidade normal da funcionalidade, como falhas, dados inválidos ou condições que impossibilitam a execução da ação solicitada.

Esses fluxos permitem compreender detalhadamente como cada funcionalidade deve se comportar e servem como apoio para o desenvolvimento e testes da aplicação.

---

### UC01 - Cadastrar Usuário

**Ator:** Visitante

**Pré-Condições:** O usuário não possui cadastro na plataforma.

**Pós-Condições:** O usuário é cadastrado no sistema e pode realizar login.

### Fluxo Principal

| Passo | Descrição                                                                                                                                                             |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa a página de cadastro da plataforma.                                                                                                                  |
| 2     | O sistema exibe o formulário de cadastro com os campos: nome completo, nome de usuário, e-mail, data de nascimento, número de telefone, senha e confirmação de senha. |
| 3     | O usuário preenche todos os campos obrigatórios.                                                                                                                      |
| 4     | O usuário clica em **Cadastrar**.                                                                                                                                     |
| 5     | O sistema valida os dados inseridos.                                                                                                                                  |
| 6     | O sistema verifica se o e-mail e o nome de usuário já estão em uso.                                                                                                   |
| 7     | O sistema cria a conta do usuário e armazena os dados no banco de dados.                                                                                              |
| 8     | O sistema exibe mensagem de sucesso e redireciona o usuário para a página inicial.                                                                                    |

### Fluxos Alternativos

#### FA01 - Campos obrigatórios não preenchidos

O sistema destaca os campos vazios e exibe mensagem de erro solicitando o preenchimento. 

#### FA02 - E-mail ou nome de usuário já cadastrado

 O sistema exibe mensagem informando que o e-mail ou nome de usuário já está em uso e solicita que o usuário insira dados diferentes. 

#### FA03 - Senha e confirmação de senha não coincidem

O sistema exibe mensagem de erro informando a divergência e solicita nova inserção. 

---

### UC02 - Fazer Login

**Ator:** Visitante

**Pré-Condições:** O usuário possui cadastro ativo na plataforma.

**Pós-Condições:** O usuário está autenticado e é redirecionado para a página inicial.

### Fluxo Principal

| Passo | Descrição                                                  |
| ----- | ---------------------------------------------------------- |
| 1     | O usuário acessa a página de login.                        |
| 2     | O sistema exibe o formulário com os campos e-mail e senha. |
| 3     | O usuário preenche os campos e clica em **Entrar**.        |
| 4     | O sistema valida as credenciais informadas.                |
| 5     | O sistema autentica o usuário via JWT e inicia a sessão.   |
| 6     | O sistema redireciona o usuário para a página inicial.     |

### Fluxos Alternativos

#### FA01 - Credenciais inválidas

O sistema exibe mensagem de erro informando que o e-mail ou a senha estão incorretos. 

#### FA02 - Usuário esqueceu a senha

1. O usuário clica em **Esqueci minha senha**.                              
2. O sistema solicita o e-mail cadastrado.                                  
3. O sistema envia um link de redefinição de senha para o e-mail informado. 
4. O usuário redefine a senha e é redirecionado para a tela de login.      

---
### UC03 - Editar Perfil

**Ator:** Usuário autenticado

**Pré-Condições:** O usuário está autenticado no sistema.

**Pós-Condições:** As informações do perfil do usuário são atualizadas no banco de dados.

### Fluxo Principal

| Passo | Descrição                                                                                             |
| ----- | ----------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa a página do seu perfil.                                                              |
| 2     | O sistema exibe as informações atuais do perfil: foto, nome de usuário, biografia, e-mail e telefone. |
| 3     | O usuário clica em **Editar perfil**.                                                                 |
| 4     | O sistema exibe o formulário de edição com os campos preenchidos.                                     |
| 5     | O usuário altera as informações desejadas.                                                            |
| 6     | O usuário clica em **Salvar**.                                                                        |
| 7     | O sistema valida os dados alterados.                                                                  |
| 8     | O sistema atualiza as informações no banco de dados.                                                  |
| 9     | O sistema exibe mensagem de sucesso e retorna para a página do perfil atualizado.                     |

### Fluxos Alternativos

#### FA01 - Nome de usuário já em uso

O sistema exibe mensagem de erro informando que o nome de usuário não está disponível. 

#### FA02 - Formato de imagem inválido

O sistema exibe mensagem de erro informando os formatos aceitos (JPG e PNG) e o tamanho máximo permitido. 

---
### UC04 - Buscar Restaurantes

**Ator:** Usuário

**Pré-Condições:** O usuário está na plataforma (autenticado ou não).

**Pós-Condições:** O sistema exibe a lista de restaurantes correspondente aos critérios informados.

### Fluxo Principal

| Passo | Descrição                                                                                                             |
| ----- | --------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa a funcionalidade de busca.                                                                           |
| 2     | O sistema exibe a barra de busca e os filtros disponíveis: localização, categoria, faixa de preço e avaliação mínima. |
| 3     | O usuário digita um termo na barra de busca e/ou seleciona filtros.                                                   |
| 4     | O usuário clica em **Buscar**.                                                                                        |
| 5     | O sistema processa a consulta no banco de dados.                                                                      |
| 6     | O sistema exibe a lista de restaurantes correspondentes, ordenados por relevância.                                    |
| 7     | O usuário visualiza os resultados em formato de lista com nome, categoria, nota e distância.                          |

### Fluxos Alternativos

#### FA01 - Nenhum restaurante encontrado

O sistema exibe mensagem informando que nenhum resultado foi encontrado para os critérios informados e sugere alterar a busca. 

---
### UC05 - Ver Perfil do Restaurante

**Ator:** Usuário

**Pré-Condições:** O usuário está na plataforma (autenticado ou não).

**Pós-Condições:** O usuário visualiza as informações completas do restaurante.

### Fluxo Principal

| Passo | Descrição                                                                                                                                                                          |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário clica em um restaurante na lista de resultados ou recomendações.                                                                                                         |
| 2     | O sistema carrega a página de perfil do restaurante.                                                                                                                               |
| 3     | O sistema exibe nome, descrição, categoria, faixa de preços, horário de funcionamento, formas de pagamento, informações de acessibilidade, aceitação de pets, telefone e endereço. |
| 4     | O sistema exibe o mapa interativo com a localização do restaurante via Leaflet e OpenStreetMap.                                                                                    |
| 5     | O sistema exibe a nota geral e as avaliações publicadas pelos usuários.                                                                                                            |
| 6     | O sistema exibe o score de compatibilidade entre o perfil do usuário e o restaurante.                                                                                              |
| 7     | O usuário navega pelas informações e avaliações.                                                                                                                                   |

### Fluxos Alternativos

#### FA01 - Restaurante sem avaliações

O sistema exibe mensagem informando que o restaurante ainda não possui avaliações e convida o usuário a ser o primeiro a avaliar. 

---
### UC06 - Publicar Avaliação

**Ator:** Usuário autenticado

**Pré-Condições:** O usuário está autenticado e visualizando o perfil de um restaurante.

**Pós-Condições:** A avaliação é salva no banco de dados e exibida no perfil do restaurante.

### Fluxo Principal

| Passo | Descrição                                                                                    |
| ----- | -------------------------------------------------------------------------------------------- |
| 1     | O usuário clica em **Avaliar este restaurante**.                                             |
| 2     | O sistema exibe o formulário de avaliação.                                                   |
| 3     | O usuário atribui a nota geral (1 a 5 estrelas).                                             |
| 4     | O usuário atribui notas por categoria: comida, ambiente, atendimento e custo-benefício.      |
| 5     | O usuário escreve um comentário descrevendo sua experiência.                                 |
| 6     | Opcionalmente, o usuário faz upload de até 5 fotos.                                          |
| 7     | O usuário clica em **Publicar avaliação**.                                                   |
| 8     | O sistema valida os dados inseridos.                                                         |
| 9     | O sistema salva a avaliação no banco de dados e atualiza a nota média do restaurante.        |
| 10    | O sistema exibe mensagem de sucesso e a avaliação passa a aparecer no perfil do restaurante. |

### Fluxos Alternativos

#### FA01 - Nota geral não preenchida

O sistema exibe mensagem informando que a nota geral é obrigatória. 

#### FA02 - Formato de imagem inválido

O sistema exibe mensagem de erro informando os formatos aceitos e o tamanho máximo por foto. 

#### FA03 - Usuário já avaliou este restaurante anteriormente

O sistema exibe mensagem informando que já existe uma avaliação publicada pelo usuário para este restaurante e oferece a opção de editá-la. 

---

### UC07 - Gerenciar Favoritos

**Ator:** Usuário autenticado

**Pré-Condições:** O usuário está autenticado na plataforma.

**Pós-Condições:** A lista de restaurantes favoritos do usuário é atualizada.

### Fluxo Principal

| Passo | Descrição                                                                                            |
| ----- | ---------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa o perfil de um restaurante ou sua página de perfil.                                 |
| 2     | O usuário clica em **Adicionar aos favoritos**.                                                      |
| 3     | O sistema verifica se o usuário já possui 4 restaurantes na lista de favoritos.                      |
| 4     | O sistema exibe as 4 posições disponíveis para o usuário escolher onde deseja inserir o restaurante. |
| 5     | O usuário seleciona a posição desejada.                                                              |
| 6     | O sistema salva o restaurante na posição escolhida.                                                  |
| 7     | O sistema atualiza e exibe a lista de favoritos no perfil do usuário.                                |

### Fluxos Alternativos

#### FA01 - Lista de favoritos já possui 4 restaurantes

1. O sistema informa que a lista está cheia.                                        
2. O sistema solicita que o usuário escolha qual dos 4 favoritos deseja substituir. 
3. O usuário confirma a substituição e o sistema atualiza a lista.                  

#### FA02 - Usuário deseja remover um favorito

1. O usuário acessa sua página de perfil e clica em **Remover** ao lado do restaurante desejado. 
2. O sistema remove o restaurante da lista e exibe a posição como disponível.                    

---

### UC08 - Ver Ranking

**Ator:** Usuário

**Pré-Condições:** Existem restaurantes com avaliações registradas na plataforma.

**Pós-Condições:** O usuário visualiza a lista dos restaurantes mais bem avaliados no período selecionado.

### Fluxo Principal

| Passo | Descrição                                                                                                      |
| ----- | -------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa a seção de ranking na página inicial.                                                         |
| 2     | O sistema exibe o ranking semanal por padrão, com os restaurantes mais bem avaliados na última semana.         |
| 3     | O sistema exibe para cada restaurante: posição no ranking, nome, categoria, nota média e número de avaliações. |
| 4     | O usuário pode alternar entre a visualização semanal e mensal.                                                 |
| 5     | O usuário clica em um restaurante do ranking para acessar seu perfil completo.                                 |

### Fluxos Alternativos

#### FA01 - Nenhum restaurante com avaliações no período

O sistema exibe mensagem informando que não há dados suficientes para o período selecionado. 

---
### UC09 - Ver Recomendações

**Ator:** Usuário autenticado

**Pré-Condições:** O usuário está autenticado e possui histórico de avaliações ou favoritos.

**Pós-Condições:** O sistema exibe restaurantes recomendados com base no perfil do usuário.

### Fluxo Principal

| Passo | Descrição                                                                                                            |
| ----- | -------------------------------------------------------------------------------------------------------------------- |
| 1     | O usuário acessa a seção de recomendações na página principal.                                                       |
| 2     | O sistema analisa o perfil do usuário: categorias avaliadas, notas atribuídas, favoritos e preferências registradas. |
| 3     | O sistema calcula o score de compatibilidade entre o perfil do usuário e os restaurantes cadastrados.                |
| 4     | O sistema exibe os restaurantes com maior compatibilidade, ordenados por score.                                      |
| 5     | Para cada restaurante recomendado, o sistema exibe nome, categoria, nota média e percentual de compatibilidade.      |
| 6     | O usuário clica em um restaurante recomendado para acessar seu perfil.                                               |

### Fluxos Alternativos

#### FA01 - Usuário sem histórico suficiente para gerar recomendações

O sistema exibe os restaurantes mais bem avaliados da plataforma como recomendação padrão e convida o usuário a avaliar mais restaurantes para recomendações personalizadas. 

---

### UC10 - Cadastrar Restaurante

**Ator:** Administrador (FourBites)

**Ator Secundário:** Usuário

**Pré-Condições:** O administrador está autenticado no painel de gestão.

**Pós-Condições:** O restaurante é cadastrado na plataforma e fica disponível para busca pelos usuários.

### Fluxo Principal

| Passo | Descrição                                                                                                                                                                |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1     | O administrador acessa o painel de gestão.                                                                                                                               |
| 2     | O sistema exibe o formulário de cadastro do restaurante.                                                                                                                 |
| 3     | O administrador preenche os campos obrigatórios: nome, descrição, categoria, endereço, telefone, horário de funcionamento, faixa de preço e formas de pagamento aceitas. |
| 4     | O administrador informa se o estabelecimento é acessível para pessoas com deficiência e se aceita pets.                                                                  |
| 5     | O administrador faz upload das fotos do estabelecimento.                                                                                                                 |
| 6     | O administrador clica em **Cadastrar restaurante**.                                                                                                                      |
| 7     | O sistema valida os dados e registra a localização geográfica (latitude/longitude) a partir do endereço informado.                                                       |
| 8     | O sistema salva o restaurante com status **ativo**.                                                                                                                      |
| 9     | O restaurante passa a aparecer nos resultados de busca da plataforma.                                                                                                    |

### Fluxos Alternativos

#### FA01 - Sugestão por usuário

1. O usuário acessa o formulário de sugestão disponível na plataforma.                                                             
2. O sistema exibe um formulário simplificado com os campos: nome, endereço, categoria e, opcionalmente, telefone e site.          
3. O solicitante preenche os dados e clica em **Enviar sugestão**.                                                                 
4. O sistema valida os campos obrigatórios e verifica se o restaurante já não está cadastrado.                                     
5. O sistema registra a sugestão com status **pendente de revisão** e notifica a equipe FourBites.                                 
6. O sistema exibe confirmação ao solicitante informando que a sugestão foi recebida e será avaliada.                              
7. A equipe FourBites analisa a sugestão e decide aprovar e realizar o cadastro seguindo o Fluxo Principal ou rejeitar a sugestão. 

### Fluxos de Exceção

#### FE01 - Campos obrigatórios não preenchidos

O sistema destaca os campos inválidos e exibe mensagem de erro. 

#### FE02 - Endereço não reconhecido pelo sistema

O sistema solicita revisão do endereço informado. 

#### FE03 - Restaurante já cadastrado

O sistema informa que o restaurante já está na plataforma e redireciona para a página do estabelecimento. 

---
### UC11 - Seguir Usuários

**Ator:** Usuário autenticado

**Pré-Condições:** O usuário está autenticado na plataforma.

**Pós-Condições:** O usuário passa a seguir o perfil selecionado na plataforma.

### Fluxo Principal

| Passo | Descrição                                                                       |
| ----- | ------------------------------------------------------------------------------- |
| 1     | O usuário acessa o perfil de outro usuário na plataforma.                       |
| 2     | O sistema exibe as informações públicas do perfil.                              |
| 3     | O usuário clica no botão **Seguir**.                                            |
| 4     | O sistema registra a relação de seguimento entre os usuários.                   |
| 5     | O sistema atualiza a quantidade de seguidores e seguindo dos perfis envolvidos. |
| 6     | O sistema exibe mensagem de confirmação e altera o botão para **Seguindo**.     |

### Fluxos Alternativos

#### FA01 - Usuário já seguido

O sistema informa que o usuário já está sendo seguido. 


