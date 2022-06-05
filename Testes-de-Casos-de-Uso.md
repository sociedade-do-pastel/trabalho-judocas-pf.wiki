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
| 2.Selecionar a opção "Cadastrar Aluno" no Menu Superior                  |
| 3.Após abrir a aba "Cadastrar Aluno":                                    |
| - Digitar o nome do aluno = João                                         |
| - Digitar o Registro CBJ = 1234                                          |
| - Digitar o CPF = 12345678910                                            |
| - Digitar o E-mail = joaoteste@gmail.com                                 |
| - Escolher a Data de Nascimento  = 19/02/1999                            |
| - Digitar o número do RG = 123456789                                     |
| - Digitar o Órgão Expeditor do RG = SSP                                  |
| - Digitar o Telefone 1 = 11912345678                                     |
| - Digitar o Telefone 2 = 11912345678                                     |
| - Digitar a rua = Avenida Humberto de Alencar Castelo Branco             |
| - Digitar o bairro = Assunção                                            |
| - Digitar o número = 200                                                 |
| - Digitar a Cidade = São Bernardo                                        |
| - Digitar o Estado = São Paulo                                           |
| - Digitar o CEP = 01234-567                                              |
| - Selecionar o Professor = Calebe                                        |
| - Selecionar a Entidade = Universidade                                   |
| 4.Selecionar a aba "Faixas".                                             |
| 5.Após mostrada a aba "Faixas":                                          |
| - Selecionar a cor = Branco                                              |
| - Selecionar a Data de Entrega = 10/10/2020                              |
| - Clicar no botão "Adicionar"                                            |
| - Verificar se a faixa foi adicionada.                                   |
| 6. Selecionar a aba "observações"                                        |
| - Digitar as observações = Aluno empenhado                               |
| 7.Clicar no botão "Cadastrar"                                            |
| - Verificar se a mensagem "Aluno Cadastrado com sucesso!" foi mostrada.  |
| - Verificar se a aba "Cadastrar Aluno" foi fechada                       |
| - Verificar se o aluno foi cadastrado com sucesso.                       |
| - Verificar se o sistema forneceu o número de filiação do aluno          |


| Roteiro Cenário 2                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecionar a opção "Cadastrar Aluno" no Menu Superior                         |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Digitar o nome do aluno inválido = 123456                                     |
| - Digitar o Registro CBJ inválido = Teste                                       |
| - Digitar o CPF inválido = abcdefghij                                           |
| - Digitar o E-mail = joaoteste@gmail.com                                        |
| - Escolher a Data de Nascimento  = 19/02/1999                                   |
| - Digitar o número do RG = 123456789                                            |
| - Digitar o Órgão Expeditor do RG = SSP                                         |
| - Digitar o Telefone 1 = 11912345678                                            |
| - Digitar o Telefone 2 = 11912345678                                            |
| - Digitar a rua = Avenida Humberto de Alencar Castelo Branco                    |
| - Digitar o bairro = Assunção                                                   |
| - Digitar o número = 200                                                        |
| - Digitar a Cidade = São Bernardo                                               |
| - Digitar o Estado = São Paulo                                                  |
| - Digitar o CEP = 01234-567                                                     |
| - Selecionar o Professor = Calebe                                               |
| - Selecionar a Entidade = Universidade                                          |
| 4.Selecionar a aba "Faixas".                                                    |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecionar a cor = Branco                                                     |
| - Selecionar a Data de Entrega = 10/10/2020                                     |
| - Clicar no botão "Adicionar"                                                   |
| - Verificar se a faixa foi adicionada.                                          |
| 6. Selecionar a aba "observações"                                               |
| - Digitar as observações = Aluno empenhado                                      |
| 7.Clicar no botão "Cadastrar"                                                   |
| - Verificar se a mensagem "Ocorreu um erro ao cadastrar o aluno" foi mostrada.  |
| - Verificar se a aba "Cadastrar Aluno" foi fechada                              |
| - Verificar se o aluno realmente não foi cadastrado.                            |

| Roteiro Cenário 3                                                               |
|---------------------------------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema                                |
| 2.Selecionar a opção "Cadastrar Aluno" no Menu Superior                         |
| 3.Após abrir a aba "Cadastrar Aluno":                                           |
| - Não Digitar o nome do aluno=                                                  |
| - Não Digitar o Registro CBJ=                                                   |
| - Não Digitar o CPF =                                                           |
| - Digitar o E-mail = joaoteste@gmail.com                                        |
| - Escolher a Data de Nascimento  = 19/02/1999                                   |
| - Digitar o número do RG = 123456789                                            |
| - Digitar o Órgão Expeditor do RG = SSP                                         |
| - Digitar o Telefone 1 = 11912345678                                            |
| - Digitar o Telefone 2 = 11912345678                                            |
| - Digitar a rua = Avenida Humberto de Alencar Castelo Branco                    |
| - Digitar o bairro = Assunção                                                   |
| - Digitar o número = 200                                                        |
| - Digitar a Cidade = São Bernardo                                               |
| - Digitar o Estado = São Paulo                                                  |
| - Digitar o CEP = 01234-567                                                     |
| - Selecionar o Professor = Calebe                                               |
| - Selecionar a Entidade = Universidade                                          |
| 4.Selecionar a aba "Faixas".                                                    |
| 5.Após mostrada a aba "Faixas":                                                 |
| - Selecionar a cor = Branco                                                     |
| - Selecionar a Data de Entrega = 10/10/2020                                     |
| - Clicar no botão "Adicionar"                                                   |
| - Verificar se a faixa foi adicionada.                                          |
| 6. Selecionar a aba "observações"                                               |
| - Digitar as observações = Aluno empenhado                                      |
| 7.Clicar no botão "Cadastrar"                                                   |
| - Verificar se a mensagem "Ocorreu um erro ao cadastrar o aluno" foi mostrada.  |
| - Verificar se a aba "Cadastrar Aluno" foi fechada                              |
| - Verificar se o aluno realmente não foi cadastrado.                            |


 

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
| 3.Selecionar a opção "Buscar Aluno" no Menu Superior                      |
| 4.Após abrir a aba "Buscar Aluno":                                        |
| - Digitar o Registro FPIJ já cadastrado = 10                              |
| - Digite o nome do Aluno já cadastrado = Felipe                           |
| 5.Clicar no botão "Buscar"                                                |
| - Verificar se as informações do aluno em questão foram exibidas na tela. |


| Roteiro Cenário 2                                        |
|----------------------------------------------------------|
| 1.Assegure que está na tela Principal do Sistema         |
| 2.Assegure que já tenha aluno cadastrado no Sistema      |
| 3.Selecionar a opção "Buscar Aluno" no Menu Superior     |
| 4.Após abrir a aba "Buscar Aluno":                       |
| - Digitar o Registro FPIJ não cadastrado = abc           |
| - Digite o nome do Aluno não cadastrado = 123456         |
| 5.Clicar no botão "Buscar"                               |
| - Verificar se realmente nenhum aluno é exibido na tela. |



## Atualizar Aluno
