# Documento de Visão  

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
05/03/2020|1.0|Definição Inicial|Gabriel Siqueira
05/03/2020|1.0.1|Diretório de equipe|Leonardo Iglesias
05/03/2020|1.0.2|Diretório do cliente|Bruno Rosa
05/03/2020|1.0.3|Proposta de solução|Arthur Medeiros
05/03/2020|1.0.4|Descrição do produto|Bruno Rosa
12/03/2020|1.0.5|Funcionalidades|Arthur Medeiros e Bruno Rosa
12/03/2020|1.0.6|Restrições|Bruno Rosa e Leonardo Iglesias
  
## 1. Objetivo  
Implementar um sistema onde o aluno pode consultar o local e horário de suas aulas.

## 2. Descrição do Problema  
<sub>_Fornece uma declaração resumida do problema a ser resolvido por este projeto._</sub>  


O problema de|não existir acesso a informação online sobre salas de aula 
-------------|-------------------------------------
afeta|**todos os alunos, principalmente ingressantes**  
cujo impacto é|**demasiado tempo perdido procurando salas de aula** 
uma boa solução seria|**uma aplicação web, permitindo o acesso direto em qualquer lugar.**


## 3. Definição das Partes Interessadas  


### Cliente  

Nome|Descrição|Responsabilidades
-----|------|---------
_Aluno_ |_Estudante do campus_|_Consultar e visualizar as suas aulas_ 
_Professor_ |_Lecionador do campus_|_Marcar as aulas e notificar os alunos em caso de mudanças no plano previsto_

### Time de Desenvolvimento

Nome|Descrição|Responsabilidades
-----|------|---------
_Arthur Medeiros_ |_Equipe de Documentação_|_Responsável por criar e revisar a documentação do projeto._ 
_Augusto_ |_Equipe de Desenvolvimento_|_Responsável pela implementação do projeto._
_Bruno Rosa_ |_Equipe de Documentação_|_Responsável por criar e revisar a documentação do projeto._
_Cristina Vilas-Bôas_ |_Equipe de Desenvolvimento_|_Responsável pela implementação do projeto._
_Gabriel Siqueira_ |_Equipe de Diagramação_|_Responsável por criar e revisar os diagramas do projeto._
_Guilherme_ |_Equipe de Diagramação_|_Responsável por criar e revisar os diagramas do projeto._
_João Marcos_ |_Equipe de Requisitos_|_Responsável por definir e revisar os requisitos do projeto do projeto._
_Lara_ |_Equipe de Desenvolvimento_|_Responsável pela implementação do projeto._
_Leonardo Iglesias_ |_Equipe de Documentação_|_Responsável por criar e revisar a documentação do projeto._
_Leonardo de Souza_ |_Equipe de Requisitos_|_Responsável por definir e revisar os requisitos do projeto do projeto._
_Thiago_ |_Equipe de Diagramação_|_Responsável por criar e revisar os diagramas do projeto._
_William José_ |_Equipe de Desenvolvimento_|_Responsável pela implementação do projeto._




## 4. Descrição do Produto  
<sub> _Fornece uma declaração de alto nível resumindo a posição que o produto pretende atingir no mercado. Utilize o modelo abaixo:_ </sub>

Para| **Alunos e Professores**  
----|------  
Que | **Por muitas vezes desconhecem o lugar onde terão aula ou qual o professor responsável pela mesma**   
O   | **OndeEstou**   
É uma| **ferramenta de centralização das aulas, seus locais e professores**   
Que | **Mostra onde serão dadas as aulas e em qual dia**   
Ao contrário| **Do moodle, que mostra somente as disciplinas e o professor, esquecendo de informar corretamente onde e quem é responsável**   
Nosso produto| **Mostra a localização, o horário e dias que as aulas serão dadas, além de informar qual o professor responsável pela mesma**   


## 5. Necessidades e Funcionalidades do Produto  

Nível de benefícios: Critico/Importante/Interessante

### 1. Visualizar informações de suas aulas  
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Visualizar sala 
       - Atores Envolvidos: Aluno   

### 2. Permitir atualização das informações de uma aula   
 - **Benefício**: Critico  
 - **Funcionalidades**:  
    1. Gerenciar Aula  
       - Atores Envolvidos: Professor, ADM  
    2. Solicitar Mudança de Sala  
       - Atores Envolvidos: ADM 

### 3. Poder gerenciar os professor
 - **Benefício**: Critico
    1. Gerenciar Professores:
       - Atores Envolvidos: ADM 

### 4. Poder gerenciar os alunos
 - **Benefício**: Critico
    1. Gerenciar Alunos:
       - Atores Envolvidos: ADM 

### 5. Permitir a visualização das alterações feitas nas trocas de sala de aula
 - **Benefício**: Interessante
    1. Gerar LOG:
       - Atores Envolvidos: Professor, ADM 

### 6. Alertar mudanças nas aulas
 - **Benefício**: Importante
    1. Notificar envolvidos:
       - Atores Envolvidos: Professor, ADM 

### 7. Permitir alterações de crendenciais (e-mail, senha)
 - **Benefício**: Interessante
    1. Gerenciar Credencial:
       - Atores Envolvidos: Professor, ADM, Aluno 

### 8. Delimitar as salas onde os professores farão suas aulas
 - **Benefício**: Importante
    1. Gerenciar Sala:
       - Atores Envolvidos: ADM

## 6. Proposta de Solução Tecnológica Escolhida  
_Fornece uma declaração de alto nível sobre as tecnologias envolvidas no projeto, incluindo Hardware, Software, Rede, etc._ 

Um sistema web que apresenta ao aluno suas aulas no dia e notifica caso tenha alguma alteração em como a aula será dada. Será desenvolvido em Java com o framework Spring. Para execução será necessário um servidor dedicado com 1GB de memória RAM, processador de 2GHz, ao menos 20GB de espaço interno, conexão com a internet e JRE 1.8.0 instalado.

## 7. Restrições  
_Relacionar os fatores que afetam a perfeita implementação das características propostas para o sistema, descrevendo premissas assumidas; restrições à modelagem, implantação e operacionalização do sistema; e dependências que estes fatores geram em relação ao desenvolvimento do aplicativo, explicitando os riscos e impactos envolvidos.   
Exemplos de Restrições:   
**Funcionais/Negócio** - O acesso as informações das disciplinas será restrito as quais o aluno estiver matriculado, o mesmo serve para o perfil de professor que irá acessar somente as disciplinas pelas quais é responsável.  
**Tecnológicas** - O sistema poderá ser acessado apenas por navegadores Mozilla Firefox 73 ou superior e Google Chrome 80 ou superior;  
**Operacionais** - O sistema ficará no servidor do IFRS - Campus Canoas para que todos os professores e alunos possam acessá-los. Somente o ADM poderá gerenciar o Aluno e o Professor. O professor será o único que poderá alterar informações sobre suas aulas, porém a delimitação de que sala ele dará aula é feita pelo ADM.


 



