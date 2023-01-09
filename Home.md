# Starting

Para ter acesso ao projeto você deve clonar esse repositório em seu computador e abrir em um editor de código-fonte de sua preferencia. Nesse exemplo será utilizado o [Vscode](https://code.visualstudio.com/).

### Clone
    sudo git clone https://github.com/HebertZachi/Compass-API.git

## Pré-Requisitos
Após abrir o arquivo em seu editor de código-fonte será necessário instalar as dependencias do projeto que estão listadas no package.json através do terminal

Para isso você precisa ter instalado o [node.js](https://nodejs.org/en/) em seu computador 

Por padrão o node.js instala o NPM como gerenciador de pacotes para que seja possivel instalar e importar pacotes dentro do seu código-fonte

Nesse caso o gerenciador de pacotes que será utilizado é o NPM, caso você esteja utilizando outro gerenciador de pacotes como o **YARN**  procure na documentação o comando equivalente a essa operação.

### Instalação
    sudo npm install

Agora que todas as dependencias foram instaladas é possivel iniciar o código através do node. No entando, como esse é um ambiente de desenvolvimento é recomendado utilizar o nodemon que possibilita atualizar o código em tempo real o que faz com que qualquer alteração surta efeito imediato. Existe um script para iniciar o arquivo pricipal do código-fonte através do nodemon no package.json 

Para isso use o seguinte comando em seu terminal:

### Run Server 
    npm start

Agora que o ambiente está funcionando é possivel enviar requisições ao servidor através do [Insomnia](https://insomnia.rest/download) ou [Postman](https://www.postman.com/)