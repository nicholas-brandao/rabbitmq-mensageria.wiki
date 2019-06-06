- Adicionar uma pasta chama "ArquivosJson" no caminho: ..\rabbitmq-mensageria\ConsumerApplication\bin\Debug\netcoreapp2.2 
(Está pasta não sobe ao git pois fica dentro de uma pasta bin)

- Executar o arquivo script_banco.sql no SQLSERVER, o mesmo está no caminho: ..\rabbitmq-mensageria\WebApiPublisher\Banco

- Possuir instalado Erlang OTP (https://www.erlang.org/downloads) e RabbitMQ (https://www.rabbitmq.com/download.html)

- Nas propriedades da Solution ProjetoMensageria colocar habilitar Multiple startup projects e colocar os 3 projetos existentes para iniciarem juntos.