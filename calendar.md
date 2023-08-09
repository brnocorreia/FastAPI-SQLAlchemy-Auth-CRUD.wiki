### Calendar

As funções do Calendar tem como papel principal gerenciar se as datas inputadas pelo usuário no CLI estão de acordo com os parâmetros aceitos pela aplicação, sejam eles a data (dia da semana) e o horário de coleta. Contém as funções de **def checkarHora, checkarMinuto, checkarDiaSemana, checkarDia, checkarData e setarData.**

**Usos: Regulator**

Exemplo de função na classe:

```
class Calendario:

    def checkarHora(self, horaEscolhida: int = 6):
        hora = datetime.now().hour
        if hora == horaEscolhida:
            return True
        else:
            return False

    def checkarMinuto(self):
        minuto = datetime.now().minute
        if 5 <= minuto <= 20 or 35 <= minuto <= 50:
            return True
        else:
            return False
```