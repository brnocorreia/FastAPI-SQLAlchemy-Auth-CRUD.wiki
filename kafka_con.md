### Kafka_con

Executa a configuração do Kafka para envio de mensagens (Producer) para aplicação coletor-nxc. Define as funções de envio de mensagem **def send_message(self, message: Any)** e **__jsonserializer(self, data),** responsável pelo encode em utf-8 da mensagem a ser enviada. Consome os dados do  **.env.**

- [Documentação Kafka](https://kafka.apache.org/documentation/#gettingStarted)
- [Vídeo Tutorial](https://www.youtube.com/watch?v=qi7uR3ItaOY)


**Usos: Regulator**

Exemplo de conexão com o kafka no código:
```
from kafka import KafkaProducer
from dotenv import load_dotenv
from json import dumps

class Producer:
  
  def __init__(self):
    load_dotenv()
    self.producer = KafkaProducer(
      bootstrap_servers=[os.getenv('KAFKA_HOST')],
      value_serializer=self.__json_serializer,
      retries=5
    )
  
  def send_message(self, message: any):
    self.producer.send(os.getenv('KAFKA_TOPIC'), message)
    self.producer.flush()
    
  def __json_serializer(self, data):
    return dumps(data).encode('utf-8')
```