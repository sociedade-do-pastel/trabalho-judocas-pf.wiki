## Adicionar Aluno

- #### Tabela de Cenários

| Cenário 1 | fluxo principal  |                        |
|-----------|------------------|------------------------|
| Cenário 2 | fluxo principal  | fluxo alternativo 6.a  |
| Cenário 3 | fluxo principal  | fluxo alternativo 6.b  |

- #### Tabela de Decisões

|                    | 1                             | 2                         | 3                                 |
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
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                  |
| 3.Após abrir a aba "Cadastrar Aluno":                                    |
| - Digite o nome do aluno = João                                         |
| - Digite o Registro CBJ = 1234                                          |
| - Digite o CPF = 12345678910                                            |
| - Digite o E-mail = joaoteste@gmail.com                                 |
| - Escolha a Data de Nascimento  = 19/02/1999                            |
| - Digite o número do RG = 123456789                                     |
| - Digite o Órgão Expeditor do RG = SSP                                  |
| - Digite o Telefone 1 = 11912345678                                     |
| - Digite o Telefone 2 = 11912345678                                     |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco             |
| - Digite o bairro = Assunção                                            |
| - Digite o número = 200                                                 |
| - Digite a Cidade = São Bernardo                                        |
| - Digite o Estado = São Paulo                                           |
| - Digite o CEP = 01234-567                                              |
| - Selecione o Professor = Calebe                                        |
| - Selecione a Entidade = Universidade                                   |
| 4.Selecione a aba "Faixas".                                             |
| 5.Após mostrada a aba "Faixas":                                          |
| - Selecione a cor = Branco                                              |
| - Selecione a Data de Entrega = 10/10/2020                              |
| - Clique no botão "Adicionar"                                            |
| - Verifique se a faixa foi adicionada.                                   |
| 6. Selecione a aba "observações"                                        |
| - Digite as observações = Aluno empenhado                               |
| 7.Clique no botão "Cadastrar"                                            |
| - Verifique se a mensagem "Aluno Cadastrado com sucesso!" foi mostrada.  |
| - Verifique se a aba "Cadastrar Aluno" foi fechada                       |
| - Verifique se o aluno foi cadastrado com sucesso.                       |
| - Verifique se o sistema forneceu o número de filiação do aluno          |


| Roteiro Cenário 2                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                         |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Digite o nome do aluno inválido = 123456                                     |
| - Digite o Registro CBJ inválido = Teste                                       |
| - Digite o CPF inválido = abcdefghij                                           |
| - Digite o E-mail = joaoteste@gmail.com                                        |
| - Escolha a Data de Nascimento  = 19/02/1999                                   |
| - Digite o número do RG = 123456789                                            |
| - Digite o Órgão Expeditor do RG = SSP                                         |
| - Digite o Telefone 1 = 11912345678                                            |
| - Digite o Telefone 2 = 11912345678                                            |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco                    |
| - Digite o bairro = Assunção                                                   |
| - Digite o número = 200                                                        |
| - Digite a Cidade = São Bernardo                                               |
| - Digite o Estado = São Paulo                                                  |
| - Digite o CEP = 01234-567                                                     |
| - Selecione o Professor = Calebe                                               |
| - Selecione a Entidade = Universidade                                          |
| 4.Selecione a aba "Faixas".                                                    |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecione a cor = Branco                                                     |
| - Selecione a Data de Entrega = 10/10/2020                                     |
| - Clique no botão "Adicionar"                                                   |
| - Verifique se a faixa foi adicionada.                                          |
| 6. Selecione a aba "observações"                                               |
| - Digite as observações = Aluno empenhado                                      |
| 7.Clique no botão "Cadastrar"                                                   |
| - Verifique se a mensagem "Ocorreu um erro ao cadastrar o aluno" foi mostrada.  |
| - Verifique se a aba "Cadastrar Aluno" foi fechada                              |
| - Verifique se o aluno realmente não foi cadastrado.                            |

| Roteiro Cenário 3                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecione a opção "Cadastrar Aluno" no Menu Superior                         |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Não Digite o nome do aluno=                                                  |
| - Não Digite o Registro CBJ=                                                   |
| - Não Digite o CPF =                                                           |
| - Digite o E-mail = joaoteste@gmail.com                                        |
| - Escolha a Data de Nascimento  = 19/02/1999                                   |
| - Digite o número do RG = 123456789                                            |
| - Digite o Órgão Expeditor do RG = SSP                                         |
| - Digite o Telefone 1 = 11912345678                                            |
| - Digite o Telefone 2 = 11912345678                                            |
| - Digite a rua = Avenida Humberto de Alencar Castelo Branco                    |
| - Digite o bairro = Assunção                                                   |
| - Digite o número = 200                                                        |
| - Digite a Cidade = São Bernardo                                               |
| - Digite o Estado = São Paulo                                                  |
| - Digite o CEP = 01234-567                                                     |
| - Selecione o Professor = Calebe                                               |
| - Selecione a Entidade = Universidade                                          |
| 4.Selecione a aba "Faixas".                                                    |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecione a cor = Branco                                                     |
| - Selecione a Data de Entrega = 10/10/2020                                     |
| - Clique no botão "Adicionar"                                                   |
| - Verifique se a faixa foi adicionada.                                          |
| 6. Selecione a aba "observações"                                               |
| - Digite as observações = Aluno empenhado                                      |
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



- #### Roteiros

