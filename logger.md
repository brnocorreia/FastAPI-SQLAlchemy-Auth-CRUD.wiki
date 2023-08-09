### Logger

O Logger é a estrutura responsável por gerar os logs da aplicação. O mesmo é orientado a eventos, que ocorrem ao longo dos passos realizados pela aplicação (sendo eles realizados com sucesso ou não) e não só consegue rastrear erros como também indicar onde os mesmos ocorreram (se foi no Director, Regulator, Connection ou Functions). A classe **Event** possui três funções (init, get e call) para definição e marcação de onde são os eventos da aplicação. Já a classe **Logger** é a responsável de fato por registrar, armazenar e exportar o logs da aplicação. Possui duas funções, uma para adicionar um evento na lista de eventos **def add_event(self, event: dict)** e outra responsável por exportar um log **def export_log(self)**, que é um dicionário.

**Usos: main, collects, functions e regulator**

- Event
```
class Event(object):
  def __init__(self, func):
    self.func = func

  def __get__(self, instance, owner):
    if instance is None:
        return self
    d = self
    mfactory = lambda self, *args, **kw: d(self, *args, **kw)
    mfactory.__name__ = self.func.__name__
    return mfactory.__get__(instance, owner)
```
- Logger
```
class Logger:
  def __init__(self, type = None) -> None:
    self.type = type
    self.events = []
  
  def add_event(self, event: dict):
    self.events.append(event)
    
  def export_log(self): 
    log = {
      'aplicação': 'requisições',
      'tipo': self.type,
      'events': self.events
    }
    return log
```