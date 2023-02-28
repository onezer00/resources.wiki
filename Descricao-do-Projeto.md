# Descrição do Projeto
A API Resources é uma aplicação web desenvolvida utilizando o framework Django e Django REST Framework para criação, leitura, atualização e exclusão de recursos. O objetivo dessa aplicação é fornecer uma interface de programação de aplicações (API) RESTful para que outros sistemas possam integrar e utilizar os recursos disponíveis.

## Funcionalidades
A API Resources possui as seguintes funcionalidades:

* Criação, leitura, atualização e exclusão de recursos
* Autenticação de usuários através de tokens
* Registro de novos usuários
* Login e logout de usuários
## Tecnologias Utilizadas
A seguir, são listadas as tecnologias utilizadas na construção da API Resources:

* Python 3.10.8
* Django 4.1.7
* Django REST Framework 3.14.0
* SQLite 3
## Como executar a API
Para executar a API Resources em um ambiente de desenvolvimento, basta seguir os passos abaixo:

1. Clonar o repositório do projeto em sua máquina local:
`git clone https://github.com/seu-usuario/resources.git`
2. Acessar o diretório do projeto:
`cd resources`
3. Criar e ativar um ambiente virtual (utilizando o Poetry):
`poetry shell`
4. Instalar as dependências do projeto:
`poetry install`
5. Realizar as migrações do banco de dados:
`python manage.py makemigrations`
`python manage.py migrate`
6. Criar um usuário administrador:
`python manage.py createsuperuser`
7. Iniciar o servidor:
`python manage.py runserver`

Após seguir esses passos, a API Resources estará rodando em [http://localhost:8000/](http://localhost:8000/).

## Documentação da API
A documentação da API Resources está disponível em [http://localhost:8000/docs/](http://localhost:8000/docs/). Essa documentação foi gerada automaticamente a partir do código fonte da aplicação utilizando o pacote `django-rest-swagger`.

## Deploy em Produção
Para realizar o deploy da API Resources em produção, é necessário realizar os seguintes passos:

1. Configurar um servidor de aplicação web compatível com Django, como Nginx ou Apache
2. Configurar um banco de dados compatível com Django, como PostgreSQL ou MySQL
3. Realizar as configurações necessárias do servidor de aplicação e do banco de dados no arquivo settings.py do projeto Django
4. Realizar o deploy da aplicação utilizando uma ferramenta de sua escolha, como o Docker ou o Git
5. Configurar um serviço de hospedagem de repositórios Git, como o GitHub ou o GitLab, para hospedar o código fonte do projeto

PS: `Futuramente serão dados mais detalhes sobre como você pode colocar sua API em produção.`
## Equipe
A API Resources foi desenvolvida por uma equipe de programadores:

* Fulano de Tal (Desenvolvedor)
* Beltrano da Silva (Desenvolvedor)
* Ciclana Rodrigues (Desenvolvedora)
## Licença
A API Resources está disponível sob a licença MIT. Consulte o arquivo LICENSE para obter mais informações.