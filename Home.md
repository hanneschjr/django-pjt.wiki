## 1. Criação do Projeto **Portifólio**:
### a. Instalação do Python no Ambiente Virutal:

Para criar o projeto, já com o ambiente virtual ativado, dar o comando:
> _**pip install django**_
Assim, o Django será instalado na versão do Python do ambiente virutal.

### b. Criação do projeto Django propriamente dito:
Em seguida, vamos iniciar o projeto digitando o comando abaixo:
> _**django-admin startproject core .**_
Onde "core" é o nome do projeto. Desta forma estaremos destacando a pasta principal do projeto.
O ponto significa que o Django irá criar o projeto a partir da pasta atual.

### c. Criação do App "portifolio":
Por último, vamos criar o app "portifólio" com o comando abaixo:
> _**python manage.py startapp portifolio**_
Dessa forma, o Django criará a pasta do app com o nome "portifolio"

### d. Declarando o App "portifolio" no projeto:
Uma das ações necessárias é realizar a declaração da pasta do app ao projeto. Para isso, editamos a lista **INTALLED_APPS** em **settings.py**:

<img width="381" height="285" alt="image" src="https://github.com/user-attachments/assets/eff8a5b8-021a-46a6-ab50-3816ae0831ea" />

## 2. Renderizando a 1ª página do portifólio:
A primeira página da aplicação será a _**/home**_. Esta página conterá com:
* Uma Bio (informações sobre mim);
* Uma lista com habilidades e conhecimentos técnicos; e 
* Uma lista de contatos.

### a. Criando uma VIEW:
Para criar a view da página _*/home*_ editamos no arquivo _*views.py*_ da pasta "portifolio".

<img width="399" height="184" alt="image" src="https://github.com/user-attachments/assets/7b52479e-7a53-4b78-817a-62eadd9f9c75" />

Note que criaremos a view como uma função do Python.

### b. Criação do template da página _*home*_:
Para criar o template vamos criar uma pasta dentro de portifolio chamada _*tamplates*_. Em seguida, criamos o arquivo home.html dentro dela:

<img width="124" height="68" alt="image" src="https://github.com/user-attachments/assets/8f128494-c36a-4d97-ba2a-b967a97d7e8c" />

Em  seguida, editamos esse arquivo com o comando html 5 <Enter> (a estrutura da página será completada pelo VSCode). Editamos o seu conteúdo da seguinte forma:

<img width="659" height="610" alt="image" src="https://github.com/user-attachments/assets/6f0f15ea-3d88-415f-8d2d-bf7523b723d6" />

### c. Criação da URL:
Criamos a rota para o template. Criamos o arquivo _*urls.py*_ dentro de "portifolio" e editamos seu conteúdo da seguinte maneira:

<img width="543" height="179" alt="image" src="https://github.com/user-attachments/assets/1c77e921-945b-4d11-ae79-cb2b5ae46576" />

### d. Criando a rota para o App:
Por último, criamos a rota de requisição para o arquivo url.py do App. Para isso, editamos o arquivo url.py geral do projeto (que está na pasta "core") da seguinte forma:

<img width="513" height="230" alt="image" src="https://github.com/user-attachments/assets/7c6a8d5b-56a2-452e-b972-44008576471a" />

Dessa forma, é que dizemos para o Django que as requisições que vierem com a rota '' sejam automaticamente redirecionadas para o arquivo "urls" que está na pasta "portifolio".

### e. Rodando o serviço:
Para rodar o serviço, digitamos o seguinte comando:
_*python manage.py runserver*_

O resultado até o presente momento é o que se se segue logo abaixo:

<img width="815" height="564" alt="image" src="https://github.com/user-attachments/assets/39ccf373-9f04-43a0-bcb0-a877dc65365b" />








