## 1. Criação do Projeto **Portifólio**:
### a. Instalação do Python no Ambiente Virutal:

- Para criar o projeto, já com o ambiente virtual ativado, dar o comando:
> _**pip install django**_
Assim, o Django será instalado na versão do Python do ambiente virutal.

### b. Criação do projeto Django propriamente dito:
- Em seguida, vamos iniciar o projeto digitando o comando abaixo:
> _**django-admin startproject core .**_
Onde "core" é o nome do projeto. Desta forma estaremos destacando a pasta principal do projeto.
O ponto significa que o Django irá criar o projeto a partir da pasta atual.

### c. Criação do App "portifolio":
- Por último, vamos criar o app "portifólio" com o comando abaixo:
> _**python manage.py startapp portifolio**_
Dessa forma, o Django criará a pasta do app com o nome "portifolio"

### d. Declarando o App "portifolio" no projeto:
- Uma das ações necessárias é realizar a declaração da pasta do app ao projeto. Para isso, editamos a lista **INTALLED_APPS** em **settings.py**:

<img width="381" height="285" alt="image" src="https://github.com/user-attachments/assets/eff8a5b8-021a-46a6-ab50-3816ae0831ea" />

### 2. Renderizando a 1ª página do portifólio: