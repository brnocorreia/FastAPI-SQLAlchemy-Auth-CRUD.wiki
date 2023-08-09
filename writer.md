## Writer

Funções simples com o intuito de ler e escrever arquivos .txt para gerenciamento de quando a aplicação rodou pela última vez e evitar sobrecarga de requisições em APIs com limite baixo (ex.: Colibri, são 3 requisições a cada 30 minutos). Armazena os arquivos no mesmo diretório do projeto de forma temporária.

**Usos: Functions**

Exemplo de definição do writer no código:
```
class Writer:
  
  def gather(self, filename):
    with open(f'{filename}.txt', 'a', encoding='utf-8') as file:
      file.close()
    
    with open(f'{filename}.txt', 'r', encoding='utf-8') as file:
      return file.readline()
  
  def write(self, text, filename):
    with open(f'{filename}.txt', 'a', encoding='utf-8') as file:
      file.truncate(0)
      file.write(str(text))
```