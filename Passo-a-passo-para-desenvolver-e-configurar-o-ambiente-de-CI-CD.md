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

<img width="1000" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cd9481c6-6cb6-44de-ad60-46f05e1551a6">

2) Selecionar o botão configurar no meio da tela.

<img width="1000" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/cfd051c7-3996-4886-a646-d78661024288">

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

Dentro do arquivo .yml, você deve adequar as duas linhas com o nome do seu workspace, como mostra na imagem, o workspace se chama "azure-teste-dev":

<img width="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/102155624/65990a34-e40a-4745-b0c8-382afdd1b94a">


Após isso, ir em settings e na opção ao lado esquerdo da tela chamada de Secrets and variables e selecionar a primeira opção chamada de Action:

<img width="1000" height="800" alt="image" src="https://github.com/vini-azure22/Synapse_CiCd/assets/141336497/82baaae8-2f22-4952-bbea-c15413e646ae">

























