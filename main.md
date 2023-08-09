### main

O bloco de execução recebe a informação se a coleta será realizada de forma automática ou não e endereça para a sequência correta de cada um deles. Caso seja automatizada, há a escolha da função **def automate()** que contém um schedule para execução das collects (do diretório collects). Em caso de manual, o código segue com as interações com o usuário via CLI, imprimindo as opções advindas do **Regulator()** na tela para posterior seleção.

Exemplo do uso do main no código:
```
def main():
  if len(sys.argv) > 1 and sys.argv[1] == 'automatico':
    automate()
  
  else:
    print('Bem-vindo ao Criador de Requisições! \n')
    regulator = Regulator('manual')
    regulator.selecData(regulator.type)
    tipo = regulator.selectTipo()
    
    match tipo:
      case 'empresas':
        event_tipo = request_by_company(regulator)
      
      case 'api':
        event_tipo = request_by_api(regulator)
    
    regulator.logger.add_event(event_tipo)
    
    gen_message(regulator)
    
    send_messages(regulator)
    
    export_log(regulator)
```