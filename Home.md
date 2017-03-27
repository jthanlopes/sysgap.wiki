![logo](http://187.7.106.14:7963/uploads/Gruppelli/engenharia-de-software-iii-roteiros/0cc82b6032/logo.jpg)

# **SysGAP**
### **Sistema gerenciador de agências, produtoras e _freelancers_**

#### **Curso:** Tecnólogo em Análise e Desenvolvimento de Sistemas 
#### **Discente:** Jonathan Lopes dos Santos
#### **E-mail:** jthan.lopes@gmail.com
#### **Orientador:** Prof. Me. Ângelo Luz 
______

### **Motivação / Justificativa**
Com a atual expansão do mercado de TI e o lançamento de novas tecnologias para os mais variados sistemas, algumas empresas de grande porte acabam terceirizando alguns serviços para empresas menores especialistas nessas tecnologias. Após extensa pesquisa de mercado, foram encontrados diversos sistemas de cadastro e busca de _freelancers_, porém não foram encontrados sistemas que cadastrem agências e produtoras de conteúdo especializado, o que torna esse sistema uma excelente oportunidade de mercado. Outros problemas encontrados durante a pesquisa e que serão melhorados com o novo sistema são os filtros de pesquisa que costumam ser limitados ou imprecisos e o sistema de avaliação que costuma ser único (não têm um diferencial para empresas) e extremamente simples.

### **Objetivo Geral**
Pesquisar, discutir e implementar uma aplicação web para cadastro de agências, produtoras e freelancers. O objetivo principal é facilitar a comunicação entre esses três meios e oferecer recursos avançados de busca, que conterão filtros, como por exemplo: categoria, subcategoria, estado, nota, cnpj, agência, freelancer ou produtora, recomendações, tecnologia específica. Conterá também um sistema de avaliação/indicação, onde existirá uma avaliação pública e uma avaliação mais completa que só poderá ser visualizada pelas agência ou somente pelas produtoras ou _freelancers_.

### **Objetivos Específicos** 
A seguir serão apresentados os objetivos específicos do trabalho.
* Pesquisar sistemas semelhantes;
* Elaborar o cronograma da aplicação;
* Pesquisar e definir tecnologias que serão utilizadas;
* Desenvolver diagramas, requisitos e wireframes da aplicação;
* Implementar o CRUD do sistema;
* Implementar todas as funcionalidades da aplicação.
* Criar rotina de testes.
* Manter a wiki atualizada.

### **Levantamento dos Requisitos**
As técnicas usadas no levantamento de requisitos foram:
* _Brainstorming_;
* Análise de sistemas existentes.

### **Requisitos Funcionais**
O projeto possui os seguintes requisitos funcionais:
* [RF001] - CRUD de agências;
* [RF002] - CRUD de produtoras;
* [RF003] - CRUD de freelancers;
* [RF004] - CRUD de administradores;
* [RF005] - Avaliação simplificada;
* [RF006] - Avaliação completa;
* [RF007] - Filtros de pesquisa, exemplos: categoria, subcategoria, estado, nota, cnpj, _freelancer_ ou produtora, recomendações, tecnologia específica.
* [RF008] - Cadastro de _jobs_ feito por produtoras e agências;
* [RF009] - Criação de equipes de _freelancers_ para _jobs_;
* [RF010] - _Board_ de _jobs_ em aberto;
* [RF011] - Notificação de novos _jobs_ no perfil.
* [RF012] - Cadastro de portfólio.

### **Requisitos Não Funcionais**
O projeto possui os seguintes requisitos não funcionais:
* [RNF001] - Login com redes sociais;
* [RNF002] - A avaliação simplificada será do tipo “estrela”;
* [RNF003] - O sistema web será desenvolvido com MeteorJS;
* [RNF004] - O sistema deve classificar os jobs conforme a experiência da produtora ou freelancer;
* [RNF005] - Será responsivo;
* [RNF006] - Criptografia com bcrypt;
* [RNF007] - Confirmação de cadastro via email;
* [RNF008] - Recuperação de senha por email;

### **Tecnologías que serão utilizadas**

MeteorJS (_framework open-source_ e _full-stack_)
 * Servidor - NodeJS
 * Banco de dados - Mongo
 * Cliente - VueJS ou ReactJS

### **Funcionamento do sistema de avaliação**

A aplicação contará com dois sistemas de avaliação, ambos funcionarão com avaliação em “estrela”, o público será como uma avaliação geral, e o outro sistema vai ser exibido conforme a categoria (agência, produtora ou freelancers) e vai contar com mais pontos de avaliação e uma área para avaliação descritiva.

**Avaliação feita pelas agências e produtoras:** pontualidade, conhecimentos, trabalho em equipe, você recomendaria esse freela?

**Avaliação feita pelos _freelancers_:** Remuneração e benefícios, ambiente de trabalho, oportunidade de crescimento, você recomendaria essa agência ou produtora?

### Organograma de ideias
Foi utilizado o site mindmeister.com para representar as principais ideias do projeto.
![logo](http://image.prntscr.com/image/686b3efc819f4327a28653f552bf81f2.png)

### **Cronograma**
A seguir será apresentado o cronograma do projeto.
_______

Atividades                                        | Janeiro  | Fevereiro | Março | Abril | Maio | Junho | Julho | Agosto |
--------------------------------------------------| -------- |-----------|------ |-------|------|-------|-------|--------|
 Elaborar ideias para o projeto                   |     X    |     X     |   X   |       |      |       |       |        |
 Definir tecnologias que serão utilizadas         |     X    |     X     |   O   |       |      |       |       |        |
 Estudar tecnologias que serão utilizadas         |     X    |     X     |   O   |   -   |   -  |       |       |        |
 Estudar sistemas semelhantes                     |     X    |     X     |   X   |       |      |       |       |        |
 Construir diagrama E-R                           |          |           |   -   |   -   |      |       |       |        |
 Implementar base de dados                        |          |           |       |   -   |   -  |       |       |        |
 Preparar a estrutura de desenvolvimento          |          |           |   O   |   -   |      |       |       |        |
 Implementar a aplicação e suas funcionalidades   |          |           |       |   -   |   -  |   -   |   -   |   -    |
 Fazer testes no sistema                          |          |           |       |       |      |   -   |   -   |   -    |
 Organizar wiki do projeto                        |     X    |     X     |   O   |   -   |   -  |   -   |   -   |   -    |

Legenda:
* - :  Em Espera 
* O : Em Andamento 
* X : Concluído 