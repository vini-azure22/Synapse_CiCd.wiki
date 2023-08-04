#  Configuracoes CI/CD 

## Pré-requisitos:


* Possuir usuário de serviço com permissao de acesso ao synapse;
* Conta no github com repositório criado;
* Permissão de READER ao resource group;
* Permissão de CONTRIBUTOR ao Synapse-Production;
* Criar permissao de artefato e editor dentro do Synapse-Production;
* Possuir ambiente Synapse de DEV e PROD;

## Primeiros passos:
1) Vincular ambiente ao git-hub actions. Para isso você deve abrir o Synapse-DEV, selecionar a opção **MANAGE** e em seguida a ultima opção de git-configuration, como mostra a imagem abaixo:

<img width="1200" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cd9481c6-6cb6-44de-ad60-46f05e1551a6">

2) Selecionar o botão configurar no meio da tela.

<img width="1200" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cfd051c7-3996-4886-a646-d78661024288">

3) Em "Tipo de Repositório", selecionar "GitHub" e em seguida colocar o nome do proprietário da conta:

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/4ee41b11-3399-4efa-886c-7212d6c1cbe7">

4) Selecionar o repositório desejado e nos campos seguintes adicionar:
Branch colaboração: Colocar a Branch Main
Branch de colcaboração: Deixar default
Pasta Raíz: Deixar default
Recurso: Selecionar main <??????????>

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/579b61ce-79ec-4287-9cba-30666b61c35c">


## Configurar Github
(Publicar qualquer coisa para aparecer a workdspace-publish. Como colocar de forma melhor?)
Dentro da conta do GitHub, do repositório do synapse e do workspace-publish você deverá criar um caminho de pastas seguindo este padrão:
.github/workflows/

(Colocar arquivo aqui?)
E no final deve ser colocado o arquivo com os parâmetros de ambiente, no caso o arquivo: syn-deploy.yml

<img width="1100" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/80eda514-19c7-4d80-8edf-33a82573a37a">

Dentro do arquivo .yml, você deve adequar as duas linhas "TemplateFile" e "Parameters File" com o nome do seu workspace, como mostra na imagem abaixo, sublinhado em vermelho. Considerando o meu workspace criado, atribuí "azure-teste-dev".
Observe que, o arquivo contém linhas que serão valores herdados do Github Secrets(considere os que estão com "${{secrets.____}}).
Esses serão os secrets que terão que ser atribuídos no Github e estão sublinhados em cinza:

* WORKSPACENAME
* RESOURCEGROUP
* CLIENTID
* CLIENTSECRET
* SUBSCRIPTIONID
* TENANTID


<img width="700" height="700" alt="MicrosoftTeams-image(18)" src="https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/c085bbd7-fe34-4997-a51d-a4f1ff465fb8">



Após isso, vá em **settings**, e ao lado esquerdo da tela, vá em **Secrets and variables>Actions**. Na aba "Secrets", selecione **"New repository secret"**. Nesse repositório que será atribuído o valor das variáveis que serão herdadas no arquivo syn-deploy.yml.

![MicrosoftTeams-image (20)](https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/a744988a-e72f-4b05-a720-bc482f50bd3c)


Atribua o nome do secret e o valor. Nesse caso, será atribuído para cada um desses:

* WORKSPACENAME
* RESOURCEGROUP
* CLIENTID
* CLIENTSECRET
* SUBSCRIPTIONID
* TENANTID

**Exemplo:** <br>
Name = 'WORKSPACENAME'
Secret = '[nome do seu workspace]'<br>

Em seguida, clique em "Add secret".
 

![MicrosoftTeams-image (15)](https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/691c3e75-2b2b-4f40-b4ef-4370e9ff4775)










