# Anteprojeto - FourBites

## Introdução

O avanço das tecnologias digitais e a expansão do acesso à internet transformaram significativamente a maneira como as pessoas se comunicam, consomem informações e tomam decisões no cotidiano. Nesse cenário, as plataformas digitais e as redes sociais passaram a exercer forte influência sobre o comportamento dos consumidores, especialmente no setor alimentício, onde avaliações online, recomendações e compartilhamento de experiências passaram a desempenhar papel central na escolha de restaurantes e estabelecimentos gastronômicos.

As redes sociais modificaram a relação entre consumidores e conteúdo digital, permitindo maior interação, compartilhamento de opiniões e formação de comunidades virtuais. O crescimento da internet e das mídias sociais proporcionou mudanças importantes na forma como os indivíduos se relacionam com a informação e com seus hábitos de consumo, influenciando diretamente comportamentos alimentares e decisões relacionadas à alimentação (MACÊDO; ROCHA; MACHADO, 2023).

Nesse contexto, o Instagram, TikTok e outras plataformas digitais passaram a influenciar diretamente a percepção dos usuários sobre restaurantes, produtos e experiências gastronômicas. A presença de influenciadores digitais e conteúdos patrocinados tornou-se um fator relevante na construção de opiniões e tendências de consumo. Influenciadores digitais exercem grande impacto no comportamento dos consumidores ao promover produtos e serviços por meio das redes sociais, utilizando sua visibilidade para influenciar escolhas e hábitos dos usuários (MOTA et al., 2019).

Entretanto, apesar da popularização das plataformas de avaliação gastronômica, muitos sistemas ainda apresentam limitações relacionadas à superficialidade das avaliações, excesso de publicidade, baixa personalização e pouca confiabilidade das recomendações apresentadas. Em muitos casos, os usuários têm dificuldade em encontrar opiniões detalhadas e autênticas que realmente auxiliem na tomada de decisão sobre onde consumir (BARRETO; OLIVEIRA, 2024).

Diante desse cenário, surge o FourBites, uma aplicação web desenvolvida com o objetivo de proporcionar uma experiência mais personalizada, interativa e confiável para usuários interessados em gastronomia. A plataforma busca valorizar avaliações orgânicas e experiências reais compartilhadas pelos próprios consumidores, permitindo a publicação de opiniões detalhadas, imagens, listas personalizadas e recomendações baseadas nas preferências dos usuários.

Além disso, o sistema pretende contribuir para a valorização de restaurantes locais e para a construção de uma comunidade digital voltada à troca genuína de experiências gastronômicas. Dessa forma, o FourBites busca unir tecnologia, experiência do usuário e interação social em uma plataforma que torne o processo de descoberta de restaurantes mais transparente, colaborativo e confiável.

## Objetivo Geral

Desenvolver um sistema de avaliação de restaurantes que permita aos usuários compartilhar experiências e opiniões orgânicas, além de consultar informações relevantes sobre os estabelecimentos, auxiliando na tomada de decisão e na descoberta de novos restaurantes.

## Objetivos Específicos

* Realizar o levantamento e a análise dos requisitos necessários para o desenvolvimento da plataforma proposta;
* Desenvolver funcionalidades de cadastro, autenticação e gerenciamento de usuários com Java e Spring Boot, garantindo a segurança e integridade dos dados por meio de endpoints REST e mecanismos de autenticação;
* Elaborar a identidade visual e a interface do sistema com Figma para prototipação, e implementá-la com HTML, CSS, JavaScript e Bootstrap, priorizando acessibilidade, responsividade e experiência do usuário;
* Modelar e estruturar o banco de dados no PostgreSQL, responsável pelo armazenamento das informações dos usuários, restaurantes e avaliações;
* Implementar um sistema de busca e aplicação de filtros no front-end com HTML, CSS e JavaScript, facilitando a descoberta de restaurantes conforme preferências e necessidades dos usuários;
* Desenvolver funcionalidades que permitam aos usuários publicar avaliações orgânicas, incluindo atribuição de notas, comentários, imagens e relatos de experiências;
* Criar perfis detalhados para os restaurantes, com exibição de localização por meio da integração entre Leaflet e OpenStreetMap, contendo informações como cardápio, horário de funcionamento, ambiente, acessibilidade, aceitação de pets e demais características do estabelecimento;
* Permitir a personalização dos perfis de usuários, incluindo foto de perfil, biografia, lista de restaurantes favoritos, histórico de avaliações e recomendações;
* Desenvolver um sistema de avaliações baseado em categorias específicas, possibilitando análises mais detalhadas sobre aspectos como atendimento, ambiente, custo-benefício e qualidade dos produtos, com lógica de negócio implementada no back-end em Java;
* Incentivar a interação entre os usuários por meio do compartilhamento de opiniões e recomendações confiáveis, fortalecendo a proposta de uma comunidade gastronômica colaborativa.

## Tecnologias Utilizadas

## Front-end

* HTML5
* CSS3
* JavaScript
* Bootstrap

### Responsabilidades

* Construção da interface do usuário;
* Responsividade para dispositivos móveis;
* Validação de formulários;
* Consumo da API REST.

## Back-end

* Java
* Spring Boot
* Spring Data JPA

### Responsabilidades

* Regras de negócio;
* Autenticação e autorização;
* Gerenciamento de avaliações;
* Rankings semanais e mensais;
* API REST.

## Banco de Dados

* PostgreSQL

### Responsabilidades

* Armazenamento de usuários;
* Armazenamento de restaurantes;
* Armazenamento de avaliações;
* Relacionamentos entre entidades.

## APIs e Integrações

* Leaflet: Biblioteca utilizada para exibição de mapas interativos.
* OpenStreetMap: Serviço utilizado para fornecer dados geográficos e localização dos restaurantes.

## Ferramentas de Desenvolvimento

* Figma: Utilizado para prototipação e definição da identidade visual.
* Git e GitHub: Utilizados para controle de versão e colaboração da equipe.
* Visual Studio Code: Ambiente de desenvolvimento adotado no projeto.

## Funcionalidades Previstas

### Usuários

* Cadastro de conta;
* Login e autenticação;
* Recuperação de senha;
* Edição de perfil;
* Lista de favoritos;
* Histórico de avaliações.

### Restaurantes

* Perfil completo do estabelecimento;
* Localização em mapa;
* Informações de funcionamento;
* Cardápio;
* Informações sobre acessibilidade;
* Informações sobre aceitação de pets.

### Avaliações

* Publicação de avaliações;
* Sistema de notas;
* Upload de imagens;
* Comentários detalhados;
* Avaliações por categorias.

### Busca

* Pesquisa de restaurantes;
* Aplicação de filtros;
* Recomendações personalizadas.

## Estudo da Arte

## Google Maps

O Google Maps é uma das plataformas digitais mais utilizadas mundialmente para localização de estabelecimentos e navegação. Além das funcionalidades de mapas e rotas, a plataforma oferece recursos voltados à avaliação de restaurantes e compartilhamento de experiências por parte dos usuários.

No sistema, é possível visualizar notas, comentários, imagens, horários de funcionamento, telefone, localização e informações adicionais sobre os estabelecimentos. A aplicação também utiliza recursos de geolocalização para recomendar restaurantes próximos ao usuário e facilitar a tomada de decisão.

Entretanto, apesar da ampla utilização e praticidade, muitas avaliações disponíveis na plataforma acabam sendo superficiais e pouco detalhadas, uma vez que o foco principal do Google Maps está relacionado à navegação e localização, e não especificamente à experiência gastronômica (GOOGLE MAPS, 2026).

## YELP

O Yelp é uma plataforma especializada em avaliações de estabelecimentos comerciais, principalmente restaurantes, cafeterias, bares e serviços locais. O aplicativo permite que usuários publiquem avaliações detalhadas, atribuam notas, compartilhem imagens e descrevam experiências relacionadas aos estabelecimentos visitados.

No entanto, a plataforma apresenta algumas limitações relacionadas à autenticidade das avaliações e à forte presença de conteúdos patrocinados e interesses comerciais, o que pode impactar a confiabilidade das recomendações apresentadas aos usuários (YELP, 2026).

## BOCA

O Boca é uma plataforma voltada à interação social gastronômica, permitindo que usuários avaliem restaurantes, publiquem opiniões, realizem check-ins e compartilhem experiências gastronômicas com amigos e seguidores (BOCA, 2026).

Apesar de apresentar uma proposta inovadora, o Boca ainda possui menor alcance e quantidade de avaliações quando comparado às plataformas mais consolidadas no mercado gastronômico digital. Além disso, a plataforma encontra-se disponível apenas para dispositivos Apple (iOS), o que limita o acesso de usuários de outros sistemas operacionais, reduzindo sua abrangência e acessibilidade no mercado.

## Referências Bibliográficas

* BARRETO, R. C. da S. M.; OLIVEIRA, F. C. R. O poder das avaliações online na gastronomia: uma análise do conteúdo de fãs de comida no TripAdvisor. Revista Observatório de la Economía Latinoamericana, Curitiba, v. 22, n. 6, p. 1-21, 2024. Disponível em: https://ojs.observatoriolatinoamericano.com/ojs/index.php/olel/article/view/5391. Acesso em: 20 maio 2026.
* BOCA. Boca: avalie restaurantes. [S.l.], 2026. Disponível em: https://apps.apple.com/br/app/boca-avalie-restaurantes/id6754395555. Acesso em: 21 maio 2026.
* BOOCH, Grady; RUMBAUGH, James; JACOBSON, Ivar. UML: guia do usuário. 2. ed. Rio de Janeiro: Elsevier, 2012.
* GOOGLE MAPS. Google Maps Platform. [S.l.], 2026. Disponível em: https://maps.google.com. Acesso em: 21 maio 2026.
* LOVABLE. Lovable: Create Apps & Websites with AI . [S.I], 2026. Disponível em: https://lovable.dev/. Acesso em: 22 maio 2026.
* MACÊDO, L. C. C.; ROCHA, D. C.; MACHADO, R. J. A. Impacto das redes sociais na alimentação. Revista Interagir, Fortaleza, v. 18, n. 124, p. 39-40, out./dez. 2023. Disponível em: https://doi.org/10.12662/1809-5771RI.124.4946.p39-40.2023. Acesso em: 20 maio 2026.
* MORAES, D. C.; SILVA, L. M.; SILVA, M. F. Internet como ferramenta tecnológica e as consequências de seu uso: aspectos positivos e negativos. Semana Acadêmica Revista Científica, Fortaleza, v. 1, n. 55, 2014. Disponível em: https://semanaacademica.org.br/artigo/internet-como-ferramenta-tecnologica-e-consequencias-de-seu-uso-aspectos-positivos-e. Acesso em: 20 maio 2026.
* OLIVEIRA MOTA, João de Jesus et al. Análise de conteúdos de posts sobre alimentação divulgados por influenciadoras digitais na rede social Instagram. DEMETRA: Alimentação, Nutrição & Saúde, Rio de Janeiro, v. 14, p. e39076, 2019. DOI: 10.12957/demetra.2019.39076. Disponível em: https://www.e-publicacoes.uerj.br/demetra/article/view/39076. Acesso em: 20 maio 2026.
* SILVA, C. R. M.; TESSAROLO, F. M. Influenciadores digitais e as redes sociais enquanto plataforma de mídia. In: CONGRESSO BRASILEIRO DE CIÊNCIAS DA COMUNICAÇÃO, 39., 2016, São Paulo. Anais [...]. São Paulo: Intercom, 2016. p. 1-13.
* SOMMERVILLE, Ian. Engenharia de software. 10. ed. São Paulo: Pearson Education do Brasil, 2018.
* YELP. Yelp: restaurantes e avaliações. [S.l.], 2026. Disponível em: https://www.yelp.com. Acesso em: 21 maio 2026.
