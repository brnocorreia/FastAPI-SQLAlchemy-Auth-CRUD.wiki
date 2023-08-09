### MongoDB Connection

Possui duas classes responsáveis por coisas distintas e que uma delas depende da outra. De modo geral, realiza a inicialização da conexão com o banco de dados através das variáveis de ambiente e cria funções para busca de informações e criação de documentos no DB. A primeira classe **class MongoDBFactory** é responsável pela conexão com o DB e retorna um client através da função **def get_database(self, db_name).**

A segunda classe **class MongoDBConnection** executa ações de query e inserção no banco de dados e depende inicialmente de uma instância da MongoDBFactory para estabelecer qual banco de dados será executado as ações. Possui duas funções de get **def get_companys(self, query={})** e **get_system(self, query={})**, que retornam as empresas cadastradas no banco de dados e seus respectivos sistemas.

- [Documentação MongoDB](https://www.mongodb.com/docs/drivers/python/)
- [Vídeo Tutorial](https://www.youtube.com/watch?v=NAupoo2_YOQ)

**Usos: Regulator, Functions e Collects**

Exemplo de conexão com o MongoDB no código:
- MongoDBFactory
```
class MongoDBFactory:
    
    def __init__(self):
        load_dotenv()
        
        self.host = os.getenv('DB_HOST')
        self.port = int(os.getenv('DB_PORT'))
        self.username = os.getenv('DB_USER')
        self.password = os.getenv('DB_PASS')
        self.client = pymongo.MongoClient(
            self.host,
            self.port,
            username=self.username,
            password=self.password,
            authSource="Api",
            authMechanism="SCRAM-SHA-256"
        )

    def get_database(self, db_name):
        return self.client[db_name]
```
- MongoDBConnection
```
class MongoDBConnection:
    def __init__(self, db_name):
        self.factory = MongoDBFactory()
        self.db = self.factory.get_database(db_name)

    @Event
    def get_companys(self, query={}):
        collection = self.db['empresas']
        event = {'code': 200, 'data': collection.find(query, {'_id': 0})}
        return event
    
    @Event
    def get_system(self):
        collection = self.db['sistemas']
        event = {'code': 200, 'data': collection.find()}
        return event
```