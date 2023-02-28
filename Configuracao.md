## Instalação e configuração do ambiente de desenvolvimento
Este guia fornece instruções para a instalação e configuração do ambiente de desenvolvimento para o nosso projeto. Siga as etapas abaixo para garantir que o seu ambiente esteja configurado corretamente e pronto para contribuir para o projeto.

## Pré-requisitos
Antes de começar a instalar e configurar o ambiente de desenvolvimento, você precisa ter o seguinte instalado em seu sistema:

* Python (versão 3.6 ou superior)
* pip
* Git
## Instalação
Siga as etapas abaixo para instalar e configurar o ambiente de desenvolvimento:

1. Clone o repositório do projeto para o seu sistema:
`git clone https://github.com/onezer00/resources`
2. Acesse o diretório do projeto:
`cd nome-do-repositorio`
3. Crie um ambiente virtual:
`python -m venv env`
4. Ative o ambiente virtual:
* No Windows:
`.\env\Scripts\activate`
* No Linux ou MacOS:
`source env/bin/activate`
5. Instale as dependências do projeto:
`pip install -r requirements.txt`
## Configuração
Para configurar o ambiente de desenvolvimento, siga as etapas abaixo:

1. Crie um arquivo .env na raiz do projeto e defina as variáveis de ambiente necessárias. Exemplo:
makefile
```
SECRET_KEY=seu_secret_key_aqui
DEBUG=True
```
2. Execute as migrações do banco de dados:
```
python manage.py makemigrations
python manage.py migrate
```
## Executando a aplicação
Para executar a aplicação, certifique-se de que o ambiente virtual esteja ativado e execute o seguinte comando:

`python manage.py runserver`

Acesse a aplicação em seu navegador em http://localhost:8000/.

## Contribuindo
Para contribuir com o projeto, siga as etapas abaixo:

1. Crie um fork do repositório.
2. Clone o repositório forkado em seu sistema.
3. Crie uma nova branch a partir da branch principal (main).
4. Faça as alterações necessárias e adicione, commit e faça push para a sua branch.
5. Crie um pull request para a branch principal do repositório original.
6. Aguarde a revisão do seu pull request pelos mantenedores do projeto.
## Conclusão
Com essas instruções, você deve ter conseguido configurar o ambiente de desenvolvimento para o nosso projeto e estar pronto para contribuir!