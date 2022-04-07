### Microfrontends


O Micro Frontends é uma técnica que surgiu para lidar com a complexidade de grandes projetos de frontend, onde em um mesmo sistema podemos mesclar diferentes tecnologias de front-end (Angular, AngularJS, React, Vue, etc), mantendo deploy e manutenção independentes.


Ela surgiu para resolver um problema parecido com o que os micro services vieram para resolver no backend: os softwares monolitos. Há tempos percebeu-se que projetos grandes de frontend enfrentavam os mesmos problemas com o passar do tempo: dificuldade na manutenção, dificuldade ao atualizar bibliotecas, impactos imprevistos em pontos diferentes da aplicação, impossibilidade de utilizar uma biblioteca mais nova dentro da mesma aplicação, dificuldade de diferentes times trabalharem na mesma aplicação, etc.

Separando o frontend em aplicações menores possibilitou-se contornar estes problemas.

Até pouco tempo atrás não existiam soluções bem difundidas sobre como resolver este problema. O assunto popularizou-se e ganhou bastante dimensão após a Thoughworks e Martin Fowler explorar mais o assunto, tanto que as principais referências ao assunto na Internet estão ligados a eles.

Quais são os contras?

- O processo de conversação compartilhamento de informação das partes, pode ser complexo se comparada a uma solução "monolítica", a depender de qual informação deseja ser compartilhada.

- Outro contra é o tamanho das requests, que aumentam. Imaginando que, por exemplo, você esteja usando a biblioteca do Bootstrap em mais de um micro frontend na sua aplicação. Neste caso teremos a mesma biblioteca sendo carregada mais de uma vez. Há meios de contornar isto, se necessário.

- Também é preciso avaliar se sua equipe/projeto/empresa é capaz de lidar com diferentes tecnologias de front-end, não somente por causa da linguagem em si mas também das diferenças mais "estruturais": repositório, deploy, versionamento, etc.



### Atomic design 

Da mesma forma que as reações químicas, as interfaces são compostas de componentes menores, como você pode ver na tabela periódica abaixo. Isso significa que podemos dividir interfaces inteiras em blocos de construção fundamentais e aplicar o mesmo processo que acontece no mundo natural para projetar e desenvolver nossas interfaces de usuário!


Essa é a essência básica do Atomic Design. O Atomic Design é uma metodologia composta por cinco estágios distintos, trabalhando juntos para criar sistemas de design de interface de maneira mais deliberada e hierárquica. Os cinco estágios do Atomic Design são:

1. Átomos são os blocos básicos de construção da matéria. Aplicados às interfaces da web, os átomos são nossas tags HTML/componentes básicos, uma imagem de perfil, um label de formulário, um campo de texto ou um botão.
2. Moléculas: são grupos relativamente simples de elementos da interface que funcionam juntos como uma unidade. Por exemplo, uma imagem de perfil, um label, um card e botão podem se combinar em um card de informação do usuário.
3. Organismos são componentes de interface relativamente complexos compostos por grupos de moléculas e/ou átomos e/ou outros organismos. Um exemplo uma lista, composta de cards com imagem de perfil e nome.
4. Modelos colocam componentes em um layout e demonstram a estrutura de conteúdo subjacente do design.
5. Páginas aplicam conteúdo real aos modelos e articulam variações para demonstrar a interface do usuário final e testar a resiliência do sistema de design.


Porque criar um Atomic Design
1. Você pode misturar e combinar componentes
Ao dividir os componentes em átomos básicos, é fácil ver quais partes do site podem ser reutilizadas e como elas podem ser misturadas e combinadas para formar outras moléculas e até organismos. O atômic design nos fornece uma estrutura para navegar entre as partes e a totalidade de nossas UIs.
É por isso que é crucial reiterar que o atômic design não é um processo linear. Seria bobagem projetar botões e outros elementos isoladamente, cruzar os dedos e esperar que tudo se reúna para formar um todo coeso. Em vez disso, pense nele como um modelo mental que nos permite criar UIs e seus design systems subjacentes.
2. Separação clara entre design e conteudo
O design system que estabelecemos deve refletir com precisão a natureza do texto, imagens e outros conteúdos que vivem dentro deles. Da mesma forma, nosso conteúdo deve estar ciente da maneira como será apresentado. 
A estreita relação entre conteúdo e design exige que consideremos os dois ao construir nossas interfaces, e o atômico design é a linguagem estimular essa relação. Embora exista uma separação clara entre o esqueleto da estrutura de conteúdo (templates) e o conteúdo final (páginas), o atômic design reconhece as duas influências mútuas. 
3. Criar um guia de estilo é simples
Se um site e/ou aplicativo é criado de acordo com os princípios do atômic design desde o início, todos os átomos e moléculas criados antes da criação do site podem servir como um guia de estilo básico. Mesmo para sites que não foram criados atomicamente, não é difícil extrapolar os componentes básicos e reuni-los para construir mais páginas. 
Dica: é sempre melhor criar um site atômico desde o início, em vez de tentar introduzir seus princípios posteriormente.
4. Layout fácil de entender
O código de um site projetado atomicamente é geralmente muito mais fácil de ler do que um criado de uma maneira tradicional. Isso é verdade não apenas durante o tempo da criação, mas no futuro, quando um site estiver sendo analisado para referência ou pequenos ajustes. 
Devido à documentação em torno de quais átomos, moléculas e organismos estão sendo usados e onde, é fácil ver o que cada parte do código representa. Outro bônus disso é que facilita a explicação do código para um novo desenvolvedor.
5. O código é mais consistente
Com o Atomic Design, você usa átomos predefinidos para criar o layout do site. É fácil ver quais componentes estão sendo usados para diferentes partes do site. Isso reduz a probabilidade de escrever código duplicado.
Por exemplo, se alguém criar um site sem usar o Atomic Design e exigir, digamos, um botão vermelho, teria que procurar no site inteiro para tentar encontrar um existente. Se isso existisse, eles precisariam copiar e colar esse código na nova instância. Se não houvesse botões vermelhos, eles precisariam criar um novo. No entanto, com o Atomic Design, é fácil voltar à lista de átomos e encontrar o botão vermelho exato.
6. Sem foco em “layouts perfeitos”
Como a idéia por trás do Atomic Design é usar átomos como elementos básicos para a criação do layout, é menos provável que um desenvolvedor crie muitos átomos para algo semelhante. Em vez disso, eles podem simplesmente examinar a lista de átomos existentes e ajustá-los para criar novas moleculas.
Um ótimo exemplo disso seria para títulos em um site. Digamos que um desenvolvedor tenha uma lista de títulos usados em um site, todos em preto: cabeçalho principal, subtítulo e título do parágrafo. Agora eles precisam voltar ao site para adicionar um novo título em azul. Eles podem dar uma olhada nos títulos que já existem e personalizar um deles para obter o resultado que desejam.
7. Prototipagem mais rápida
Ter uma lista de átomos já definidos significa que você pode simular páginas de maneira rápida e fácil – tudo o que é necessário é escolher e combinar os elementos disponíveis para a página. O wireframe pode ser personalizada e refinada para o site final.
8. Mais fácil de atualizar e remover partes do site/aplicativo
Como apenas um átomo, molécula ou organismo está sendo alterado a qualquer momento, é fácil garantir que as atualizações de um componente sejam transmitidas para todas as outras instâncias do site. Da mesma forma, componentes indesejados podem ser facilmente removidos.
9. Menos componentes no geral
Se um desenvolvedor tiver uma lista de átomos, moléculas e organismos apresentados antes do início do desenvolvimento, é mais provável que eles usem o que já existe ao invés de criar novos componentes para pequenas variações. 
Se um título com tamanho de fonte 4.5em for necessário para um design, mas já existir um título de tamanho 4em na lista de átomos, é mais provável que um desenvolvedor escolha o 4em ao invés de criar um título completamente novo. Isso resultará em menos átomos sendo usados no geral, criando um site mais limpo e mais enxuto.




### Clean architecture 

Com as ferramentas atuais de desenvolvimento de software presentes no mercado e a constante adoção de diversos frameworks e bibliotecas, está cada vez mais fácil encontrar desenvolvedores que se deixam levar pela praticidade e produtividade que chegam aliadas a essas ferramentas. Entretanto, é preciso tomar cuidado, visto que com a constante evolução presente nessa área, não são raros os casos em que essas mesmas ferramentas tornam-se obsoletas, fazendo com que as empresas precisem manter softwares com código legado ou migrarem para as tecnologias mais recentes. O problema aqui não é o uso das ferramentas, elas devem sim ser utilizadas, mas com ressalvas, não queremos nossos produtos dependentes de um framework, mas sim que esses mesmos frameworks se adéquem aos nossos produtos. Tendo isso em mente, alguns estudos e metodologias surgiram com a tarefa de tentar diminuir esses problemas, uma delas é a Clean Architecture, apresentada por Robert C. Martin.

As dependências de código-fonte devem apontar apenas para dentro, na direção das políticas de nível mais alto. Robert C. Martin.

A ideia principal por trás da Clean Architecture é a Regra da Dependência, que consiste basicamente em dizer para onde as dependências da nossa arquitetura devem apontar, no caso, sempre apontando para as políticas de mais alto nível.
O que são as políticas de mais alto nível? Martin as define como os componentes que só sofrerão alterações caso as regras de negócios sejam alteradas, como os casos de uso e as entidades, ou seja, apenas em casos muito específicos.
Já as políticas de baixo nível são onde realizamos implementações de bibliotecas e frameworks de terceiros, além de comunicações com o mundo externo.

Qual a vantagem disso? A principal vantagem é manter o núcleo da aplicação independente da tecnologia que estamos utilizando para desenvolver o produto, tornando o código muito mais flexível, reutilizável, abstraído, de fácil manutenção e evolução. Uma vez que os nossos casos de uso não estão atrelados a nenhuma tecnologia em si, a troca de classes concretas, caso necessário, pode ser realizada de forma bastante fácil, desde que possuam interfaces bem definidas.

Principais pontos:
- Divisão em camadas;
- Regra da dependência (flechas apontando sempre para as políticas de mais alto nível);
- Utilização de interfaces;

Domain Layer: A camada mais acima, responsável por armazenar os casos de uso e as entidades, nela estarão presentes todos os protocolos definidos pelo domínio, é a política de nível mais alto presente na aplicação, não há implementações concretas nessa camada, apenas interfaces.

Data Layer: A camada de dados é responsável por implementar as classes concretas dos protocolos definidos em Domain Layer. Pode-se observar que não há comunicação direta com o domínio, as comunicações se dão apenas através das interfaces, tornando o código mais flexível para mudanças, mantendo um acoplamento mais baixo entre as duas camadas. Aqui também serão definidos os protocolos que serão implementados na camada de infraestrutura, que está logo abaixo.

Infra Layer: A camada de infraestrutura é responsável por realizar a comunicação com serviços externos, através de bibliotecas de terceiros ou não. 

