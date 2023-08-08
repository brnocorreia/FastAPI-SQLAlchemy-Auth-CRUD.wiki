### BuilderMessage

Classe abstrata para implementação dos builders específicos dos sistemas a serem consultados (Bitz, Colibri, TOTVS, XMenu, ZigPay e etc.). Seta a empresa, a API, o endpoint principal, os QueryParams e o Type, além de possuir o getMessage. 

**Usos: Builders e Director**

```
from abc import ABC, abstractmethod

class BuilderMessage(ABC):
  
  @abstractmethod
  def reset(self) -> None:
    pass
  
  @abstractmethod
  def setCompany(self, company):
    self.builder.message['company'] = company
    return {'code': 200, 'data': 'success'}

  @abstractmethod
  def setApi(self, api):
    self.builder.message['api'] = api
    return {'code': 200, 'data': 'success'}

  
  @abstractmethod
  def setEndpoint(self, endpoint):
    self.builder.message['endpoint'] = endpoint
    return {'code': 200, 'data': 'success'}
  
  @abstractmethod
  def setQueryParams(self, filters: dict):
    pass
  
  @abstractmethod
  def setType(self, type):
    self.builder.message['type'] = type
    return {'code': 200, 'data': 'success'}
  
  @abstractmethod
  def getMessage(self):
    pass
```
