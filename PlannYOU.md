# 1  INTRODUÇÃO
Esta seção tem por objetivo documentar o projeto referente ao trabalho de conclusão da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização desse trabalho, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.

## 1.1 MOTIVAÇÃO
| **O problema é...** | Criar uma rotina que seja viável para os estudos e compromissos do dia a dia, falta de foco e distribuição do tempo durante atividades, não conseguir equilibrar adequadamente as matérias de acordo com a sua necessidade e falta do método de aprendizado pessoal mais funcional. |
| ----------- | ----------- |
| **Que afeta...** | Estudantes que buscam a aprovação em concursos, vestibulares, outros processos seletivos e pessoas que visam aprimorar suas técnicas de estudos e otimizar seu aprendizado. |
| **O impacto disto é...**| Facilitar a jornada do estudante e levá-lo ao seu objetivo, como aumentar o desempenho de estudos e conseguir a aprovação em processos seletivos. |
| **A solução seria...** | Criar uma plataforma que direcione o(a) estudante ao método de estudos personalizado mais eficaz, auxiliar na organização de matérias e conteúdos por período de tempo, ciclar intervalos de estudo, lembrar o estudante de afazeres e das datas importantes e aumentar o foco em atividades selecionadas. |

## 1.2 BUSINESS MODEL CANVAS
![alt text](https://github.com/pjuliaa/imagens2/blob/main/CANVAS.png)

## 1.3 VISÃO GERAL DA SOLUÇÃO
· É proposto o desenvolvimento de um sistema de estudos, que vai organizar as disciplinas e conteúdos estudados, a estudar e a revisar, criar cronogramas, atividades e simulados personalizados e unificar a organização dos estudos. O objetivo do sistema é tonar mais rápido o processo de estudo e garantir menos desgaste do aluno até o alcance dos objetivos, ao mesmo tempo possibilitar melhor controle das de desempenho por parte do estudante e/ou da instituição. Deverão ser gerados os seguintes relatórios: desempenho de estudo por conteúdo e disciplina, que serão analisados por meio de atividades, simulados e quizes. O sistema deverá permitir o acesso de informações de desempenho dos alunos às respectivas instituições vinculadas. Após a contratação da plataforma, o cliente possui 7 dias para teste gratuito.


# 2 DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE
![alt text](https://github.com/pjuliaa/Imagens/blob/main/Trello.png)

# 3 ESPECIFICAÇÃO DE REQUISITOS

Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs) e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação.

A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:

· Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.

· Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.

· Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

## 3.1 ATORES
| **Ator** | **Descrição** |
| ----------- | ----------- |
| Instituição | Instituições de ensino. |
| Estudante independente | Estudantes que não estão vinculados a uma instituição de ensino. |
| Estudante dependente | Estudantes que estão vinculados a uma instituição de ensino. |

## 3.2 REQUISITOS FUNCIONAIS
|RF01- O sistema deve permitir o cadastro de conta institucional para acessar o sistema|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF02- O sistema deve permitir o cadastro de conta estudantil para acessar o sistema|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF03- O sistema deve permitir a autenticação de conta institucional para acessar o sistema|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF04- O sistema deve permitir a autenticação de conta estudantil para acessar o sistema|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF05- O sistema deve permitir o acesso de informações de desempenho dos alunos por meio da conta instituição contratante|
| ---------------- |
|**Prioridade:** ( x ) Desejável ( ) Essencial ( ) Importante|

|RF06- O sistema deve permitir a contratação de conta institucional pela plataforma via Pix, boleto, e cartão de crédito|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF07- O sistema deve permitir a contratação de conta estudantil pela plataforma via Pix, boleto, e cartão de crédito|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RF08- O sistema deve permitir que sejam feitos relatórios estatísticos de desempenho estudantil por meio quiz|
| ---------------- |
|**Prioridade:** ( ) Desejável ( ) Essencial ( x ) Importante|


## 3.3 REQUISITOS NÃO FUNCIONAIS
|RNF01- O sistema deve operar via interface web|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF02- O sistema deve armazenar informações em banco de dados MySQL|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF03- O back-end do sistema deve ser desenvolvido em node.js|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF04- O front-end do sistema deve ser desenvolvido em react|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RNF05- Todos os controles de interface devem ter um campo de ajuda associado|
| ---------------- |
|**Prioridade:** ( x ) Desejável ( ) Essencial ( ) Importante|

## 3.4 REGRAS DE NEGÓCIO
|RN01- O cliente terá 7 dias de teste gratuito para os recursos da plataforma|
| ---------------- |
|**Prioridade:** ( x ) Desejável ( ) Essencial ( ) Importante|

|RN02- O estudante deverá efetuar o quiz para acessar o conteúdo da plataforma|
| ---------------- |
|**Prioridade:** ( ) Desejável ( ) Essencial ( x ) Importante|

|RN03- Serão aceitos pagamentos via pix, cartões de crédito e boleto|
| ---------------- |
|**Prioridade:** ( ) Desejável ( ) Essencial ( x ) Importante|

|RN04- As informações serão atualizadas diariamente as instituições|
| ---------------- |
|**Prioridade:** ( x ) Desejável ( ) Essencial ( ) Importante|

|RN05- O software estará de acordo com as leis LGPD e as leis vigentes do seu ramo|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|

|RN06- Tratamento dos dados|
| ---------------- |
|**Prioridade:** ( ) Desejável ( x ) Essencial ( ) Importante|


# 4 DIAGRAMAS DE CASOS DE USO
![alt text](https://github.com/pjuliaa/Imagens/blob/main/Captura%20de%20tela%202022-11-16%20220722.png)

# 5 REFERENCIAS
1- https://www.markdownguide.org/cheat-sheet/
2- https://www.guiaempreendedor.com/guia/o-que-business-model-canvas
3- https://codificar.com.br/requisitos-funcionais-nao-funcionais/
4- https://spotifyapp.github.io/Spotify/Modulos/Modelagem/especificacao-suplementar/
