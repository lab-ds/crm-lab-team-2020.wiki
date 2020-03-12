# CdU001 - Gerenciar Aula


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|05/03/2020|1.0|Início da especificação|João e Leonardo Sousa|
|12/03/2020|2.0|Feitos fluxos alternativos| João e Leonardo Sousa|

<img src="http://yuml.me/ifdog/diagram/usecase/[Ator Primário]-(Caso de Uso)"/>

**Resumo**: resumo do caso de uso.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Professor  
 - *Secundário*: Aluno  

## Fluxo Principal de Eventos:
P1. Professor solicita acessar gerenciador de aulas.  
P2. Sistema apresenta as aulas já cadastradas e opção de criar ([A1](#a1)) nova aula . ([IV001](./prototipos#iv001), [RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001) )   
P3. Professor seleciona aula que deseja gerenciar.   
P4. Sistema apresenta detalhes da aula selecionada, disponibilizando as opções de edição ([A2](#a2)) e exclusão ([A3](#a3)).   
P5. Professor executa as ações desejadas.   
P6. Sistema salva as alterações feitas pelo Professor.   
P7. Sistema retorna para página inicial do gerenciador de aulas.   

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Criar Aula.  
A1.1. Professor solicita criar aula.  
A1.2. Sistema busca salas disponíveis ([E1](#e1)) e apresenta formulário de criação de aula.  
A1.3. Professor preenche os dados solicitados e solicita salvar dados inseridos.  
A1.4. Sistema salva os dados recebidos e confirma criação da aula.  
A1.5. Sistema notifica via email os alunos matriculados na matéria.  
A1.6. Sistema retorna para página inicial do gerenciador de aulas.   

<a name="a2"/>

### A2. Editar Aula.
A2.1. Professor solicita editar aula.  
A2.2. Sistema apresenta formulário de edição de aula com as salas disponíveis para possíveis trocas.  
A2.3. Professor preenche os dados solicitados e solicita salvar dados inseridos.  
A2.4. Sistema salva os dados recebidos e confirma edição da aula.  
A2.5. Sistema notifica via email os alunos matriculados na matéria.  
A2.6. Sistema retorna para página inicial do gerenciador de aulas.   

<a name="a3"/>

### A3. Excluir Aula.
A3.1. Professor solicita excluir aula.  
A3.2. Sistema solicita confirmação da exclusão da aula.  
A3.3. Professor confirma solicitação de exclusão.  
A3.4. Sistema exclui aula.  
A3.5. Sistema apresenta opção de notificar alunos envolvidos.  
A3.6. Professor seleciona opção desejada.  
A3.7. Sistema retorna para página inicial do gerenciador de aulas.   

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Não Há Salas Disponíveis.  
E1.1. Sistema não encontra salas disponíveis.  
E1.2. Sistema informa que não há salas disponíveis.  
E1.3. Sistema retorna para página inicial do gerenciador de aulas.   