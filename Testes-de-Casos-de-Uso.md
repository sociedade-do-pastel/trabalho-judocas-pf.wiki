## Adicionar Aluno

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 6.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 6.b  |

- #### Tabela de Decisões

|Id Cenário          | 1                             | 2                         | 3                                 |
|--------------------|-------------------------------|---------------------------|-----------------------------------|
| Registro CBJ       | Vale                          | Vale                      | Vale                              |
| Dados do Aluno     | Vale                          | Não vale                  | Vazio                             |
| Endereço           | Vale                          | Vale                      | Vale                              |
| Professor          | Vale                          | Vale                      | Vale                              |
| Entidade           | Vale                          | Vale                      | Vale                              |
| Cor Faixa          | Vale                          | Vale                      | Vale                              |
| Ação de Cadastrar  | Sim                           | Sim                       | Sim                               |
| Pós Condição       | Aluno Cadastrado              | Aluno Não Cadastrado      | Aluno Não Cadastrado              |
| Resultados Obtidos | Aluno Cadastrado              | Aluno Cadastrado          | Aluno Cadastrado                  |
| Observações        | Todos dados válidos inseridos | Dados inválidos inseridos | Dados obrigatórios não fornecidos |


- #### Roteiros

| Roteiro Cenário 1                                                        |
|--------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                         |
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                   |
| 3.Após abrir a aba "Cadastrar Aluno":                                    |
| - Digite o nome do aluno = João                                          |
| - Digite o Registro CBJ = 1234                                           |
| - Digite o CPF = 12345678910                                             |
| - Digite o E-mail = joaoteste@gmail.com                                  |
| - Escolha a Data de Nascimento  = 19/02/1999                             |
| - Digite o número do RG = 123456789                                      |
| - Digite o Órgão Expeditor do RG = SSP                                   | 
| - Digite o Telefone 1 = 11912345678                                      | 
| - Digite o Telefone 2 = 11912345678                                      |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco              |
| - Digite o bairro = Assunção                                             |
| - Digite o número = 200                                                  |
| - Digite a Cidade = São Bernardo                                         |
| - Digite o Estado = São Paulo                                            |
| - Digite o CEP = 01234-567                                               |
| - Selecione o Professor = Calebe                                         |
| - Selecione a Entidade = Universidade                                    |
| 4.Selecione a aba "Faixas".                                              |
| 5.Após mostrada a aba "Faixas":                                          |
| - Selecione a cor = Branco                                               |
| - Selecione a Data de Entrega = 10/10/2020                               |
| - Clique no botão "Adicionar"                                            |
| - Verifique se a faixa foi adicionada.                                   |
| 6. Selecione a aba "observações"                                         |
| - Digite as observações = Aluno empenhado                                |
| 7.Clique no botão "Cadastrar"                                            |
| - Verifique se a mensagem "Aluno Cadastrado com sucesso!" foi mostrada.  |
| - Verifique se a aba "Cadastrar Aluno" foi fechada                       |
| - Verifique se o aluno foi cadastrado com sucesso.                       |
| - Verifique se o sistema forneceu o número de filiação do aluno          |


| Roteiro Cenário 2                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                          |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Digite o nome do aluno inválido = 123456                                      |
| - Digite o Registro CBJ inválido = Teste                                        |
| - Digite o CPF inválido = abcdefghij                                            |
| - Digite o E-mail = joaoteste@gmail.com                                         |
| - Escolha a Data de Nascimento  = 19/02/1999                                    |
| - Digite o número do RG = 123456789                                             |
| - Digite o Órgão Expeditor do RG = SSP                                          |
| - Digite o Telefone 1 = 11912345678                                             |
| - Digite o Telefone 2 = 11912345678                                             |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco                     |
| - Digite o bairro = Assunção                                                    |
| - Digite o número = 200                                                         |
| - Digite a Cidade = São Bernardo                                                |
| - Digite o Estado = São Paulo                                                   |
| - Digite o CEP = 01234-567                                                      |
| - Selecione o Professor = Calebe                                                |
| - Selecione a Entidade = Universidade                                           |
| 4.Selecione a aba "Faixas".                                                     |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecione a cor = Branco                                                      |
| - Selecione a Data de Entrega = 10/10/2020                                      |
| - Clique no botão "Adicionar"                                                   |
| - Verifique se a faixa foi adicionada.                                          |
| 6. Selecione a aba "observações"                                                |
| - Digite as observações = Aluno empenhado                                       |
| 7.Clique no botão "Cadastrar"                                                   |
| - Verifique se a mensagem "Ocorreu um erro ao cadastrar o aluno" foi mostrada.  |
| - Verifique se a aba "Cadastrar Aluno" foi fechada                              |
| - Verifique se o aluno realmente não foi cadastrado.                            |

| Roteiro Cenário 3                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                          |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Não Digite o nome do aluno=                                                   |
| - Não Digite o Registro CBJ=                                                    |
| - Não Digite o CPF =                                                            |
| - Digite o E-mail = joaoteste@gmail.com                                         |
| - Escolha a Data de Nascimento  = 19/02/1999                                    |
| - Digite o número do RG = 123456789                                             |
| - Digite o Órgão Expeditor do RG = SSP                                          |
| - Digite o Telefone 1 = 11912345678                                             |
| - Digite o Telefone 2 = 11912345678                                             |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco                     |
| - Digite o bairro = Assunção                                                    |
| - Digite o número = 200                                                         |
| - Digite a Cidade = São Bernardo                                                |
| - Digite o Estado = São Paulo                                                   |
| - Digite o CEP = 01234-567                                                      |
| - Selecione o Professor = Calebe                                                |
| - Selecione a Entidade = Universidade                                           |
| 4.Selecione a aba "Faixas".                                                     |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecione a cor = Branco                                                      |
| - Selecione a Data de Entrega = 10/10/2020                                      |
| - Clique no botão "Adicionar"                                                   |
| - Verifique se a faixa foi adicionada.                                          |
| 6. Selecione a aba "observações"                                                |
| - Digite as observações = Aluno empenhado                                       |
| 7.Clicar no botão "Cadastrar"                                                   |
| - Verifique se a mensagem "Ocorreu um erro ao cadastrar o aluno" foi mostrada.  |
| - Verifique se a aba "Cadastrar Aluno" foi fechada                              |
| - Verifique se o aluno realmente não foi cadastrado.                            |


 

## Buscar Aluno

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                       |
|-----------|------------------|-----------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 4.a |


- #### Tabela de Decisões

| Id Cenário         | 1                | 2                     |
|--------------------|------------------|-----------------------|
| Registro FPIJ      | vale             | Não vale              |
| Nome               | vale             | Não vale              |
| Ação de Buscar     | Sim              | Sim                   |
| Pós Condição       | Aluno encontrado | Aluno não encontrado  |
| Resultados Obtidos | Aluno encontrado | Aluno não encontrado  |


- #### Roteiros

| Roteiro Cenário 1                                                         |
|---------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                          |
| 2.Assegure que já tenha aluno cadastrado no Sistema                       |
| 3.Selecione a opção "Buscar Aluno" no Menu Superior                       |
| 4.Após abrir a aba "Buscar Aluno":                                        |
| - Digite o Registro FPIJ já cadastrado = 10                               |
| - Digite o nome do Aluno já cadastrado = Felipe                           |
| 5.Clique no botão "Buscar"                                                |
| - Verifique se as informações do aluno em questão foram exibidas na tela. |


| Roteiro Cenário 2                                        |
|----------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema         |
| 2.Assegure que já tenha aluno cadastrado no Sistema      |
| 3.Selecione a opção "Buscar Aluno" no Menu Superior      |
| 4.Após abrir a aba "Buscar Aluno":                       |
| - Digite o Registro FPIJ não cadastrado = abc            |
| - Digite o nome do Aluno não cadastrado = 123456         |
| 5.Clique no botão "Buscar"                               |
| - Verifique se realmente nenhum aluno é exibido na tela. |



## Atualizar Aluno

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 3.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 8.a  |
| Cenário 4 | fluxo principal  | fluxo alternativo 8.b  |

- #### Tabela de Decisões

| Id Cenário         | 1                             | 2                                        | 3                    | 4                     |
|--------------------|-------------------------------|------------------------------------------|----------------------|-----------------------|
| Registro FPIJ      | Vale                          | Vazio                                    | Vale                 | Vale                  |
| Nome do Aluno      | Vale                          | Vale                                     | Vale                 | Vale                  |
| Ação de Buscar     | Sim                           | Sim                                      | Sim                  | Sim                   |
| Pós Condição       | Aluno encontrado              | Possíveis Alunos encontrados             | Aluno encontrado     | Aluno encontrado      |
| Aluno Selecionado  | Sim                           | Sim                                      | Sim                  | Sim                   |
| Registro CBJ       | Vale                          | Vale                                     | Vale                 | Vale                  |
| Dados do Aluno     | Vale                          | Vale                                     | Não vale             | Vazio                 |
| Endereço           | Vale                          | Vale                                     | Vale                 | Vale                  |
| Professor          | Vale                          | Vale                                     | Vale                 | Vale                  |
| Entidade           | Vale                          | Vale                                     | Vale                 | Vale                  |
| Cor Faixa          | Vale                          | Vale                                     | Vale                 | Vale                  |
| Ação de Atualizar  | Sim                           | Sim                                      | Sim                  | Sim                   |
| Pós Condição       | Aluno Atualizado              | Aluno Atualizado                         | Aluno Não Atualizado | Aluno Não Atualizado  |
| Resultados Obtidos | Aluno Atualizado              | Aluno Atualizado                         | Aluno Atualizado     | Aluno Atualizado      |
| Observações        | Todos dados válidos inseridos | "Não sabe o número de registro do aluno  |                      |                       |


- #### Roteiros

| Roteiro Cenário 1                                                                    |
|--------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                     |
| 2.Assegure que já tenha aluno cadastrado no Sistema                                  |
| 3.Selecione a opção "Atualizar Aluno" no Menu Superior                               |
| - Verifique se foi exibido a tela "Buscar Aluno"                                     |
| 4.Após abrir a aba "Buscar Aluno":                                                   |
| - Digite o Registro FPIJ do aluno = 10                                               |
| - Digite o nome do Aluno = Pedro                                                     |
| 5.Clique no botão "Buscar"                                                           |
| - Verifique se foi exibido na tela o aluno pesquisado                                |
| 6. Selecione o aluno que deseja atualizar                                            |
| - Verifique se foi aberta a aba "Atualizar Aluno" com os dados do aluno selecionado  |
| 7.Após abrir a aba "Atualizar Aluno":                                                |
| - Digite o nome do aluno = João                                                      |
| - Digite o Registro CBJ = 1234                                                       |
| - Digite o CPF = 12345678910                                                         |
| - Digite o E-mail = joaoteste@gmail.com                                              |
| - Escolha a Data de Nascimento  = 19/02/1999                                         |
| - Digite o número do RG = 123456789                                                  |
| - Digite o Órgão Expeditor do RG = SSP                                               |
| - Digite o Telefone 1 = 11912345678                                                  |
| 8.Clique no botão "Atualizar"                                                        |
| - Verifique se a mensagem "Aluno atualizado com sucesso!" foi mostrada.              |
| - Verifique se a aba "Atualizar Aluno" foi fechada                                   |
| - Verifique se o aluno foi realmente atualizado.                                     |


| Roteiro Cenário 2                                                                    |
|--------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                     |
| 2.Assegure que já tenha aluno cadastrado no Sistema                                  |
| 3.Selecione a opção "Atualizar Aluno" no Menu Superior                               |
| - Verifique se foi exibido a tela "Buscar Aluno"                                     |
| 4.Após abrir a aba "Buscar Aluno":                                                   |
| - Não preencha o Registro FPIJ do aluno                                              |
| - Digite o nome do Aluno = Pedro                                                     |
| 5.Clique no botão "Buscar"                                                           |
| - Verifique se foi exibido na tela os possíveis alunos encontrados.                  |
| 6. Selecione o aluno que deseja atualizar                                            |
| - Verifique se foi aberta a aba "Atualizar Aluno" com os dados do aluno selecionado  |
| 7.Após abrir a aba "Atualizar Aluno":                                                |
| - Digite o nome do aluno = João                                                      |
| - Digite o Registro CBJ = 1234                                                       |
| - Digite o CPF = 12345678910                                                         |
| - Digite o E-mail = joaoteste@gmail.com                                              |
| - Escolha a Data de Nascimento  = 19/02/1999                                         |
| - Digite o número do RG = 123456789                                                  |
| - Digite o Órgão Expeditor do RG = SSP                                               |
| - Digite o Telefone 1 = 11912345678                                                  |
| 8.Clique no botão "Atualizar"                                                        |
| - Verifique se a mensagem "Aluno atualizado com sucesso!" foi mostrada.              |
| - Verifique se a aba "Atualizar Aluno" foi fechada                                   |
| - Verifique se o aluno foi realmente atualizado.                                     |


| Roteiro Cenário 3                                                                    |
|--------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                     |
| 2.Assegure que já tenha aluno cadastrado no Sistema                                  |
| 3.Selecione a opção "Atualizar Aluno" no Menu Superior                               |
| - Verifique se foi exibido a tela "Buscar Aluno"                                     |
| 4.Após abrir a aba "Buscar Aluno":                                                   |
| - Digite o Registro FPIJ do aluno = 10                                               |
| - Digite o nome do Aluno = Pedro                                                     |
| 5.Clique no botão "Buscar"                                                           |
| - Verifique se foi exibido na tela o aluno pesquisado                                |
| 6. Selecione o aluno que deseja atualizar                                            |
| - Verifique se foi aberta a aba "Atualizar Aluno" com os dados do aluno selecionado  |
| 7.Após abrir a aba "Atualizar Aluno":                                                |
| - Digite o nome do aluno não válido = 50106070                                       |
| - Digite o Registro CBJ não válido = ahahah                                          |
| - Digite o CPF não válido = abcdefghijk                                              |
| - Digite o E-mail = joaoteste@gmail.com                                              |
| - Escolha a Data de Nascimento  = 19/02/1999                                         |
| - Digite o número do RG = 123456789                                                  |
| - Digite o Órgão Expeditor do RG = SSP                                               |
| - Digite o Telefone 1 = 11912345678                                                  |
| 8.Clique no botão "Atualizar"                                                        |
| - Verifique se a mensagem "Ocorreu um erro ao atualizar o aluno" foi mostrada.       |
| - Verifique se a aba "Atualizar Aluno" foi fechada                                   |
| - Verifique se o aluno foi realmente não foi atualizado.                             |


| Roteiro Cenário 4                                                                    |
|--------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                     |
| 2.Assegure que já tenha aluno cadastrado no Sistema                                  |
| 3.Selecione a opção "Atualizar Aluno" no Menu Superior                               |
| - Verifique se foi exibido a tela "Buscar Aluno"                                     |
| 4.Após abrir a aba "Buscar Aluno":                                                   |
| - Digite o Registro FPIJ do aluno = 10                                               |
| - Digite o nome do Aluno = Pedro                                                     |
| 5.Clique no botão "Buscar"                                                           |
| - Verifique se foi exibido na tela o aluno pesquisado                                |
| 6. Selecione o aluno que deseja atualizar                                            |
| - Verifique se foi aberta a aba "Atualizar Aluno" com os dados do aluno selecionado  |
| 7.Após abrir a aba "Atualizar Aluno":                                                |
| - Deixe o nome do aluno vazio                                                        |
| - Deixe o Registro CBJ vazio                                                         |
| - Deixe o CPF vazio                                                                  |
| - Digite o E-mail = joaoteste@gmail.com                                              |
| - Escolha a Data de Nascimento  = 19/02/1999                                         |
| - Digite o número do RG = 123456789                                                  |
| - Digite o Órgão Expeditor do RG = SSP                                               |
| - Digite o Telefone 1 = 11912345678                                                  |
| 8.Clique no botão "Atualizar"                                                        |
| - Verifique se a mensagem "Ocorreu um erro ao atualizar o aluno" foi mostrada.       |
| - Verifique se a aba "Atualizar Aluno" foi fechada                                   |
| - Verifique se o aluno foi realmente não foi atualizado.                             |

## Adicionar Professor

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 4.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 7.a  |
| Cenário 4 | fluxo principal  | fluxo alternativo 7.b  |


- #### Tabela de Decisões

| Id Cenário          | 1                                  | 2                                 | 3                                  | 4                                   |
|---------------------|------------------------------------|-----------------------------------|------------------------------------|-------------------------------------|
| Registro como Aluno | Não                                | Sim                               | Não                                | Não                                 |
| Registro FPIJ       | N/A                                | Não Vale                          | N/A                                | N/A                                 |
| Nome do Professor   | N/A                                | Não Vale                          | N/A                                | N/A                                 |
| Ação de Buscar      | N/A                                | Sim                               | N/A                                | N/A                                 |
| Pós Condição        | Vai direto para a tela de cadastro | Professor não Encontrado          | Vai direto para a tela de cadastro | Vai direto para a tela de cadastro  |
| Registro CBJ        | Vale                               | N/A                               | Vale                               | Vale                                |
| Dados do Professor  | Vale                               | N/A                               | Não vale                           | Vazio                               |
| Endereço            | Vale                               | N/A                               | Vale                               | Vazio                               |
| Entidade            | Vale                               | N/A                               | Vale                               | Vale                                |
| Cor Faixa           | Vale                               | N/A                               | Vale                               | Vale                                |
| Ação de Cadastrar   | Cadastrar                          | N/A                               | Cadastrar                          | Cadastrar                           |
| Pós Condição        | Professor Cadastrado               | Professor Não Cadastrado          | Professor Não Cadastrado           | Professor Não Cadastrado            |
| Resultados Obtidos  | Professor Cadastrado               | Professor Não Cadastrado          | Professor Cadastrado               | Professor Cadastrado                |
| Observações         | Dados Válidos inseridos            | Professor não encontrado na busca | Dados inválidos inseridos          | Dados obrigatórios não fornecidos   |


- #### Roteiros

| Roteiro Cenário 1                                                              |
|--------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                               |
| 2.Selecione a opção "Cadastrar Professor" no Menu Superior                     |
| 3.Após abrir a tela de confirmação "O professor já tem cadastro como Aluno?":  |
| - Selecione a opção "Não"                                                      |
| - Verifique se a tela de confirmação foi fechada                               |
| - Verifique se a aba "Cadastrar Professor" foi aberta                          |
| 4. Após abrir a aba "Cadastrar Professor"                                      |
| - Digite o nome do professor = João                                            |
| - Digite o Registro CBJ = 1234                                                 |
| - Digite o CPF = 12345678910                                                   |
| - Digite o E-mail = joaoteste@gmail.com                                        |
| - Escolha a Data de Nascimento  = 19/02/1999                                   |
| - Digite o número do RG = 123456789                                            |
| - Digite o Órgão Expeditor do RG = SSP                                         |
| - Digite o Telefone 1 = 11912345678                                            |
| - Digite o Telefone 2 = 11912345678                                            |
| - Digite a rua = Rua da FEI                                                    |
| - Digite o bairro = FEI                                                        |
| - Digite o número = 200                                                        |
| - Digite a Cidade = São Bernardo                                               |
| - Digite o Estado = São Paulo                                                  |
| - Digite o CEP = 01234-567                                                     |
| - Selecione a Entidade = Universidade                                          |
| 4.Selecione a aba "Faixas".                                                    |
| 5.Após mostrada a aba "Faixas":                                                |
| - Selecione a cor = Preta                                                      |
| - Selecione a Data de Entrega = 10/10/2000                                     |
| - Clique no botão "Adicionar"                                                  |
| - Verifique se a faixa foi adicionada.                                         |
| 6. Selecione a aba "observações"                                               |
| - Digite as observações = Professor com experiência                            |
| 7.Clique no botão "Cadastrar"                                                  |
| - Verifique se a mensagem "Professor Cadastrado com sucesso!" foi mostrada.    |
| - Verifique se a aba "Cadastrar Professor" foi fechada                         |
| - Verifique se o professor foi cadastrado com sucesso.                         |
| - Verifique se o sistema informa o número de filiado do professor              |


| Roteiro Cenário 2                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecione a opção "Cadastrar Professor" no Menu Superior                      |
| 3.Após abrir a tela de confirmação "O professor já tem cadastro como Aluno?":   |
| - Selecione a opção "Sim"                                                       |
| 4.Após abrir a tela "Buscar professor":                                         |
| - Digite o Registro FPIJ = 123                                                  |
| - Digite o nome  = João                                                         |
| - Verifique se não foi exibido nenhum professor na tela, pois não o encontrou.  |
| 5.Feche a tela "Busca professor"                                                |


| Roteiro Cenário 3                                                                   |
|-------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                    |
| 2.Selecione a opção "Cadastrar Professor" no Menu Superior                          |
| 3.Após abrir a tela de confirmação "O professor já tem cadastro como Aluno?":       |
| - Selecione a opção "Não"                                                           |
| - Verifique se a tela de confirmação foi fechada                                    |
| - Verifique se a aba "Cadastrar Professor" foi aberta                               |
| 4. Após abrir a aba "Cadastrar Professor"                                           |
| - Digite o nome do professor inválido = 6564666                                     |
| - Digite o Registro CBJ inválido = testando                                         |
| - Digite o CPF inválido = loremipson                                                |
| - Digite o E-mail = joaoteste@gmail.com                                             |
| - Escolha a Data de Nascimento  = 19/02/1999                                        |
| - Digite o número do RG = 123456789                                                 |
| - Digite o Órgão Expeditor do RG = SSP                                              |
| - Digite o Telefone 1 = 11912345678                                                 |
| - Digite o Telefone 2 = 11912345678                                                 |
| - Digite a rua = Rua da FEI                                                         |
| - Digite o bairro = FEI                                                             |
| - Digite o número = 200                                                             |
| - Digite a Cidade = São Bernardo                                                    |
| - Digite o Estado = São Paulo                                                       |
| - Digite o CEP = 01234-567                                                          |
| - Selecione a Entidade = Universidade                                               |
| 4.Selecione a aba "Faixas".                                                         |
| 5.Após mostrada a aba "Faixas":                                                     |
| - Selecione a cor = Preta                                                           |
| - Selecione a Data de Entrega = 10/10/2000                                          |
| - Clique no botão "Adicionar"                                                       |
| - Verifique se a faixa foi adicionada.                                              |
| 6. Selecione a aba "observações"                                                    |
| - Digite as observações = Professor com experiência                                 |
| 7.Clique no botão "Cadastrar"                                                       |
| - Verifique se a mensagem "Ocorreu um erro no cadastro do professor" foi mostrada.  |
| - Verifique se a aba "Cadastrar Professor" foi fechada                              |
| - Verifique se o professor realmente não foi cadastrado                             |


| Roteiro Cenário 4                                                                   |
|-------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                    |
| 2.Selecione a opção "Cadastrar Professor" no Menu Superior                          |
| 3.Após abrir a tela de confirmação "O professor já tem cadastro como Aluno?":       |
| - Selecione a opção "Não"                                                           |
| - Verifique se a tela de confirmação foi fechada                                    |
| - Verifique se a aba "Cadastrar Professor" foi aberta                               |
| 4. Após abrir a aba "Cadastrar Professor"                                           |
| - Digite o nome do professor vazio = 6564666                                        |
| - Digite o Registro CBJ vazio = testando                                            |
| - Digite o CPF vazio = loremipson                                                   |
| - Digite o E-mail = joaoteste@gmail.com                                             |
| - Escolha a Data de Nascimento  = 19/02/1999                                        |
| - Digite o número do RG = 123456789                                                 |
| - Digite o Órgão Expeditor do RG = SSP                                              |
| - Digite o Telefone 1 = 11912345678                                                 |
| - Digite o Telefone 2 = 11912345678                                                 |
| - Digite a rua = Rua da FEI                                                         |
| - Digite o bairro = FEI                                                             |
| - Digite o número = 200                                                             |
| - Digite a Cidade = São Bernardo                                                    |
| - Digite o Estado = São Paulo                                                       |
| - Digite o CEP = 01234-567                                                          |
| - Selecione a Entidade = Universidade                                               |
| 4.Selecione a aba "Faixas".                                                         |
| 5.Após mostrada a aba "Faixas":                                                     |
| - Selecione a cor = Preta                                                           |
| - Selecione a Data de Entrega = 10/10/2000                                          |
| - Clique no botão "Adicionar"                                                       |
| - Verifice se a faixa foi adicionada.                                               |
| 6. Selecione a aba "observações"                                                    |
| - Digite as observações = Professor com experiência                                 |
| 7.Clique no botão "Cadastrar"                                                       |
| - Verifique se a mensagem "Ocorreu um erro no cadastro do professor" foi mostrada.  |
| - Verifique se a aba "Cadastrar Professor" foi fechada                              |
| - Verifique se o professor realmente não foi cadastrado                             |

## Buscar Professor

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                       |
|-----------|------------------|-----------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 4.a |


- #### Tabela de Decisões

| Id Cenário         | 1                       | 2                          |
|--------------------|-------------------------|----------------------------|
| Registro FPIJ      | Vale                    | Não Vale                   |
| Nome               | Vale                    | Vazio                      |
| Tecla              | Buscar                  | Buscar                     |
| Ação de Buscar     | Sim                     | Sim                        |
| Pós Condição       | Professor encontrado    | Professor não encontrado   |
| Resultados Obtidos | Professor encontrado    | Professor não encontrado   |
| Observações        | Dados válidos inseridos | Registro inválido inserido |


- #### Roteiros

| Roteiro Cenário 1                                                             |
|-------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                              |
| 2.Assegure que já tenha professor cadastrado no Sistema                       |
| 3.Selecionar a opção "Buscar Professor" no Menu Superior                      |
| 4.Após abrir a aba "Buscar Professor":                                        |
| - Digitar o Registro FPIJ já cadastrado = 10                                  |
| - Digite o nome do Aluno já cadastrado = Calebe                               |
| 5.Clicar no botão "Buscar"                                                    |
| - Verificar se as informações do professor em questão foram exibidas na tela. |


| Roteiro Cenário 2                                            |
|--------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema             |
| 2.Assegure que já tenha professor cadastrado no Sistema      |
| 3.Selecionar a opção "Buscar Professor" no Menu Superior     |
| 4.Após abrir a aba "Buscar Professor":                       |
| - Digitar o Registro FPIJ não cadastrado = abc               |
| - Digite o nome do Professor não cadastrado = 123456         |
| 5.Clicar no botão "Buscar"                                   |
| - Verificar se realmente nenhum professor é exibido na tela. |



## Atualizar Professor

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 3.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 6.a  |
| Cenário 4 | fluxo principal  | fluxo alternativo 6.b  |


- #### Tabela de Decisões

| Id Cenário            | 1                       | 2                                           | 3                         | 4                                 |
|-----------------------|-------------------------|---------------------------------------------|---------------------------|-----------------------------------|
| Registro FPIJ         | Vale                    | Vazio                                       | Vale                      | Vale                              |
| Nome do Professor     | Vazio                   | Vale                                        | Vale                      | Vale                              |
| Ação de Buscar        | Sim                     | Sim                                         | Sim                       | Sim                               |
| Pós Condição          | Professor encontrado    | Lista de possíveis professores              | Professor encontrado      | Professor encontrado              |
| Professor Selecionado | Sim                     | Sim                                         | Sim                       | Sim                               |
| Registro CBJ          | Vale                    | Vale                                        | Não vale                  | Vazio                             |
| Dados do Professor    | Vale                    | Vale                                        | Não vale                  | Vazio                             |
| Endereço              | Vale                    | Vale                                        | Vale                      | Vale                              |
| Entidade              | Vale                    | Vale                                        | Vale                      | Vale                              |
| Cor Faixa             | Vale                    | Vale                                        | Vale                      | Vale                              |
| Tecla                 | Atualizar               | Atualizar                                   | Atualizar                 | Atualizar                         |
| Pós Condição          | Professor Atualizado    | Professor Atualizado                        | Professor não atualizado  | Professor não atualizado          |
| Resultados Obtidos    | Professor Atualizado    | Professor Atualizado                        | Professor atualizado      | Professor atualizado              |
| Observações           | Dados válidos inseridos | Professor encontrado pelo nome e atualizado | Dados inválidos inseridos | Dados obrigatórios não fornecidos |


- #### Roteiros

| Roteiro Cenário 1                                                                            |
|----------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                             |
| 2.Assegure que já tenha professor cadastrado no Sistema                                      |
| 3.Selecione a opção "Atualizar Professor" no Menu Superior                                   |
| - Verifique se foi exibido a tela "Buscar Professor"                                         |
| 4.Após abrir a aba "Buscar Aluno":                                                           |
| - Digite o Registro FPIJ do Professor = 10                                                   |
| - Digite o nome do Professor = Calebe                                                        |
| 5.Clique no botão "Buscar"                                                                   |
| - Verifique se foi exibido na tela o professor pesquisado                                    |
| 6. Selecione o professor que deseja atualizar                                                |
| - Verifique se foi aberta a aba "Atualizar Professor" com os dados do professor selecionado  |
| 7.Após abrir a aba "Atualizar Professor":                                                    |
| - Digite o nome do professor = João                                                          |
| - Digite o Registro CBJ = 1234                                                               |
| - Digite o CPF = 12345678910                                                                 |
| - Digite o E-mail = joaoteste@gmail.com                                                      |
| - Escolha a Data de Nascimento  = 19/02/1999                                                 |
| - Digite o número do RG = 123456789                                                          |
| - Digite o Órgão Expeditor do RG = SSP                                                       |
| - Digite o Telefone 1 = 11912345678                                                          |
| 8.Clique no botão "Atualizar"                                                                |
| - Verifique se a mensagem "Professor atualizado com sucesso!" foi mostrada.                  |
| - Verifique se a aba "Atualizar Professor" foi fechada                                       |
| - Verifique se o professor foi realmente atualizado.                                         |


| Roteiro Cenário 2                                                                            |
|----------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                             |
| 2.Assegure que já tenha professor cadastrado no Sistema                                      |
| 3.Selecione a opção "Atualizar Professor" no Menu Superior                                   |
| - Verifique se foi exibido a tela "Buscar Professor"                                         |
| 4.Após abrir a aba "Buscar Aluno":                                                           |
| - Mantenha o Registro FPIJ do Professor vazio                                                |
| - Digite o nome do Professor = Cleber                                                        |
| 5.Clique no botão "Buscar"                                                                   |
| - Verifique se foi exibido na tela a lista de professores com o nome pesquisado              |
| 6. Selecione o professor que deseja atualizar                                                |
| - Verifique se foi aberta a aba "Atualizar Professor" com os dados do professor selecionado  |
| 7.Após abrir a aba "Atualizar Professor":                                                    |
| - Digite o nome do professor = João                                                          |
| - Digite o Registro CBJ = 1234                                                               |
| - Digite o CPF = 12345678910                                                                 |
| - Digite o E-mail = joaoteste@gmail.com                                                      |
| - Escolha a Data de Nascimento  = 19/02/1999                                                 |
| - Digite o número do RG = 123456789                                                          |
| - Digite o Órgão Expeditor do RG = SSP                                                       |
| - Digite o Telefone 1 = 11912345678                                                          |
| 8.Clique no botão "Atualizar"                                                                |
| - Verifique se a mensagem "Professor atualizado com sucesso!" foi mostrada.                  |
| - Verifique se a aba "Atualizar Professor" foi fechada                                       |
| - Verifique se o professor foi realmente atualizado.                                         |


| Roteiro Cenário 3                                                                            |
|----------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                             |
| 2.Assegure que já tenha professor cadastrado no Sistema                                      |
| 3.Selecione a opção "Atualizar Professor" no Menu Superior                                   |
| - Verifique se foi exibido a tela "Buscar Professor"                                         |
| 4.Após abrir a aba "Buscar Aluno":                                                           |
| - Digite o Registro FPIJ do Professor = 10                                                   |
| - Digite o nome do Professor = Calebe                                                        |
| 5.Clique no botão "Buscar"                                                                   |
| - Verifique se foi exibido na tela o professor pesquisado                                    |
| 6. Selecione o professor que deseja atualizar                                                |
| - Verifique se foi aberta a aba "Atualizar Professor" com os dados do professor selecionado  |
| 7.Após abrir a aba "Atualizar Professor":                                                    |
| - Digite o nome do professor inválido= 12312@$                                               |
| - Digite o Registro CBJ inválido = rertwer                                                   |
| - Digite o CPF inválido = 123123243$%$%                                                      |
| - Digite o E-mail = joaoteste@gmail.com                                                      |
| - Escolha a Data de Nascimento  = 19/02/1999                                                 |
| - Digite o número do RG = 123456789                                                          |
| - Digite o Órgão Expeditor do RG = SSP                                                       |
| - Digite o Telefone 1 = 11912345678                                                          |
| 8.Clique no botão "Atualizar"                                                                |
| - Verifique se a mensagem "Ocorreu um erro na atualização" foi mostrada.                     |
| - Verifique se a aba "Atualizar Professor" foi fechada                                       |
| - Verifique se o professor foi realmente não foi atualizado.                                 |


| Roteiro Cenário 4                                                                            |
|----------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                             |
| 2.Assegure que já tenha professor cadastrado no Sistema                                      |
| 3.Selecione a opção "Atualizar Professor" no Menu Superior                                   |
| - Verifique se foi exibido a tela "Buscar Professor"                                         |
| 4.Após abrir a aba "Buscar Aluno":                                                           |
| - Digite o Registro FPIJ do Professor = 10                                                   |
| - Digite o nome do Professor = Calebe                                                        |
| 5.Clique no botão "Buscar"                                                                   |
| - Verifique se foi exibido na tela o professor pesquisado                                    |
| 6. Selecione o professor que deseja atualizar                                                |
| - Verifique se foi aberta a aba "Atualizar Professor" com os dados do professor selecionado  |
| 7.Após abrir a aba "Atualizar Professor":                                                    |
| - Deixe vazio o nome do professor                                                            |
| - Deixe vazio o Registro CBJ                                                                 |
| - Deixe vazio o CPF                                                                          |
| - Digite o E-mail = joaoteste@gmail.com                                                      |
| - Escolha a Data de Nascimento  = 19/02/1999                                                 |
| - Digite o número do RG = 123456789                                                          |
| - Digite o Órgão Expeditor do RG = SSP                                                       |
| - Digite o Telefone 1 = 11912345678                                                          |
| 8.Clique no botão "Atualizar"                                                                |
| - Verifique se a mensagem "Ocorreu um erro na atualização" foi mostrada.                     |
| - Verifique se a aba "Atualizar Professor" foi fechada                                       |

## Adicionar Entidade

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 5.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 5.b  |

- #### Tabela de Decisões

| Id Cenário         | 1                       | 2                         | 3                                |
|--------------------|-------------------------|---------------------------|----------------------------------|
| Dados Entidade     | Vale                    | Não Vale                  | Vazio                            |
| Endereço Entidade  | Vale                    | Vale                      | Vale                             |
| Ação de Cadastrar  | Sim                     | Sim                       | Sim                              |
| Pós Condição       | Entidade Cadastrada     | Entidade Não Cadastrada   | Entidade Não Cadastrada          |
| Resultados Obtidos | Entidade Cadastrada     | Entidade Cadastrada       | Entidade Cadastrada              |
| Observações        | Dados válidos inseridos | Dados inválidos inseridos | Dados obrigatórios não inseridos |

- #### Roteiros

| Roteiro Cenário 1                                                           |
|-----------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                            |
| 2.Selecione a opção "Cadastrar Entidade" no Menu Superior                   |
| 3.Após abrir a aba "Cadastrar Entidade":                                    |
| - Digite o nome da Entidade = Casa Nova                                     |
| - Digite o CNPJ = 12345678910                                               |
| - Digite o Telefone 1 = 11912345678                                         |
| - Digite o Telefone 2 = 11912345678                                         |
| - Digite a rua = Rua da FEI                                                 |
| - Digite o bairro = FEI                                                     |
| - Digite o número = 200                                                     |
| - Digite a Cidade = São Bernardo                                            |
| - Digite o Estado = São Paulo                                               |
| - Digite o CEP = 01234-567                                                  |
| 4.Clique no botão "Cadastrar"                                               |
| - Verifique se a mensagem "Entidade Cadastrada com sucesso!" foi mostrada.  |
| - Verifique se a aba "Cadastrar Entidade" foi fechada                       |
| - Verifique se a Entidade foi cadastrada com sucesso.                       |


| Roteiro Cenário 2                                             |
|---------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema              |
| 2.Selecione a opção "Cadastrar Entidade" no Menu Superior     |
| 3.Após abrir a aba "Cadastrar Entidade":                      |
| - Digite o nome da Entidade inválido = @#$@#%%##              |
| - Digite o CNPJ inválido = dffe$%#$                           |
| - Digite o Telefone 1 inválido = aaddeeffgghh                 |
| - Digite o Telefone 2 = 11912345678                           |
| - Digite a rua = Rua da FEI                                   |
| - Digite o bairro = FEI                                       |
| - Digite o número = 200                                       |
| - Digite a Cidade = São Bernardo                              |
| - Digite o Estado = São Paulo                                 |
| - Digite o CEP = 01234-567                                    |
| 4.Clique no botão "Cadastrar"                                 |
| - Verifique se foi mostrada uma mensagem de dados inválidos.  |
| - Verifique se a aba "Cadastrar Entidade" foi fechada         |
| - Verifique se a Entidade não foi cadastrada                  |


| Roteiro Cenário 3                                                     |
|-----------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                      |
| 2.Selecione a opção "Cadastrar Entidade" no Menu Superior             |
| 3.Após abrir a aba "Cadastrar Entidade":                              |
| - Deixe vazio o nome da Entidade                                      |
| - Deixe vazio o CNPJ                                                  |
| - Digite o Telefone 1 = 11912345678                                   |
| - Digite o Telefone 2 = 11912345678                                   |
| - Digite a rua = Rua da FEI                                           |
| - Digite o bairro = FEI                                               |
| - Digite o número = 200                                               |
| - Digite a Cidade = São Bernardo                                      |
| - Digite o Estado = São Paulo                                         |
| - Digite o CEP = 01234-567                                            |
| 4.Clicar no botão "Cadastrar"                                         |
| - Verifique se foi mostrada uma mensagem de dados obrigatórios vazio  |
| - Verifique se a aba "Cadastrar Entidade" foi fechada                 |
| - Verifique se a Entidade não foi cadastrada                          |


## Buscar Entidade

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                       |
|-----------|------------------|-----------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 4.a |


- #### Tabela de Decisões

| Id Cenário         | 1                                        | 2                                    |
|--------------------|------------------------------------------|--------------------------------------|
| Nome               | Vale                                     | não vale                             |
| Ação de Buscar     | Sim                                      | Sim                                  |
| Pós Condição       | Lista de possíveis Entidades encontradas | Entidade não encontrada              |
| Resultados Obtidos | Lista de possíveis Entidades             | Entidade não encontrada              |
| Observações        | Nome de Entidade válida inserido         | Nome de Entidade não válida inserido |


- #### Roteiros

| Roteiro Cenário 1                                                            |
|------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                             |
| 2.Assegure que já tenha Entidade cadastrada no Sistema                       |
| 3.Selecione a opção "Buscar Entidade" no Menu Superior                       |
| 4.Após abrir a aba "Buscar Entidade":                                        |
| - Digite o nome da Entidade já cadastrada = Casa Nova                        |
| 5.Clique no botão "Buscar"                                                   |
| - Verifique se as informações da Entidade em questão foram exibidas na tela. |


| Roteiro Cenário 2                                        |
|----------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema         |
| 2.Assegure que já tenha Entidade cadastrada no Sistema   |
| 3.Selecione a opção "Buscar Entidade" no Menu Superior   |
| 4.Após abrir a aba "Buscar Entidade":                    |
| - Digite o nome de Entidade não cadastrada = Casa 2      |
| 5.Clique no botão "Buscar"                               |
| - Verifique se nenhuma Entidade foi exibida na tela      |


## Atualizar Entidade

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 3.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 6.a  |
| Cenário 4 | fluxo principal  | fluxo alternativo 6.b  |

- #### Tabela de Decisões

| Id Cenário           | 1                            | 2                                | 3                            | 4                                |
|----------------------|------------------------------|----------------------------------|------------------------------|----------------------------------|
| Nome da Entidade     | Vale                         | Não vale                         | Vale                         | Vale                             |
| Ação de Buscar       | Sim                          | Sim                              | Sim                          | Sim                              |
| Pós Condição         | Lista de possíveis Entidades | Entidade não Encontrada          | Lista de possíveis Entidades | Lista de possíveis Entidades     |
| Entidade Selecionada | Sim                          | N/A                              | Sim                          | Sim                              |
| Dados da Entidade    | Vale                         | N/A                              | Não Vale                     | Vazio                            |
| Endereço da Entidade | Vale                         | N/A                              | Vale                         | Vale                             |
| Ação de Atualizar    | Sim                          | N/A                              | Sim                          | Sim                              |
| Pós Condição         | Entidade Atualizada          | Entidade Não Atualizada          | Entidade Não Atualizada      | Entidade Não Atualizada          |
| Resultados Obtidos   | Entidade Atualizada          | Entidade Não Atualizada          | Entidade Atualizada          | Entidade Atualizada              |
| Observações          | Dados válidos inseridos      | Nome da Entidade digitado errado | Dados inválidos inseridos    | Dados obrigatórios não inseridos |


- #### Roteiros

| Roteiro Cenário 1                                                                          |
|--------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                           |
| 2.Assegure que já tenha Entidade cadastrada no Sistema                                     |
| 3.Selecione a opção "Atualizar Entidade" no Menu Superior                                 |
| - Verifique se foi exibido a tela "Busca de Entidade"                                      |
| 4.Após abrir a aba "Busca de Entidade":                                                    |
| - Digite o nome da Entidade = Casa Nova                                                   |
| 5.Clique no botão "Buscar"                                                                 |
| - Verifique se foi exibido na tela a Entidade pesquisada                                   |
| 6. Selecione a Entidade que deseja atualizar                                              |
| - Verifique se foi aberta a aba "Atualizar Entidade" com os dados da Entidade selecionada  |
| 7.Após abrir a aba "Atualizar Entidade":                                                   |
| - Digite o nome da Entidade = Casa Nova 2                                                 |
| - Digite o CNPJ = 12345678910                                                             |
| - Digite o Telefone 1 = 11912345678                                                       |
| 8.Clique no botão "Atualizar"                                                              |
| - Verifique se a mensagem "Entidade atualizada com sucesso!" foi mostrada.                 |
| - Verifique se a aba "Atualizar Entidade" foi fechada                                      |
| - Verifique se a Entidade foi realmente atualizada                                         |


| Roteiro Cenário 2                                                                |
|----------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                 |
| 2.Assegure que já tenha Entidade cadastrada no Sistema                           |
| 3.Selecione a opção "Atualizar Entidade" no Menu Superior                       |
| - Verifique se foi exibido a tela "Busca de Entidade"                            |
| 4.Após abrir a aba "Busca de Entidade":                                          |
| - Digite o nome da Entidade inválido = 123141                                   |
| 5.Clique no botão "Buscar"                                                       |
| - Verifique se não foi exibida nenhum Entidade, pois o nome digitado é inválido  |
| 6.Feche a tela "Busca de Entidade"                                              |

| Roteiro Cenário 3                                                                          |
|--------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                           |
| 2.Assegure que já tenha Entidade cadastrada no Sistema                                     |
| 3.Selecione a opção "Atualizar Entidade" no Menu Superior                                 |
| - Verifique se foi exibido a tela "Busca de Entidade"                                      |
| 4.Após abrir a aba "Busca de Entidade":                                                    |
| - Digite o nome da Entidade = Casa Nova                                                   |
| 5.Clique no botão "Buscar"                                                                 |
| - Verifique se foi exibido na tela a Entidade pesquisada                                   |
| 6. Selecione a Entidade que deseja atualizar                                              |
| - Verifique se foi aberta a aba "Atualizar Entidade" com os dados da Entidade selecionada  |
| 7.Após abrir a aba "Atualizar Entidade":                                                   |
| - Digite o nome da Entidade inválido = 1212321414#$#$                                     |
| - Digite o CNPJ inválido = sdasdfsafdfd                                                   |
| - Digite o Telefone 1 inválido = 1$%$#%$#%$#%                                             |
| 8.Clique no botão "Atualizar"                                                              |
| - Verifique se foi mostrado uma mensagem com erro de dados inválidos                       |
| - Verifique se a aba "Atualizar Entidade" foi fechada                                      |
| - Verifique se a Entidade não foi atualizada                                               |

| Roteiro Cenário 4                                                                          |
|--------------------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                           |
| 2.Assegure que já tenha Entidade cadastrada no Sistema                                     |
| 3.Selecione a opção "Atualizar Entidade" no Menu Superior                                 |
| - Verifique se foi exibido a tela "Busca de Entidade"                                      |
| 4.Após abrir a aba "Busca de Entidade":                                                    |
| - Digite o nome da Entidade = Casa Nova                                                   |
| 5.Clique no botão "Buscar"                                                                 |
| - Verifique se foi exibido na tela a Entidade pesquisada                                   |
| 6. Selecione a Entidade que deseja atualizar                                              |
| - Verifique se foi aberta a aba "Atualizar Entidade" com os dados da Entidade selecionada  |
| 7.Após abrir a aba "Atualizar Entidade":                                                   |
| - Deixe vazio o nome da Entidade                                                           |
| - Deixe vazio o CNPJ                                                                      |
| - Deixe vazio o Telefone 1                                                                |
| 8.Clique no botão "Atualizar"                                                              |
| - Verifique se foi mostrado uma mensagem com erro de dados obrigatórios não fornecidos     |
| - Verifique se a aba "Atualizar Entidade" foi fechada                                      |
| - Verifique se a Entidade não foi atualizada                                               |





