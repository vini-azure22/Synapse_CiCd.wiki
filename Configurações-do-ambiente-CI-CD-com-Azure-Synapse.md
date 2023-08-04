#  Configuracoes CI/CD 

## Autores:

Bruno Andrade<br>
Raphael Freixo<br>
Vinícius Peters<br>

## Pré-requisitos:

* Possuir usuário de serviço com permissao de acesso ao synapse;
* Conta no github com repositório criado;
* Permissão de READER ao resource group;
* Permissão de CONTRIBUTOR ao Synapse-Production;
* Conceder permissão do Service Principal dentro do Synapse-Production;
* Possuir ambiente Synapse de DEV e PROD;<br><br>

## Primeiros passos:
1) Vincular ambiente ao git-hub actions. Para isso você deve abrir o Synapse-DEV, selecionar a opção **MANAGE** e em seguida a ultima opção de git-configuration, como mostra a imagem abaixo:
<br><br>
<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cd9481c6-6cb6-44de-ad60-46f05e1551a6">
<br><br>

2) Selecionar o botão configurar no meio da tela.
<br><br>
<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cfd051c7-3996-4886-a646-d78661024288">
<br><br>

3) Em "Tipo de Repositório", selecionar "GitHub" e em seguida colocar o nome do proprietário da conta:
<br><br>
<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/4ee41b11-3399-4efa-886c-7212d6c1cbe7">
<br><br>

4) Selecionar o repositório desejado e nos campos seguintes adicionar:
Branch colaboração: Colocar a Branch Main
Branch de colcaboração: Deixar default
Pasta Raíz: Deixar default
Recurso: Selecionar main <??????????>
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/579b61ce-79ec-4287-9cba-30666b61c35c">
<br><br>

## Configurar Github
(Publicar qualquer coisa para aparecer a workdspace-publish. Como colocar de forma melhor?)
Dentro da conta do GitHub, do repositório do synapse e do workspace-publish você deverá criar um caminho de pastas seguindo este padrão:
.github/workflows/

(Colocar arquivo aqui?)
E no final deve ser colocado o arquivo com os parâmetros de ambiente, no caso o arquivo: syn-deploy.yml

<img width="700" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/80eda514-19c7-4d80-8edf-33a82573a37a">

Dentro do arquivo .yml, você deve adequar as duas linhas "TemplateFile" e "Parameters File" com o nome do seu workspace, como mostra na imagem abaixo, sublinhado em vermelho. Considerando o meu workspace criado, atribuí "azure-teste-dev".
Observe que, o arquivo contém linhas que serão valores herdados do Github Secrets(considere os que estão com "${{secrets.____}}).
Esses serão os secrets que terão que ser atribuídos no Github e estão sublinhados em cinza:

* WORKSPACENAME
* RESOURCEGROUP
* CLIENTID
* CLIENTSECRET
* SUBSCRIPTIONID
* TENANTID


<img width="600" alt="MicrosoftTeams-image(18)" src="https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/c085bbd7-fe34-4997-a51d-a4f1ff465fb8">



Após isso, vá em **settings**, e ao lado esquerdo da tela, vá em **Secrets and variables>Actions**. Na aba "Secrets", selecione **"New repository secret"**. Nesse repositório que será atribuído o valor das variáveis que serão herdadas no arquivo syn-deploy.yml.

<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/a744988a-e72f-4b05-a720-bc482f50bd3c">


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
 
<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/691c3e75-2b2b-4f40-b4ef-4370e9ff4775"><br>

Vale ressaltar que todos esses parâmetros devem ser preenchidos com os dados do ambiente de Produção.<br>

## Como encontra-los:
Na imagem abaixo é possível encontrar esses 3 parâmetros ao acessar o seu workspace:
* WORKSPACENAME
* RESOURCEGROUP
* SUBSCRIPTIONID

Para o **CLIENTID**, você deve acessar ao Azure Active Directory, ir nas opções na lateral esquerda e selecionar app registration como mostra a imagem:

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/df66c914-fb40-4ea7-a6ff-22a260d3cbaa"><br><br>

Após isso deve ser criado um usuário que será atríbuido permissões nos próximos passos:<br><br>

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/b20c0112-58c8-4e79-9e71-c353a8ca292a"><br>

E após criado, na aba All Aplications, você encontrara o usuario criado e seu **CLIENTID**:<br><br>

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/647496ae-abd9-4b8e-b361-5133fd89ba52"><br>

Para encontrar o **TENANTID**, basta clicar no usuario que voce criou na etapa anterior. No caso de exemplo, vamos clicar em USER-GIT e após isso ira mostrar qual o **TENANTID**: <br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/ee568520-d1e3-489d-980d-fbc1a4a8b037"><br>

Para o **CLIENTSECRET** ainda no passo anterior, na barra de opções lateral esquerda você irá encontrar a opção *Certificates & secrets* e após clicar nessa opção, você deve clicar em *+New client secret* e criar uma identidade:
<br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/e519d68a-3a76-4f70-87bf-9282abb17059">
<br>

Você pode colocar uma descrição de sua preferência e no campo abaixo você pode deixar 90 dias por padrão. Após feito isso você pode clicar em *Add* e então voltar para a página anterior:
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/610c3c7e-1c7c-4ade-9aff-cc3ceea9001c">
<br><br>

Agora que você ja preencheu todos os parâmetros, você deve entrar em seu workspace do Synapse de Produção e ir nas opções de *Acess Controll (IAM)* e clicar em Role assignment, como mostra a imagem abaixo:

<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cf32881b-888f-4fe5-b540-4233213000e5">
<br><br>

Você ira clicar na primeira opção de *Reader* e em seguida em *Next*
<br><br>
![image](https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/8fb1e6b7-ef91-4780-8866-68976ceaec79)
<br><br>
Após isso clicar na opção *Select Members* para selecionar o usuário para dar permissão de Reader ao Resource Group:
<br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/ded5985b-e1ae-4bac-9d5a-85d70ab0b71d">
<br><br>

Após ter criado essa permissão de *READER*, você devera selecionar o Synapse de produção e acessar o Access Control (IAM) exatamente do mesmo jeito do passo anterior, mas agora dando permissão de *Contributor* ao workspace de produção.
Então novamente clicar em *Role Assigment* e depois em *Add* e então selecionar *Privileged Admnistrator roles* como mostra a imagem abaixo:
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/17ac8e05-548e-441c-ac16-700e4895e228">
<br><br>

Clique em *Select Members* e selecione o usuário para aplicar essa permissão de *Contributor*:
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/3ad9c74b-584a-46d7-8c26-330fed09ddd3">
<br><br>

Após esses passos você devera ter o usuario com permissões de Reader no resource group e Contributor no workspace de produção.

Por ultimo você deve abrir o Synapse Studio, acessar a opção Manage na lateral esquerda:
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/a0778f1c-5cd7-4c39-bafd-4095eaa669ad">
<br><br>

Após isso ir em Acess control no menu lateral esquerdo e clicar em *Adicionar* para então você atribuir a função de Editor de Artefato ao usuário anteriormente criado e na barra de baixo você deve selecionar o usuário que deseja atribuir:
<br><br>
<img width="600" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/3437f11a-f249-4ae7-bd22-72c9e5d19ea8">
<br><br>





























