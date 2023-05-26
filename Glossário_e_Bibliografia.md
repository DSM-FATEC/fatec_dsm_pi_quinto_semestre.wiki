# Glossário

**Artefato**: são quaisquer objetos de cidade inteligente que estejam conectados à mensageria da aplicação e que, possuam as seguintes características:

  - Esteja cadastrado na tabela de artefatos do banco de dados;

  - Envie eventos para a mensageria sempre que seu estado mudar.

**Evento ou Estado**: toda e qualquer mudança de estado que seja disparada pelos artefatos. Ex: “O semáforo Nº2 mudou para verde” ou “A loja O Boticário acabou de abrir”.

**Estado inicial**: listagem do último evento de cada artefato (1 evento para 1 artefato), utilizado na tela inicial do aplicativo assim que o usuário o inicia, já que quando é aberto, o aplicativo ainda não está recebendo novos eventos dos artefatos.

**Mensageria**: é um serviço de terceiros que oferece suporte para a criação de uma fila de mensagens, onde cada uma dessas mensagens contém dados, essas mensagerias atuam seguindo a ideia de Produtor x Consumidor, onde os produtores enviam mensagens para a fila e os consumidores retiram e processam as mensagens da fila.

**IoT**: internet das coisas (internet of things), é um conceito que envolve o desenvolvimento de dispositivos físicos inteligentes que acessam e se comunicam pela internet. 


# Bibliografia