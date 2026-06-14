# Banco de Dados - FourBites

O banco de dados do FourBites será implementado utilizando o PostgreSQL, um sistema gerenciador de banco de dados relacional de código aberto amplamente utilizado em aplicações web. A escolha do PostgreSQL ocorreu devido à sua robustez, confiabilidade e suporte a tipos de dados complexos.

A modelagem foi realizada por meio do Modelo Entidade-Relacionamento (MER), permitindo representar visualmente as entidades do sistema, seus atributos e relacionamentos. Essa modelagem servirá como base para a futura implementação e estruturação do banco de dados da plataforma.

## Estrutura do Banco de Dados

O banco de dados da plataforma é composto pelas seguintes entidades:

### Usuário

A tabela **usuario** armazena os dados cadastrais dos usuários da plataforma, incluindo informações pessoais e credenciais de acesso.

**Principais atributos:**

- id
- nome
- username
- email
- senha
- foto_perfil
- bio
- data_nascimento

### Restaurante

A tabela **restaurante** armazena as informações dos estabelecimentos cadastrados na plataforma.

**Principais atributos:**

- id
- nome
- descricao
- categoria_id
- faixa_preco
- aceita_pets
- acessivel
- horario
- telefone
- endereco
- latitude
- longitude


### Avaliação

A tabela **avaliacao** registra as avaliações publicadas pelos usuários sobre os restaurantes.

**Principais atributos:**

- id
- usuario_id
- restaurante_id
- nota_geral
- nota_comida
- nota_ambiente
- nota_atendimento
- nota_custo
- comentario
- data_avaliacao
- fotos

### Favorito

A tabela **favorito** gerencia os restaurantes favoritos dos usuários.

**Principais atributos:**

- id
- usuario_id
- restaurante_id
- posicao
- data_adicao


### Categoria

A tabela **categoria** armazena as categorias gastronômicas utilizadas para classificar os restaurantes.

**Principais atributos:**

- id
- nome
- descricao
- icone

### Forma de Pagamento

A tabela **forma_pagamento** armazena os métodos de pagamento aceitos pelos restaurantes.

**Principais atributos:**

- id
- nome

### Restaurante_Forma_Pagamento

A tabela **restaurante_forma_pagamento** realiza o relacionamento entre restaurantes e formas de pagamento, permitindo que um restaurante aceite múltiplos métodos de pagamento.

**Principais atributos:**

- restaurante_id
- forma_pagamento_id


## Relacionamentos

Os principais relacionamentos do banco de dados são:

- Um usuário pode publicar diversas avaliações.
- Um restaurante pode receber diversas avaliações.
- Um usuário pode possuir até quatro restaurantes favoritos.
- Um restaurante pertence a uma categoria gastronômica.
- Um restaurante pode aceitar múltiplas formas de pagamento.
- Uma forma de pagamento pode estar associada a diversos restaurantes.


## Tecnologias Futuras

- PostgreSQL
- Spring Boot
- Spring Data JPA
- Hibernate

## Modelo Entidade-Relacionamento (MER)

![Modelo Entidade-Relacionamento](imagens/banco_mer.png)

