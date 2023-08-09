### collects

Os arquivos na pasta de collects são reponsáveis por definir funções que regulam tipos de coleta específicos da aplicação, principalmente no que tange a períodos de tempo diferentes das informações financeiras/transacionais do cliente. As funções **def collect_consolidated(regulator, gen_message, send_messages, export_log), collect_relative(regulator, gen_message, send_messages, export_log), collect_default(regulator, gen_message, send_messages, export_log) e collect_xmenu(regulator, gen_message, send_messages, export_log)** são formas diferentes de coletar os dados e são usadas no processo de coleta automatizado via função **def automate()**. As funções chamam funções do regulator que executam as tarefas necessárias de coleta.

**Usos: Functions (automate())**

Exemplo de uma função collect:
```
def collect_default(regulator, gen_message, send_messages, export_log):
    regulator.selecData()
    query = {'sistemas.api': {'$ne': ['bitz', 'xmenu']}}
    regulator.companies = regulator.connection.get_companys(query)['resultado']['data']
    
    event_gen = gen_message(regulator)
    regulator.logger.add_event(event_gen)
    send_messages(regulator)
    export_log(regulator)
```