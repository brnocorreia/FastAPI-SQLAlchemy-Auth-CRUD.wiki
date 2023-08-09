### Regulator

O regulador é responsável por dois aspectos da execução da aplicação. A primeira delas é processar as datas (personalizado, últimos 7 dias, últimos 14 dias e etc) e o tipo de requisição (por empresa ou por API) que será feito. Existem funções específicas para processas as entradas do usuário (data, tipo e quais empresas) e transformar em informações válidas para as requisições. O segundo aspecto é endereçar os dados do request para o controller executar a construção da mensagem e adicionar as mensagens ao tópico do Kafka. Existe um regulador para cada sistema seguindo o padrão **def regulator_{sistema}(self, company, api, mode, host, endpoints)** que faz uma request para cada endpoint da aplicação.

**Usos: functions**

Exemplo do uso do Regulator no código:
```
class Regulator:
    def __init__(self, type='automatico') -> None:
        self.period = None
        self.type = type
        self.logger = Logger(type=self.type)
        self.connection = MongoDBConnection('Api')
        self.controller = Controller()
        self.producer = Producer()
        self.messages = []
        self.companies = []

    def selectTipo(self):
        typeselected = False
        while typeselected == False:
            try:
                type = int(input("Qual será o metódo de coleta?\n 1 - Por empresas \n 2 - Por api\n"))
                if not 1 <= type <= 2:
                    raise ValueError

                tipos = {
                    1: {"nome": "Por empresas", "funcao": "empresas"},
                    2: {"nome": "Por Api", "funcao": "api"}
                }

                tipo = tipos[type]["nome"]
                
                print(f"Tipo escolhido: {tipo}")
                typeselected = True
                return tipos[type]["funcao"]
```