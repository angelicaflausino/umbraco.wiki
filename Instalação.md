# Visual Studio 2017

***
## Requisitos
* Visual Studio 2017 versão mínima 15.9.6
* .NET Framework 4.7.2 **(caso o target não esteja disponível ao criar uma solução web, será necessário executar o Visual Studio Installer e em Desenvolvimento Web instalar os componentes adicionais .NET Framework 4.7.2)**

## Etapa 1 - Criar solução
* No visual studio clique em Arquivo > Novo Projeto > Web > ASP.NET Web application (.NET Framework). **Importante:** o target do framework deverá ser na versão **4.7.2**. Clique em OK
* Na tela seguinte selecione o modelo **Vazio** e não ative nenhuma das caixas de seleção, deixas todas desmarcadas.

## Etapa 2 - Instalar o pacote UmbracoCMS
* No gerenciador de pacotes Nuget pesquise por **UmbracoCMS** ou instale via console: `Install-Package UmbracoCms`
* Após a instalação lembre-se de compilar a solução.

## Etapa 3 - Executar o site
* Digite F5 ou o botão Depurar
* Será executado automaticamente a instalação da umbraco enquanto o site está sendo executado. 

## Etapa 4 - Criar Acesso
* Após finalizar a instalação do framework, um formulário será exibido para que você possa definir as credenciais de acesso.
