### Controller

O controlador é responsável por receber os dados necessários para a request (um dict com os parâmetros necesários), chama o Builder específico de determinado sistema e, a partir do Director, constrói a mensagem da requisição. Existe um controlador específico para cada sistema, vide que os parâmetros da request são diferentes para cada um deles. As funções são no padrão **def controller_{sistema}(self, request: dict)** e retornam o **construct_event,** que nada mais é do que a requisição pronta para ser enviada para o coletor-nxc via Kafka.

**Usos: Regulator**

Exemplo do controller em ação no código:
```
class Controller:
  def __init__(self) -> None:
    self.director = Director()
    self.builder = None
    self.request = None
    
  
  def controller_bitz(self, request: dict):
    self.request = {
      'company': request['company'],
      'api': request['api'],
      'endpoint': request['endpoint'],
      'query_params': {
        'token': request['token'],
        'dataInicial': request['period']['inicial'],
        'dataFinal': request['period']['final']
      },
      'type': request['type']
    }
    
    if 'tipoData' in request.keys():
      self.request['query_params']['tipoData'] = request['tipoData']
    
    self.builder = BuilderMessageBitz()
    construct_event = self.director.ConstructMessage(self.builder, self.request)
    self.builder.getMessage()
    return construct_event
```