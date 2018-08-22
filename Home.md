# Tutorial
Para que a aplicação funcione corretamente (localmente, em ambiente Windows 10) deve-se seguir tais passos:

Background:

Servidor
* Instalar o Node.js (https://nodejs.org/en/)
* Por meio do NPM (gerenciador de pacotes para o Node.js) instalar o framwork Express, via prompt de comando (npm install -g express)
* Instalar servidor web Apache e serviço do MySQL (Uso do Xampp - https://www.apachefriends.org/download.html)
* Cliente
* Instalar o navegador Chrome - Version 58.0.3029.110 (https://www.google.com/chrome/browser/desktop/index.html)

Rodando a aplicação
1. Com o navegador Chrome aberto na configuração de extensões (chrome://extensions/), ative o “Developer mode”, clique em “Load Unpacked Extension”, localize a pasta da aplicação e clique em Ok. O ícone da aplicação deve aparecer, em cinza, ao lado da barra de endereços.
2. Para observar localmente os dados no banco de dados, inicie os serviços Apache e MySQL do aplicativo XAMPP.
3. No navegador acesse: http://localhost/phpmyadmin/ Crie um novo banco e importe o arquivo sql do banco presente na pasta da aplicação.
4. Para subir o servidor localmente, abra o Prompt de comandos e localize a pasta da aplicação.
5. O framework Express.js,cria uma pasta bin e coloca um arquivo www nela. Pra executar o servidor digite node .\bin\www, pois dentro deste arquivo www é que está o comando app.listen() que inicia o servidor web.
6. No navegador digite: https://localhost:3000/ para verificar se o servidor está rodando corretamente.
7. Após tudo isso configurado acesse: https://studio.code.org/s/starwarsblocks/. Clique na primeira fase. (Importante: Mantenha a página aberta até o carregamento da fase.)
8. Uma mensagem será exibida pedindo a identificação da máquina do aluno. Preencha. (Importante: não saia/minimize esta página antes de inserir este dado)
9. A partir daí a aplicação já estará rodando corretamente! É possível acompanhar mensagens de log no console do navegador. (DevTools - Ctrl+Shift+I)

