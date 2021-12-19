# 1 - Integração de XML

[Fiscal > Documento Fiscal de Terceiro > Integração XML](https://microworkcloud.com.br/Integracao/Index?idRotina=105)

[ Tutorial YouTube](https://www.youtube.com/watch?v=nakeB-eu1fE&ab_channel=MicroWorkSoftwares)

## 1.1 - Definição dos Campos

`Organização/Grupo/Empresa` Empresas.

### 1.1.1 - Arquivos XML Disponíveis na SEFAZ

`Consulta SEFAZ` Realiza uma consulta no webservice da SEFAZ por novos XML's (uma nova consulta só poderá ser feita após uma hora em cada empresa).

`Download SEFAZ` Realiza o download dos XML's selecionados.

`Arquivar/Desarquivar` Arquiva os XML's selecionados.

`Emissão inicial` Data de emissão inicial para a consulta.

`Emissão final` Data de emissão final para a consulta.

`Emitente` Fornecedor emitente.

`Documento` Número do documento fiscal.

`Valor total` Valor total do documento.

`Listar Arquivados` Quando selecionado lista os XML's arquivados.

### 1.1.2 - Arquivos XML Disponíveis para Integração

A consulta dos documentos fiscais e download dos xmls são realizados diariamente em período noturno, e ficam disponíveis para integração.

Atenção! Ao clicar no excluir (X) o arquivo XML será removido permanentemente da base de dados.

`Upload XML` Realiza o upload de arquivos XML. [Saiba mais](https://github.com/NatanaelBatista/mw/wiki/Fiscal/#upload-do-arquivo-xml).

`Atualizar Inconsistências` Atualiza a situação do XML inconsistente após a manutenção de sua inconsistência.

`Download XML Chave` Realiza o download do XML através de sua chave de acesso. [Saiba mais](https://github.com/NatanaelBatista/mw/wiki/Fiscal#consultar-pela-chave-de-acesso).

`Arquivar/Desarquivar` Arquiva os XML's selecionados.

`Emissão inicial` Data de emissão inicial para a consulta.

`Emissão final` Data de emissão final para a consulta.

`Emitente` Fornecedor emitente.

`Documento` Número do documento fiscal.

`Situação` Situação do XML. [Saiba mais](https://github.com/NatanaelBatista/mw/wiki/Fiscal#991---situa%C3%A7%C3%A3o).

`Origem` Natureza ou destinação das mercadorias do XML. [Saiba mais](https://github.com/NatanaelBatista/mw/wiki/Fiscal#992---origem).

`Valor total` Valor total do documento.

`Listar Arquivados` Quando selecionado lista os XML's arquivados.

[Saiba mais sobre o que é um XML](https://github.com/NatanaelBatista/mw/wiki/Refer%C3%AAncias#xml)

***

## 1.2 - Consulta de XML

### 1.2.1 - Consultar na SEFAZ

Selecione a Organização, Grupo ou Empresa desejada, e clique em `Consultar SEFAZ`.

Use os filtros para auxiliar na consulta e seleção dos XML's.

Selecione os XML's desejados e clique em `Download SEFAZ`. Após o Download os XML's irão para a aba **Arquivos XML Disponíveis para Integração**.

### 1.2.2 - Consultar pela chave de acesso

Após a sua emissão, os XML's tem um delay de aproximadamente 24 horas para estar disponível na consulta à SEFAZ, caso haja urgência na integração e entrada da NF (costuma acontecer quando o financeiro precisa quitar a duplicata gerada na entrada do documento de imediato), o download do XML pode ser feito consultando o XML pela chave de acesso.

[Saiba mais sobre chave de acesso](https://github.com/NatanaelBatista/mw/wiki/Refer%C3%AAncias#chave-de-acesso).

Clique em `Download XML Chave` na aba **Arquivos XML Disponíveis para Integração**.

Em `Empresa` selecione a empresa.

Em `Chave de acesso da NF-e` insira a chave de acesso.

Clique em `Salvar`.

O XML ficará disponível na aba **Arquivos XML Disponíveis para Integração**.

### 1.2.3 - Upload do arquivo XML

Se o fornecedor disponibilizar o arquivo XML, poderá ser feito o upload.

Clique em `Upload XML`.

Clique em `Selecionar` e selecione o XML.

O XML ficará disponível na aba **Arquivos XML Disponíveis para Integração**.

***

## 1.3 - Integração de XML de Veículos

_Os XML's de veículos são emitidos exclusivamente pelo fornecedor **YAMAHA MOTOR DA AMAZÔNIA**._

Na aba **Arquivos XML Disponíveis para Integração** use os filtros para auxiliar na consulta e seleção dos XML's.

Com os XML's válidos selecionados clique em `Integrar` (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que o veículo chegar na concessionária, saiba mais em [Entrada de XML de Veículos](https://github.com/NatanaelBatista/mw/wiki/Fiscal#entrada-de-xml-de-ve%C3%ADculos)

***

## 1.4 - Integração de XML de Rack

_Os XML's de Rack são emitidos exclusivamente pelo fornecedor **FEDEX BRASIL LOGISTICA E TRANSPORTE LTDA RAPIDAO COMETA SA**._

Na aba **Arquivos XML Disponíveis para Integração** use os filtros para auxiliar na consulta e seleção dos XML's.

Com os XML's válidos selecionados clique em `Integrar` (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que o rack chegar na concessionária, saiba mais em [Entrada de XML de Rack](https://github.com/NatanaelBatista/mw/wiki/Fiscal#entrada-de-xml-de-rack)

***

## 1.5 - Integração de XML de Mercadorias para Revenda

### 1.5.1 - Mecadorias da Fábrica

_Os XML's de mercadorias da fábrica são emitidos exclusivamente pelo fornecedor **YAMAHA MOTOR DO BRASIL**._

Na aba **Arquivos XML Disponíveis para Integração** use os filtros para auxiliar na consulta e seleção dos XML's.

Com os XML's válidos selecionados clique em Integrar (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que as mercadorias chegarem na concessionária, saiba mais em [Entrada de XML de Mercadorias para Revenda](https://github.com/NatanaelBatista/mw/wiki/Fiscal/#entrada-de-xml-de-mercadorias-para-revenda)

### 1.5.2 - Mercadorias de Fornecedor Terceiro

Na aba **Arquivos XML Disponíveis para Integração** use os filtros para auxiliar na consulta e seleção dos XML's.

Com os XML's válidos selecionados clique em Integrar (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que as mercadorias chegarem na concessionária, saiba mais em [Entrada de XML de Mercadorias para Revenda](https://github.com/NatanaelBatista/mw/wiki/Fiscal/#entrada-de-xml-de-mercadorias-para-revenda)

***

## 1.6 - Integração de XML de Mercadorias para consumo

XML de mercadorias para consumo possuem a `Origem do Documento` **CONSUMO** são categorizadas em **Mercadorias Tributadas**, **Mercadorias ST(Substituição Tributária)** e **Combustível**.

Para ser integrado, cada XML de mercadorias precisa ter sua mercadoria vinculada a uma mercadoria no Cloud, existe uma mercadoria genérica no Cloud para cada categoria.

Mercadorias Tributadas: **CONS.TRIBUTADO**

Mercadorias ST: **CONS.SUBSTITUTO**

Combustível: **CONS.COMBUSTIVEL**

A mesma nota fiscal pode possuir **Mercadorias Tributadas** e **Mercadorias ST**. No entanto não pode haver na mesma nota fiscal **Mercadorias para Consumo** e **Mercadorias para Revenda**.

### 1.6.1 - Mercadorias Tributadas

Na aba Arquivos XML Disponíveis para Integração use os filtros para auxiliar na consulta e seleção dos XML's.

A mercadoria é definida como **Tributada** de acordo com o código CST.

Códigos CST de **Mercadorias Tributadas**: 000/020/040/101/102/103/201/202/203.

Se o CST da mercadoria corresponder ao CST listado anteriormente, defina a `Mercadoria` como **CONS.TRIBUTADO**.

Com os XML's válidos selecionados clique em Integrar (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que as mercadorias chegarem na concessionária, saiba mais em [Entrada de XML de Mercadorias para Consumo](https://github.com/NatanaelBatista/mw/wiki/Fiscal/#entrada-de-xml-de-mercadorias-para-consumo)

### 1.6.2 - Mercadorias ST

Na aba Arquivos XML Disponíveis para Integração use os filtros para auxiliar na consulta e seleção dos XML's.

A mercadoria é definida como ST de acordo com o código CST.

Códigos CST de **Mercadorias ST**: 010/060/500.

Se o CST da mercadoria corresponder ao CST listado anteriormente, defina a `Mercadoria` como **CONS.SUBSTITUTO**.

Com os XML's válidos selecionados clique em Integrar (somente XML's válidos podem ser integrados, caso haja algum XML não válido selecionado o sistema irá retornar um ero).

Após o integração, a próxima etapa será realizar a entrada do XML assim que as mercadorias chegarem na concessionária, saiba mais em [Entrada de XML de Mercadorias para Consumo](https://github.com/NatanaelBatista/mw/wiki/Fiscal/#entrada-de-xml-de-mercadorias-para-consumo)

***

# 2 - Lançamento de Entrada
[Fiscal > Documento Fiscal de Terceiro > Lançamento de Entrada](https://microworkcloud.com.br/DocumentoEntrada/Index?idRotina=532)

## 2.1 - Entrada de XML de Veículos

O XML já deverá estar integrado para que seja possível realizar a entrada.
Saiba mais sobre integração de XML de veículos em [Integração de XML de Veículos](https://github.com/NatanaelBatista/mw/wiki/Fiscal#integra%C3%A7%C3%A3o-de-xml-de-ve%C3%ADculos)

Selecione a empresa desejada.

Clique em `Inserir`.

Em `Origem do documento` selecione **VEÍCULOS**.

Em `Natureza de operação` Insira **11 - COMPRA DE VEÍCULOS 0KM**.

Em `Tipo de movimento` selecione **1 - COMPRA**.

Em `Chave de acesso do documento fiscal eletrônico` insira a chave de acesso, ou clique no ícone da lupa e consulte e selecione o XML.

Para finalizar clique em `Salvar`.

OBS: _Nessa rotina não é comum ocorrer erros_.

***

## 2.2 -  Entrada de XML de Rack

O XML já deverá estar integrado para que seja possível realizar a entrada.
Saiba mais sobre integração de XML de rack em [Integração de XML de Rack](https://github.com/NatanaelBatista/mw/wiki/Fiscal#integra%C3%A7%C3%A3o-de-xml-de-rack)

Selecione a empresa desejada.

Clique em `Inserir`.

Em `Origem do documento` selecione **OUTROS**.

Em `Natureza de operação` Insira **5 - ENTRADA DE VASILHAME OU SACARIA**.

Em `Chave de acesso do documento fiscal eletrônico` insira a chave de acesso, ou clique no ícone da lupa e consulte e selecione o XML.

Em `Observações Fiscais` insira **"Embalagens retornarão ao remetente acobertado por via adicional conforme CONVÊNIO ICMS 88/91."**.

Para finalizar clique em `Salvar`.

OBS: _Nessa rotina não é comum ocorrer erros_.

***

## 2.3 - Entrada de XML de Mercadorias para Revenda

O XML já deverá estar integrado para que seja possível realizar a entrada.
Saiba mais sobre integração de XML de veículos em [Integração de XML de Mercadorias para Revenda](https://github.com/NatanaelBatista/mw/wiki/Fiscal#integra%C3%A7%C3%A3o-de-xml-de-mercadorias-para-revenda)

### Mercadorias da Fábrica

Selecione a empresa desejada.

Clique em `Inserir`.

Em `Origem do documento` selecione **MERCADORIAS**.

Em `Natureza de operação` Insira **10 - COMPRA DE MERCADORIA PARA REVENDA**.

Em `Tipo de movimento` selecione **2 - COMPRA DA FÁBRICA**.

Em `Chave de acesso do documento fiscal eletrônico` insira a chave de acesso, ou clique no ícone da lupa e consulte e selecione o XML.

Para finalizar clique em `Salvar`.

### Mercadorias de Outro Fornecedor

Selecione a empresa desejada.

Clique em `Inserir`.

Em `Origem do documento` selecione **MERCADORIAS**.

Em `Natureza de operação` Insira **10 - COMPRA DE MERCADORIA PARA REVENDA**.

Em `Tipo de movimento` selecione **3 - COMPRA DE OUTRO FORNECEDOR**.

Em `Chave de acesso do documento fiscal eletrônico` insira a chave de acesso, ou clique no ícone da lupa e consulte e selecione o XML.

Para finalizar clique em `Salvar`.

***

## 2.4 - Entrada de XML de Mercadorias para Consumo

O XML já deverá estar integrado para que seja possível realizar a entrada.
Saiba mais sobre integração de XML de veículos em [Integração de XML de Mercadorias para Consumo](https://github.com/NatanaelBatista/mw/wiki/Fiscal#integra%C3%A7%C3%A3o-de-xml-de-mercadorias-para-consumo)

Selecione a empresa desejada.

Clique em `Inserir`.

Em `Origem do documento` selecione **CONSUMO**.

Em `Natureza de operação` Insira **29 - COMPRA DE MATERIAL PARA USO E CONSUMO**.

Em `Chave de acesso do documento fiscal eletrônico` insira a chave de acesso, ou clique no ícone da lupa e consulte e selecione o XML.

Para finalizar clique em `Salvar`.

***

# 3 - Natureza de Operação

[Fiscal > Configurações > Natureza de Operação](https://microworkcloud.com.br/NaturezaOperacao/Index?idRotina=914)

> Natureza da Operação é um campo em que é descrito o que vai ser feito com o produto, ou seja, a operação da nota fiscal. Por exemplo: Se foi feita uma venda de produto, a natureza da operação consequentemente será Venda, já se foi feita devolução de produto, a Natureza será Devolução de Mercadoria.

## 3.1 - Definição dos Campos

### 3.1.1 - Contribuinte

`Tributação` **VEÍCULOS 0KM - SUBST. TRIB.**

`Tipo de Participante` **CONTRIBUINTE** **PRODUTOR RURAL CONTRIBUINTE**.

`Código CST` **60 - ICMS COBRADO ANTERIORMENTE POR ST**.

`CFOP` **1403 - COMPRA PARA COMERCIALIZAÇÃO EM OPERAÇÃO COM MERCADORIA SUJEITA AO REGIME DE SUBSTITUIÇÃO TRIBUTÁRIA**.

`Alíquota do ICMS %`

`Alíquota do FCP %`

`Redução do ICMS %`

`Redução do ICMS`

`Compõe a base de cálculo do ICMS`

`Motivo da desoneração`

`Alíquota do ICMS desonerado %`

`Não deduzir ICMS Desonerado no total do Documento Fiscal`

`Calcular ICMS Desonerado aplicando-se a regra de importo por dentro`

`Código do Benefício`

`Calcular diferencial de alíquota do ICMS na entrada interestadual`

`Calcular Imposto por Dentro`

`Gerar valores referente ao ICMS ST e FCP ST cobrado anteriormente por substituição tributária`

***

# 99 - Referências

## 99.1 - Situação

Refere-se à situação do XML.

### 99.1.1 - INCONSISTÊNCIA

> O XML possui algum parâmetro que não está parametrizado no sistema.

### 99.1.2 - INVÁLIDO

> O XML possui algum parâmetro crítico que não está parametrizado no sistema, ou divergência.

### 99.1.3 - VÁLIDO

> O XML está pronto para ser integrado.

***

## 99.2 - Origem

> Refere-se a natureza ou destinação das mercadorias do XML.

### 99.2.1 - CONSUMO

> O XML possui mercadorias destinadas a consumo.

### 99.2.2 - MERCADORIA/VEÍCULO

> O XML possui veículo e acessórios.

### 99.2.3 - MERCADORIAS

> O XML possui mercadorias destinadas a revenda.

### 99.2.4 - OUTROS

> 

### 99.2.3 - SERVIÇOS

> 

### 99.2.3 - VEÍCULOS

>  O XML possui veículo.

### 99.2.3 - INDEFINIDO