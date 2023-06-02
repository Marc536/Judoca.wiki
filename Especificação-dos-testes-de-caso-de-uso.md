1. Especificação dos Testes de Caso de Uso
   Esta página irá especificar todos os testes de caso de uso que serão realizados no sistema.

2. Testes de Casos de Uso
   2.1. E1 - Adicionar Aluno
      2.1.1. Tabela de Cenários
      | Cenários   | Sequência de Fluxos                       |
      |------------|-------------------------------------------|
      | Cenário 01 | Fluxo principal                           |
      | Cenário 02 | Fluxo principal<br>Fluxo alternativo 6.a  |
      | Cenário 03 | Fluxo principal<br>Fluxo alternativo 6.b  |

      2.1.2. Tabela de Decisão
      Tabela de Decisão
      | Cenário      | 01                   | 02                                      | 03                                   |
      |--------------|----------------------|-----------------------------------------|--------------------------------------|
      | Dados do Aluno | Válidos           | Inválidos                            | Faltando                           |
      | Pós-condição | Cadastrado        | Erro: Dados inseridos são inválidos | Erro: faltando dados<br>Solicita preenchimento dos campos obrigatórios. |

      2.1.3. Roteiro de Teste
      2.1.3.1. Cenário 01
      - Garantir que o aluno não esteja cadastrado.
      - Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
      - Executar o teste com dados do aluno válidos:
        - Verificar se os campos estão vazios.
        - Inserir os dados.
        - Clicar no botão de "Confirmar cadastro".
        - Verificar se foi confirmada a filiação do Aluno e se foi fornecido o número de filiado.

      Valores
      | Nome       | CBJ  | CPF               | E-mail              | Data-nascimento | RG               | Orgão | Fone 1          | Fone 2        |
      |------------|------|-------------------|---------------------|-----------------|------------------|-------|-----------------|---------------|
      | Antonio    | 111  | 111.111.111-11    | toni@hotmail.com    | 01/01/91        | 22.111.111-6     | SSP   | (11)4002-8922   | 94002-4002    |

##### 2.1.3.2. Cenário 02
- Garantir que o aluno não esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- Executar o teste com dados do aluno inválidos:
  - Verificar se os campos estão vazios.
  - Inserir os dados.
  - Clicar no botão de "Confirmar cadastro".
  - Verificar se foi retornado um erro solicitando dados válidos.

Valores
| Nome   | CBJ  | CPF           | E-mail          | Data-nascimento | RG           | Orgão | Fone 1        | Fone 2      |
|--------|------|---------------|-----------------|-----------------|--------------|-------|---------------|-------------|
| NULO   | NULO | NULO          | NULO            | NULO            | NULO         | NULO  | NULO          | NULO        |

##### 2.1.3.3. Cenário 03
- Garantir que o aluno não esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- Executar o teste com dados obrigatórios do aluno incompletos:
  - Verificar se os campos estão vazios.
  - Inserir os dados.
  - Clicar no botão de "Confirmar cadastro".
  - Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

Valores
| Nome   | CBJ  | CPF           | E-mail          | Data-nascimento | RG           | Orgão | Fone 1        | Fone 2      |
|--------|------|---------------|-----------------|-----------------|--------------|-------|---------------|-------------|
| NULO   | NULO | NULO          | toni@hotmail.com | 01/01/91        | 22.111.111-6 | SSP   | (11)4002-8922 | 94002-4002  |

##### 2.2. E2 - Atualizar Aluno

##### 2.2.1. Tabela de Cenários

| Cenários  | Sequência de Fluxos     |
|-----------|-------------------------|
| Cenário 01 | Fluxo principal         |
| Cenário 02 | Fluxo principal         |
|             | Fluxo alternativo 3.a   |
| Cenário 03 | Fluxo principal         |
|             | Fluxo alternativo 6.a   |
| Cenário 04 | Fluxo principal         |
|             | Fluxo alternativo 6.b   |

##### 2.2.2. Tabela de Decisão

| Cenário | 01          | 02             | 03             | 04             |
|---------|-------------|----------------|----------------|----------------|
| N° de Registro do Aluno | Informado   | Não-informado | Qualquer       | Qualquer       |
| Dados do Aluno | Válido      | Válido         | Inválido       | Faltando       |
| Pós-condição | Atualizado  | O secretário busca pelo aluno em uma lista. | Atualizado. Erro: Dados inseridos são inválidos. Solicita correção. | Erro: faltando dados. Solicita preenchimento dos campos obrigatórios. |

##### 2.2.3. Roteiro de Teste

##### 2.2.3.1. Cenário 01
- Garantir que o aluno esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- Executar o teste com dados do aluno válidos e N° de registro informado:
  - Verificar se o campo de N° de registro está vazio.
  - Inserir o N° de registro.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está correto.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
  - Verificar se foi confirmada a atualização dos dados do Aluno.

##### 2.2.3.2. Cenário 02
- Garantir que o aluno esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- Executar o teste com dados do aluno válidos e N° de registro não informado:
  - Verificar se o campo de N° de registro está vazio.
  - Informar os dados conhecidos do aluno.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está na lista.
  - Clicar no aluno procurado.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
  - Verificar se foi confirmada a atualização dos dados do Aluno.

##### 2.2.3.3. Cenário 03
- Garantir que o aluno esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- a) Executar o teste com dados do aluno inválidos e N° de registro informado:
  - Verificar se o campo de N° de registro está vazio.
  - Inserir o N° de registro.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está correto.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
- b) Executar o teste com dados do aluno inválidos e N° de registro não informado:
  - Verificar se o campo de N° de registro está vazio.
  - Informar os dados conhecidos do aluno.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está na lista.
  - Clicar no aluno procurado.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
  - Verificar se foi retornado um erro solicitando dados válidos.

##### 2.2.3.4. Cenário 04
- Garantir que o aluno esteja cadastrado.
- Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
- a) Executar o teste com dados obrigatórios do aluno incompletos e N° de registro informado:
  - Verificar se o campo de N° de registro está vazio.
  - Inserir o N° de registro.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está correto.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
- b) Executar o teste com dados obrigatórios do aluno incompletos e N° de registro não informado:
  - Verificar se o campo de N° de registro está vazio.
  - Informar os dados conhecidos do aluno.
  - Clicar no botão de "Buscar".
  - Verificar se o aluno procurado está na lista.
  - Clicar no aluno procurado.
  - Atualizar o aluno com os novos dados do aluno.
  - Clicar em "Atualizar Dados".
  - Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.
## 2.3. E4 - Buscar Aluno

### 2.3.1. Tabela de Cenários
| Cenários | Sequência de Fluxos |
|----------|---------------------|
| Cenário 01 | Fluxo principal |
| Cenário 02 | Fluxo principal, Fluxo alternativo 4.a |

### 2.3.2. Tabela de Decisão
| Cenário | Dados informados | Pós-condição |
|---------|-----------------|--------------|
| Cenário 01 | Encontrados | Recebe uma lista de alunos. |
| Cenário 02 | Não encontrados | Erro: Não foi encontrado nenhum aluno. O sistema retorna à tela de busca de alunos. |

### 2.3.3. Roteiro de Teste
#### Cenário 01
1. Garantir que o aluno esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno válidos:
   - Verificar se os campos estão vazios.
   - Inserir os dados.
   - Clicar no botão de "Buscar".
   - Verificar se foi retornada a lista dos possíveis alunos.

#### Cenário 02
1. Garantir que o aluno não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno não cadastrado:
   - Verificar se os campos estão vazios.
   - Inserir os dados.
   - Clicar no botão de "Buscar".
   - Verificar se foi retornada uma mensagem de aluno não encontrado.
## 2.4. E5 - Adicionar Professor

### 2.4.1. Tabela de Cenários
| Cenários | Sequência de Fluxos |
|----------|---------------------|
| Cenário 01 | Fluxo principal |
| Cenário 02 | Fluxo principal, Fluxo alternativo 6.a |
| Cenário 03 | Fluxo principal, Fluxo alternativo 6.b |

### 2.4.2. Tabela de Decisão
| Cenário | Dados do Professor | Pós-condição |
|---------|-------------------|--------------|
| Cenário 01 | Válidos | Cadastrado |
| Cenário 02 | Inválidos | Erro: Dados inseridos são inválidos. Solicita correção. |
| Cenário 03 | Faltando | Erro: Faltando dados. Solicita preenchimento dos campos obrigatórios. |

## 2.4.3. Roteiro de Teste

### 2.4.3.1. Cenário 01
Garantir que o professor não esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
Executar o teste com dados do professor válidos:
- Verificar se os campos estão vazios
- Inserir os dados
- Clicar no botão de "Confirmar cadastro"
- Verificar se foi confirmado a filiação do professor e se foi fornecido o número de filiado.

Valores:
Nome   | CBJ | CPF             | E-mail             | Data-nascimento | RG            | Orgão | Fone 1        | Fone 2      
-------|-----|-----------------|--------------------|-----------------|---------------|-------|---------------|-------------
Antonio| 111 | 111.111.111-11 | toni@hotmail.com   | 01/01/91        | 22.111.111-6 | SSP   | (11)4002-8922 | 94002-4002

### 2.4.3.2. Cenário 02
Garantir que o professor não esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
Executar o teste com dados do professor inválidos:
- Verificar se os campos estão vazios
- Inserir os dados
- Clicar no botão de "Confirmar cadastro"
- Verificar se foi retornado um erro solicitando dados válidos.

Valores:
Nome | CBJ | CPF | E-mail | Data-nascimento | RG | Orgão | Fone 1 | Fone 2
-----|-----|-----|--------|-----------------|----|-------|--------|--------
NULO | NULO| NULO| NULO   | NULO            | NULO| NULO  | NULO   | NULO

### 2.4.3.3. Cenário 03
Garantir que o professor não esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
Executar o teste com dados obrigatórios do professor incompletos:
- Verificar se os campos estão vazios
- Inserir os dados
- Clicar no botão de "Confirmar cadastro"
- Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

Valores:
Nome | CBJ | CPF | E-mail             | Data-nascimento | RG            | Orgão | Fone 1        | Fone 2      
-----|-----|-----|--------------------|-----------------|---------------|-------|---------------|-------------
NULO | NULO| NULO| toni@hotmail.com   | 01/01/91        | 22.111.111-6 | SSP   | (11)4002-8922 | 94002-4002

## 2.5. E6 - Atualizar Professor

### 2.5.1. Tabela de Cenários

Cenários  | Sequência de Fluxos
----------|-------------------
Cenário 01| Fluxo principal	
Cenário 02| Fluxo principal - Fluxo alternativo 3.a
Cenário 03| Fluxo principal - Fluxo alternativo 6.a
Cenário 04| Fluxo principal - Fluxo alternativo 6.b

### 2.5.2. Tabela de Decisão

Cenário | 01      | 02             | 03             | 04
--------|----------|----------------|----------------|----------------
N° de Registro do Professor| Informado | Não-informado | Qualquer       | Qualquer
Dados do Professor         | Válido    | Válido        | Inválido       | Faltando
Pós-condição               | Atualizado| O secretário busca pelo professor em uma lista. | Atualizado | Erro: Dados inseridos são inválidos Solicita correção. | Erro: faltando dados Solicita preenchimento dos campos obrigatórios.

### 2.5.3. Roteiro de Teste

#### 2.5.3.1. Cenário 01
Garantir que o professor esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
Executar o teste com dados do professor válidos e N° de registro informado:
- Verificar se o campo de N° de registro está vazio
- Inserir o N° de registro
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está correto
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
- Verificar se foi confirmada a atualização dos dados do Professor.

#### 2.5.3.2. Cenário 02
Garantir que o professor esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
Executar o teste com dados do professor válidos e N° de registro não informado:
- Verificar se o campo de N° de registro está vazio
- Informar os dados conhecidos do professor
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está na lista
- Clicar no professor procurado
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
- Verificar se foi confirmada a atualização dos dados do Professor.

#### 2.5.3.3. Cenário 03
Garantir que o professor esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
a) Executar o teste com dados do professor inválidos e N° de registro informado:
- Verificar se o campo de N° de registro está vazio
- Inserir o N° de registro
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está correto
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
b) Executar o teste com dados do professor inválidos e N° de registro não informado:
- Verificar se o campo de N° de registro está vazio
- Informar os dados conhecidos do professor
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está na lista
- Clicar no professor procurado
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
- Verificar se foi retornado um erro solicitando dados válidos.

#### 2.5.3.4. Cenário 04
Garantir que o professor esteja cadastrado.
Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
a) Executar o teste com dados obrigatórios do professor incompletos e N° de registro informado:
- Verificar se o campo de N° de registro está vazio
- Inserir o N° de registro
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está correto
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
b) Executar o teste com dados obrigatórios do professor incompletos e N° de registro não informado:
- Verificar se o campo de N° de registro está vazio
- Informar os dados conhecidos do aluno
- Clicar no botão de "Buscar"
- Verificar se o professor procurado está na lista
- Clicar no professor procurado
- Atualizar o professor com os novos dados do professor
- Clicar em "Atualizar Dados"
- Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

## 2.6. E8 - Buscar Professor

### 2.6.1. Tabela de Cenários

| Cenários   | Sequência de Fluxos      |
|------------|--------------------------|
| Cenário 01 | Fluxo principal          |
| Cenário 02 | Fluxo principal, Fluxo alternativo 4.a |

### 2.6.2. Tabela de Decisão

| Cenário   | 01                | 02                                      |
|-----------|-------------------|-----------------------------------------|
| Dados informados  | Encontrados | Não encontrados                      |
| Pós-condição  | Recebe uma lista de professores | Erro: Não foi encontrado nenhum aluno |
| O sistema retorna à tela de busca de professor. |                                       |

### 2.6.3. Roteiro de Teste

#### 2.6.3.1. Cenário 01

1. Garantir que o professor esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor válidos:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Buscar"
4. Verificar se foi retornado a lista dos possíveis professores.

#### 2.6.3.2. Cenário 02

1. Garantir que o professor não esteja cadastrado.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do professor não cadastrado:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Buscar"
4. Verificar se foi retornado uma mensagem de professor não encontrado.

## 2.7. E9 - Adicionar Entidade

### 2.7.1. Tabela de Cenários

| Cenários   | Sequência de Fluxos              |
|------------|----------------------------------|
| Cenário 01 | Fluxo principal                  |
| Cenário 02 | Fluxo principal, Fluxo alternativo 5.a |
| Cenário 03 | Fluxo principal, Fluxo alternativo 5.b |

### 2.7.2. Tabela de Decisão

| Cenário   | 01        | 02                                 | 03                           |
|-----------|-----------|------------------------------------|------------------------------|
| Dados da Entidade | Válidos | Inválidos                           | Faltando                    |
| Pós-condição | Cadastrado | Erro: Dados inseridos são inválidos | Erro: faltando dados        |
| O sistema solicita correção. |         |                                    | O sistema solicita preenchimento dos campos obrigatórios. |

### 2.7.3. Roteiro de Teste

#### 2.7.3.1. Cenário 01

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Confirmar cadastro"
4. Verificar se foi confirmado o cadastro da Entidade.
   - Valores:
     - Nome: Calebe School
     - CNPJ: 11.111.111/0001
     - Fone 1: (11)4002-8922
     - Fone 2: (22)4002-8922
     - Endereço: Rua Calebe o Dono, 910, Centro, SP

#### 2.7.3.2. Cenário 02

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade inválidos:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando dados válidos.
   - Valores:
     - Nome: Calebe Escolas
     - CNPJ: NULO
     - Fone 1: NULO
     - Fone 2: NULO
     - Endereço: NULO

#### 2.7.3.3. Cenário 03

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados obrigatórios da entidade incompletos:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Confirmar cadastro"
4. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

## 2.8. E10 - Atualizar Entidade

### 2.8.1. Tabela de Cenários

| Cenários   | Sequência de Fluxos              |
|------------|----------------------------------|
| Cenário 01 | Fluxo principal                  |
| Cenário 02 | Fluxo principal, Fluxo alternativo 4.a |

### 2.8.2. Tabela de Decisão

| Cenário   | 01        | 02                                 | 03                           | 04                           |
|-----------|-----------|------------------------------------|------------------------------|------------------------------|
| N° de Registro da Entidade | Informado | Não-informado                      | Qualquer                     | Qualquer                     |
| Dados da Entidade   | Válido    | Válido                             | Inválido                     | Faltando                     |
| Pós-condição | Atualizada | O secretário busca pela entidade em uma lista. | Atualizada. | Erro: Dados inseridos são inválidos |
| O sistema solicita correção. |         |                                    | O sistema solicita correção. | O sistema solicita preenchimento dos campos obrigatórios. |

### 2.8.3. Roteiro de Teste

#### 2.8.3.1. Cenário 01

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos e N° de registro informado:
   - Verificar se o campo de N° de registro está vazio
   - Inserir o N° de registro
   - Clicar no botão de "Buscar"
4. Verificar se a entidade procurada está correta
5. Atualizar a entidade com os novos dados da entidade
6. Clicar em "Atualizar Dados"
7. Verificar se foi confirmada a atualização dos dados da Entidade.

#### 2.8.3.2. Cenário 02

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos e N° de registro não informado:
   - Verificar se o campo de N° de registro está vazio
   - Informar os dados conhecidos da entidade
   - Clicar no botão de "Buscar"
4. Verificar se a entidade procurada está na lista
5. Clicar na entidade procurada
6. Atualizar a entidade com os novos dados da entidade
7. Clicar em "Atualizar Dados"
8. Verificar se foi confirmada a atualização dos dados da Entidade.

#### 2.8.3.3. Cenário 03

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
   a) Executar o teste com dados da entidade inválidos e N° de registro informado:
      - Verificar se o campo de N° de registro está vazio
      - Inserir o N° de registro
      - Clicar no botão de "Buscar"
   b) Executar o teste com dados da entidade inválidos e N° de registro não informado:
      - Verificar se o campo de N° de registro está vazio
      - Informar os dados conhecidos da entidade
      - Clicar no botão de "Buscar"
4. Verificar se a entidade procurada está correta
5. Atualizar a entidade com os novos dados da entidade
6. Clicar em "Atualizar Dados"
7. Verificar se foi retornado um erro solicitando dados válidos.

#### 2.8.3.4. Cenário 04

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
   a) Executar o teste com dados obrigatórios da entidade incompletos e N° de registro informado:
      - Verificar se o campo de N° de registro está vazio
      - Inserir o N° de registro
      - Clicar no botão de "Buscar"
   b) Executar o teste com dados obrigatórios da entidade incompletos e N° de registro não informado:
      - Verificar se o campo de N° de registro está vazio
      - Informar os dados conhecidos da entidade
      - Clicar no botão de "Buscar"
4. Verificar se a entidade procurada está correta
5. Atualizar a entidade com os novos dados da entidade
6. Clicar em "Atualizar Dados"
7. Verificar se foi retornado um erro solicitando preenchimento de todos os dados obrigatórios.

## 2.9. E12 - Buscar Entidade

### 2.9.1. Tabela de Cenários

| Cenários   | Sequência de Fluxos              |
|------------|----------------------------------|
| Cenário 01 | Fluxo principal                  |
| Cenário 02 | Fluxo principal, Fluxo alternativo 3.a |
| Cenário 03 | Fluxo principal, Fluxo alternativo 6.a |
| Cenário 04 | Fluxo principal, Fluxo alternativo 6.b |

### 2.9.2. Tabela de Decisão

| Cenário   | 01        | 02                                 |
|-----------|-----------|------------------------------------|
| Dados informados   | Encontrados    | Não encontrados |
| Pós-condição | Recebe uma lista de entidades. | Erro: Não foi encontrada nenhuma entidade |
| O sistema retorna à tela de busca de entidades. |         |                                    |

### 2.9.3. Roteiro de Teste

#### 2.9.3.1. Cenário 01

1. Garantir que a entidade esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade válidos:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Buscar"
4. Verificar se foi retornado a lista das possíveis entidades.

#### 2.9.3.2. Cenário 02

1. Garantir que a entidade não esteja cadastrada.
2. Utilizando o sistema de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados da entidade não cadastrada:
   - Verificar se os campos estão vazios
   - Inserir os dados
   - Clicar no botão de "Buscar"
4. Verificar se foi retornado uma mensagem de entidade não encontrada.