![logo](http://187.7.106.14:7963/uploads/Gruppelli/engenharia-de-software-iii-roteiros/0cc82b6032/logo.jpg)

# **SGAPF**
### **Sistema gerenciador de agências, produtoras e frelancers**

#### **Curso:** Análise e Desenvolvimento de Sistemas 
#### **[Discentes](http://187.7.106.14:7963/dralnum/cine-asgard/wikis/Equipe):** Jonathan Lopes(Back-end)
#### **Orientador:** Prof. Me. Ângelo da Luz
#### **E-mails**: jthan.lopes@gmail.com 
______

### **Motivação / Justificativa**
Após ampla pesquisa encontrei diversos sites para cadastro e busca de freelancers, porém não encontrei nenhum que seja voltado especificamente para agências e produtoras, o que mostra um nicho de mercado com muitas possibilidades. Outros problemas encontrados e que serão melhorados no meu sistema são os filtros de pesquisa que costumam ser limitados ou imprecisos e o sistema de avaliação que costuma ser único (não têm um diferencial para empresas) e extremamente simples.

### **Objetivo Geral**
Pesquisar, discutir e implementar uma aplicação web/rede social para cadastro de agências, produtoras e freelancers. O objetivo principal da aplicação é facilitar a comunicação entre esses três meios e oferecer recursos avançados de pesquisa, onde as agências podem pesquisar produtoras e freelancers a partir de avaliações feitas por outras agências, contendo recursos avançados de filtro, como por exemplo: categoria, subcategoria, estado, nota, cnpj, freelancer ou produtora, recomendações, tecnologia específica. Conterá também um sistema de avaliação/indicação de produtoras e freelancers, onde existirá uma avaliação pública e uma avaliação mais completa que só poderá ser visualizada pelas agências, ou somente pelas produtoras e freelancers.

### **Objetivos Específicos** 
A seguir serão apresentados os objetivos específicos do trabalho.
* Pesquisar sistemas semelhantes;
* Elaborar o cronograma da aplicação;
* Pesquisar e definir tecnologias que serão utilizadas;
* Desenvolver diagramas, requisitos e wireframes da aplicação;
* Implementar o CRUD do sistema;
* Implementar todas as funcionalidades da aplicação.

### **Levantamento dos Requisitos**
As técnicas usadas no levantamento de requisitos foram:
* Brainstorming;
* Análise de sistemas existentes.

### **Requisitos Funcionais**
* [RF 001] CRUD de filmes
* [RF 002] CRUD de sessões
* [RF 003] CRUD de horários
* [RF 004] CRUD de salas
* [RF 005] CRUD de usuários - administradores, funcionários e clientes
* [RF 006] CRUD de promoções
* [RF 007] Venda de ingressos
* [RF 008] Relatório de vendas de ingressos
* [RF 009] Relatório de clientes cadastrados
* [RF 010] Relatório listando todos os funcionários cadastrados
* [RF 011] Relatório de sessões/filmes em cartaz

### **Requisitos Não Funcionais**
* [RNF 001] O sistema deverá ser desenvolvido em linguagem PHP e também utilizar o
*framework* CodeIgniter
* [RNF 002] O sistema deve ter um filtro de permissão em todas as páginas do sistema
* [RNF 003] O sistema deverá possui um *design* responsivo
* [RNF 004] Todos os usuários do sistema terão suas senhas salvas criptografadas no banco de dados
* [RNF 005] Os dados salvos no banco de dados do sistema como filmes, funcionários, salas,
horários, programação e sessões poderão ser alterados e excluídos pelo administrador
* [RNF 006] O sistema deve respeitar todos os direitos reservados de outras empresas
* [RNF 007] Todo o sistema deve respeitar as políticas e procedimentos corporativos da empresa
* [RNF 008] O sistema deverá conter um sistema de pontos para posteriormente ser trocado
em promoções
* [RNF 009] Envio de e­mail para o cliente no ato de cadastro ou compra de ingressos
* [RNF 010] O sistema deve permitir a baixa automática de lugares na sala quando for vendido
ingressos
* [RNF 011] O sistema deve enviar um link de recuperação de senha para o email do cliente
* [RNF 012] O sistema deve bloquear o acesso após 3 erros de digitação da senha

### **Considerações da Banca**
* Texto impessoal
* Itálico em palavras em inglês
* Abranger … (funcionalidades) o que quer dizer? 
* Retirar ou revisar a pontuação das funcionalidades 
* Cronograma, detalhar melhor e mostrar legenda
* Como é a divisão do grupo? Funcionamento?
* Rever pontuação da wiki
* Criar cronograma dentro da própria wiki
* Queria ter visto ou ER ou Diagrama de Classes
* Cadê a modelagem do ER e Classes que está no cronograma?
* *issues*, *milestone*, *branchs*…
* Como será a compra?
* Integração com redes sociais e utilização das redes sociais
* Vocês têm contato com a administração do cinema?
* Cliente → O que são os pontos?
* Relatório → Data de emissão
* Cadastrar-se colocar o "Repetir a senha"

### **[Diagrama de Classes](http://187.7.106.14:7963/dralnum/cine-asgard/wikis/DiagramaDeClasses)**
![Diagrama de Classe](http://187.7.106.14:7963/uploads/dralnum/cine-asgard/d719c47298/Diagrama_de_Classe_Final.png)

### **[Diagrama ER](http://187.7.106.14:7963/dralnum/cine-asgard/wikis/DiagramaER)**
![Diagrama ER](http://187.7.106.14:7963/uploads/dralnum/cine-asgard/f73c7a40aa/chrome_2016-12-07_17-49-15.png)

### ***[Layout](http://187.7.106.14:7963/dralnum/cine-asgard/wikis/Layout)***
![Layout - Home](http://187.7.106.14:7963/uploads/dralnum/cine-asgard/a6d8932202/Layout_-_Home.png)

### **[Diagrama de Casos de Uso](http://187.7.106.14:7963/dralnum/cine-asgard/wikis/DiagramaDeCasoDeUso)**

### **Cronograma**
A seguir será apresentado o cronograma do trabalho.
_______

               | Janeiro | Fevereiro | Março | Abril | Maio
------------ | ------------- | ------------- | ------------- | ------------- | -------------
Elaborar ideias para o projeto | X | X | X |  | 
Definir tecnologias que serão utilizadas | X | X | X  | X | 
Estudar tecnologias que serão utilizadas | X | X | X  | X | 
Organizar wiki do projeto | X | X | X |  | 
Leventar Requisitos do sistema | X | X |  |  | 
Modelar os diagramas do sistema | X | X | X |  | 
Modelar o *Layout* do sistema |  | X | X |  | 
Implementar o CRUD do sistema |  | X | X |  | 
Testar o CRUD |  | X | X |  | 
Organizar a WIKI | X | X | X | X | X
Desenvolver o Sistema |  | O | O | O | 
Testar o Sistema |  |  | O | O | 
Corrigir *Bugs* do Sistema |  |  |  | O | O




Legenda:
* - :  Em Espera 
* O : Em Andamento 
* X : Concluído 


### **Conclusões**

### **Trabalhos Futuros**













