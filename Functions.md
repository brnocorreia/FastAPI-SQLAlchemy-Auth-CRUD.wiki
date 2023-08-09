### Functions

O functions é o conjunto de funções responsáveis pelo gerenciamento geral da aplicação, determina qual cadeia de execução será feita (por empresa, por API), a geração e envio das mensagens para o Kafka, envio de todos os logs da aplicação para o banco de dados e também a função de coleta automatizada.

**Usos: main**

Exemplo da atuação do functions na aplicação:
```
@Event
def gen_message(regulator: Regulator):
    empresas = regulator.companies
    for empresa in empresas:
        sistemas = empresa['sistemas']
        for sistema in sistemas:
            match sistema['api']:
                case 'bitz':
                    regulator.regulator_bitz(empresa['nome'], sistema['api'], sistema['token'], sistema['endpoints'])
                
                case 'colibri':
                    regulator.regulator_colibri(empresa['nome'], sistema['api'], sistema['client_id'], sistema['loja'], sistema['endpoints'])
                
                case 'xmenu':
                    regulator.regulator_xmenu(empresa["nome"], sistema["api"], sistema["mode"], sistema["host"], sistema["endpoints"])
                
                case 'totvs':
                    regulator.regulator_totvs(empresa["nome"], sistema["api"], sistema["mode"], sistema["host"], sistema["endpoints"])
                
                case _:
                    continue

def send_messages(regulator: Regulator):
  messages = regulator.messages
  for message in messages:
    event_message = regulator.send_message(message)
    regulator.logger.add_event(event_message)
```