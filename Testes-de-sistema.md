## Caso de Uso: E1 - Adicionar Aluno
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja cadastrando o aluno.

1. Preencher o campo "Registro CBJ": 1123
2. Preencher o campo "Nome": Lucas Lopes
3. Preencher o campo "CPF": 111.110.500-71
4. Preencher o campo "RG": 11.057.010-1
5. Preencher o campo "Órgão Emissor": SSP
6. Preencher o campo "E-mail": calebe@hotmail.com
7. Preencher o campo "Data de nascimento": Jul 23, 2001
8. Preencher o campo "Telefone 1": (11) 4002-8922
9. Preencher o campo "Telefone 2": (11) 4089-2222
10. Selecionar a opção "Confirmar cadastro"
11. Verificar se foi retornada a mensagem de confirmação de cadastro do aluno e se o seu número de filiado foi fornecido.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema esteja retornando um erro quando há campos vazios.

1. Não preencher nenhum campo.
2. Selecionar a opção "Confirmar cadastro".
3. Verificar se foi retornada uma mensagem informando que é necessário corrigir os dados.

**Resultados:** O teste foi concluído e não obteve êxito. O sistema não informou que os dados eram inválidos.

## Caso de Uso: E2 - Atualizar Aluno
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja atualizando o registro do aluno corretamente.

1. Preencher o campo "Registro FPIJ": 1
2. Selecionar a opção "Buscar".
3. Selecionar o aluno retornado.
4. Alterar o campo "Nome" para "Lucas Lopes".
5. Selecionar a opção "Atualizar".
6. Realizar a busca pelo aluno e confirmar se o novo nome aparece no sistema.
7. Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema não esteja atualizando o registro do aluno caso dados inválidos sejam inseridos.

1. Preencher o campo "Registro FPIJ": 1.
2. Selecionar a opção "Buscar".
3. Selecionar o aluno retornado.
4. Alterar todos os campos para vazio.
5. Selecionar a opção "Atualizar".
6. Realizar a busca pelo aluno e confirmar se a atualização aparece no sistema.
7. Verificar se foi retornada uma mensagem informando que os dados inseridos eram inválidos e a atualização não foi feita.

**Resultados:** O teste foi concluído e não obteve êxito.

## Caso de Uso: E4 - Buscar Aluno
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja retornando os alunos cadastrados.

1. Realizar inserções de alguns alunos no sistema.
2. Selecionar a opção "Buscar" sem quaisquer filtros.
3. Verificar se foi retornada uma lista informando todos os alunos.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema esteja retornando os alunos cadastrados utilizando o filtro de nome.

1. Preencher o campo "Nome" com o valor "Lucas".
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista com alunos de nome "Lucas".

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 03
**Objetivo:** Assegurar que o sistema esteja retornando os alunos cadastrados utilizando o filtro de Registro FPIJ.

1. Preencher o campo "Registro FPIJ" com o valor 1.
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista com um único aluno de registro FPIJ 1.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 04
**Objetivo:** Assegurar que o sistema esteja retornando uma lista de alunos vazia quando não há cadastros feitos.

1. Preencher o campo "Registro FPIJ" com o valor 10000.
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista vazia.

**Resultados:** O teste foi concluído e obteve êxito.

## Caso de Uso: E5 - Adicionar Professor
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja cadastrando o professor.

1. Confirmar que o professor não é aluno.
2. Preencher o campo "Registro CBJ": 1111.
3. Preencher o campo "Nome": Professor Girafales.
4. Preencher o campo "CPF": 111.110.500-71.
5. Preencher o campo "RG": 11.057.010-1.
6. Preencher o campo "Órgão Emissor": SSP.
7. Preencher o campo "E-mail": calebe@hotmail.com.
8. Preencher o campo "Data de nascimento": Jul 23, 2001.
9. Preencher o campo "Telefone 1": (11) 4002-8922.
10. Preencher o campo "Telefone 2": (11) 4089-2222.
11. Selecionar a opção "Confirmar cadastro".
12. Verificar se foi retornada a mensagem de confirmação de cadastro do professor e se o seu número de filiado foi fornecido.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema esteja retornando um erro quando há campos vazios.

1. Confirmar que o professor não é aluno.
2. Não preencher nenhum campo.
3. Selecionar a opção "Confirmar cadastro".
4. Verificar se foi retornada uma mensagem informando que é necessário corrigir os dados.

**Resultados:** O teste foi concluído e não obteve êxito. O sistema não informou que os dados eram inválidos.

### Cenário 03
**Objetivo:** Assegurar que o sistema não esteja cadastrando o professor que já foi aluno.

1. Confirmar que o professor é aluno.
2. Verificar se foi retornada a lista de cadastro de professores e seus números de filiado foram fornecidos.

**Resultados:** O teste foi concluído e obteve êxito.

## Caso de Uso: E6 - Atualizar Professor
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja atualizando o registro do professor corretamente.

1. Preencher o campo "Registro FPIJ" com o valor 8.
2. Selecionar a opção "Buscar".
3. Selecionar o professor retornado.
4. Alterar o campo "Nome" para "Professor Girafales".
5. Selecionar a opção "Atualizar".
6. Realizar a busca pelo professor e confirmar se o novo nome aparece no sistema.
7. Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

**Resultados:** O teste foi concluído e não obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema não esteja atualizando o registro do professor caso dados inválidos sejam inseridos.

1. Selecionar um professor da lista.
2. Alterar todos os campos para vazio.
3. Selecionar a opção "Atualizar".
4. Realizar a busca pelo professor e confirmar se a atualização aparece no sistema.
5. Verificar se foi retornada uma mensagem informando que os dados inseridos eram inválidos e a atualização não foi feita.

**Resultados:** O teste foi concluído e não obteve êxito.

## Caso de Uso: E8 - Buscar Professor
- Roteiro de Testes

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja retornando os professores cadastrados.

1. Realizar inserções de alguns professores no sistema.
2. Selecionar a opção "Buscar" sem quaisquer filtros.
3. Verificar se foi retornada uma lista informando todos os professores.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema esteja retornando os professores cadastrados utilizando o filtro de nome.

1. Preencher o campo "Nome" com o valor "Professor Girafales".
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista com professores de nome "Professor Girafales".

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 03
**Objetivo:** Assegurar que o sistema esteja retornando os professores cadastrados utilizando o filtro de Registro FPIJ.

1. Preencher o campo "Registro FPIJ" com o valor 8.
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista com um único professor de registro FPIJ 8.

**Resultados:** O teste foi concluído e não obteve êxito.

### Cenário 04
**Objetivo:** Assegurar que o sistema esteja retornando uma lista de professores vazia quando não há cadastros feitos.

1. Preencher o campo "Registro FPIJ" com o valor 10000.
2. Selecionar a opção "Buscar".
3. Verificar se foi retornada uma lista vazia.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 01
**Objetivo:** Assegurar que o sistema esteja cadastrando a entidade corretamente.

1. Confirmar que a entidade não é um aluno.
2. Preencher o campo "Entidade" com o valor "Calebe school".
3. Preencher o campo "CNPJ" com o valor "111.110.500-71".
4. Preencher o campo "Telefone 1" com o valor "(11) 4002-8922".
5. Preencher o campo "Telefone 2" com o valor "(11) 4089-2222".
6. Preencher o campo "Rua" com o valor "Calebe Street".
7. Preencher o campo "Número" com o valor 8.
8. Preencher o campo "Bairro" com o valor "Bairro".
9. Preencher o campo "Cidade" com o valor "SBC".
10. Preencher o campo "Estado" com o valor "SP".
11. Preencher o campo "CEP" com o valor "09841-100".
12. Selecionar a opção "Confirmar cadastro".
13. Verificar se foi retornada a mensagem de confirmação de cadastro da entidade.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema retorne um erro quando há campos vazios.

1. Não preencher nenhum campo.
2. Selecionar a opção "Confirmar cadastro".
3. Verificar se foi retornada uma mensagem informando que os dados precisam ser corrigidos.

**Resultados:** O teste foi concluído e não obteve êxito, o sistema não informou que os dados eram inválidos.

### Cenário 01
**Objetivo:** Assegurar que o sistema atualize o registro da entidade corretamente.

1. Preencher o campo "Nome" com "Calebe school".
2. Selecionar a opção de "Buscar".
3. Selecionar a entidade retornada.
4. Alterar o campo "Entidade" para "Calebe escolinha".
5. Selecionar a opção de "Atualizar".
6. Realizar a busca pela entidade e confirmar se o novo nome aparece no sistema.
7. Verificar se foi retornada uma mensagem informando que os dados foram atualizados.

**Resultados:** O teste foi concluído e não obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema não atualize o registro da entidade caso dados inválidos sejam inseridos.

1. Selecionar uma entidade da lista.
2. Alterar todos os campos para vazio.
3. Selecionar a opção de "Atualizar".
4. Realizar a busca pela entidade e confirmar se a atualização aparece no sistema.
5. Verificar se foi retornada uma mensagem informando que os dados inseridos eram inválidos e a atualização não foi feita.

**Resultados:** O teste foi concluído e não obteve êxito.

### Cenário 01
**Objetivo:** Assegurar que o sistema retorne as entidades cadastradas.

1. Realizar inserções de algumas entidades no sistema.
2. Selecionar a opção de "Buscar" sem quaisquer filtros.
3. Verificar se foi retornada uma lista informando todas as entidades.

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 02
**Objetivo:** Assegurar que o sistema retorne as entidades cadastradas utilizando o filtro de nome.

1. Preencher o campo "Nome" com o valor "Lucas Lopes".
2. Selecionar a opção de "Buscar".
3. Verificar se foi retornada uma lista com entidades de nome "Lucas Lopes".

**Resultados:** O teste foi concluído e obteve êxito.

### Cenário 01
**Objetivo:** Assegurar que o sistema emita o relatório de alunos.

1. Realizar inserções de alguns alunos no sistema.
2. Selecionar a opção de "Emitir Relatórios de Alunos".
3. Verificar se foi retornado um relatório de alunos.

**Resultados:** O teste foi concluído e não obteve êxito, pois o sistema não retornou nenhum relatório.

### Cenário 02
**Objetivo:** Assegurar que o sistema emita o relatório de professores.

1. Realizar inserções de alguns professores no sistema.
2. Selecionar a opção de "Emitir Relatórios de Professores".
3. Verificar se foi retornado um relatório de professores.

**Resultados:** O teste foi concluído e não obteve êxito, pois o sistema não retornou nenhum relatório.

### Cenário 03
**Objetivo:** Assegurar que o sistema emita o relatório de entidades.

1. Realizar inserções de algumas entidades no sistema.
2. Selecionar a opção de "Emitir Relatórios de Entidades".
3. Verificar se foi retornado um relatório de entidades.

**Resultados:** O teste foi concluído e não obteve êxito, pois o sistema não retornou nenhum relatório.

### Cenário 01
**Objetivo:** Assegurar que o sistema emita o relatório de aniversariantes.

1. Realizar inserções de alguns alunos no sistema.
2. Selecionar a opção de "Emitir Relatórios de Aniversariantes do Mês".
3. Verificar se foi retornado um relatório de aniversariantes.

**Resultados:** O teste foi concluído e não obteve êxito, pois o sistema não retornou nenhum relatório.

### IMAGENS DOS TESTES

![](https://media.discordapp.net/attachments/960968046934118450/1114030200825585704/WhatsApp_Image_2023-06-01_at_23.46.17.jpeg?width=564&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030204625616906/WhatsApp_Image_2023-06-01_at_23.45.58.jpeg?width=563&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030204956971028/WhatsApp_Image_2023-06-01_at_23.45.06.jpeg?width=564&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030205263151226/WhatsApp_Image_2023-06-01_at_23.43.59.jpeg?width=564&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030205527400478/WhatsApp_Image_2023-06-01_at_23.42.16.jpeg?width=562&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030205992960050/WhatsApp_Image_2023-06-01_at_23.33.40.jpeg?width=564&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030206328512682/WhatsApp_Image_2023-06-01_at_23.32.41.jpeg?width=562&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030206596943972/WhatsApp_Image_2023-06-01_at_23.31.35.jpeg?width=562&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030206852800512/WhatsApp_Image_2023-06-01_at_23.31.06.jpeg?width=565&height=422)
![](https://media.discordapp.net/attachments/960968046934118450/1114030207175757937/WhatsApp_Image_2023-06-01_at_23.27.39.jpeg?width=566&height=422)
