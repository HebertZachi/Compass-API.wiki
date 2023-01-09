# Starting

Para acessar o projeto, você deve clonar este repositório em seu computador e abri-lo em um editor de código-fonte de sua preferência. Neste exemplo, será usado o [Vscode](https://code.visualstudio.com/).

### Clone
    sudo git clone https://github.com/HebertZachi/Compass-API.git

# Pré-Requisitos

Após abrir o arquivo em seu editor de código-fonte, você precisará instalar as dependências do projeto que estão listadas em package.json através do terminal.

Para isso, você precisa ter [node.js](https://nodejs.org/en/) instalado em seu computador.

Por padrão, o node.js instala o NPM como gerenciador de pacotes para que seja possível instalar e importar pacotes dentro do seu código-fonte.

Neste caso, o gerenciador de pacotes que será utilizado é o NPM, caso esteja utilizando outro gerenciador de pacotes como o `yarn`, procure na documentação o comando equivalente a esta operação.

### Instalação
    sudo npm install

</br>

Agora que todas as dependências foram instaladas é possível iniciar o código através do node. Porém, por se tratar de um ambiente de desenvolvimento, recomenda-se a utilização do nodemon, que possibilita a atualização do código em tempo real, o que faz com que qualquer alteração tenha efeito imediato. Existe um script para iniciar o arquivo de código-fonte principal por meio do nodemon em `package.json`.

Para fazer isso, use o seguinte comando no seu terminal:

### Iniciar o Servidor 
    npm start

</br>
 
Agora que o ambiente está funcionando é possível enviar requisições ao servidor através do [Insomnia](https://insomnia.rest/download) ou [Postman](https://www.postman.com/)

<br>

# HTTP Request

Para enviar requisições através de rotas como GET, POST, PATCH ou DELETE, deve-se utilizar a seguinte url:

### Rota
    http://localhost:3000/api/v1/users/

No caso de solicitações POST e DELETE, o parâmetro ID deve ser passado no final.

### Parametro id 1
    http://localhost:3000/api/v1/users/1

<br>
Com isso você poderá usar todos os métodos HTTP para manipular o banco de dados.

<br>

# Modelo JSON

O Schema definido para criar um novo objeto no banco de dados `MongoDB` deve seguir o seguinte modelo:

    {
     "name": "Hebert",
     "age": 30,
     "work": "Desenvolvedor"
    }

<br>

Se você estiver usando a versão mais antiga da API, precisará criar uma chave para o ID.