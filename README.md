# Docker — PostgreSQL

## Запуск

```bash
docker compose up -d
Приложение доступно по адресу: http://localhost:9999/api/cards.

Время тестирования
Время, затраченное на ручное тестирование (минут): 15

Время, затраченное на автоматизацию (минут): 45
## Ответ приложения

При запросе `http://localhost:9999/api/cards` возвращается JSON со списком карт:

```json
[
  {"id":1,"name":"Альфа-Карта Premium","description":"Альфа-Карта вернёт ваши деньги","imageUrl":"/alfa-card-premium.png"},
  {"id":2,"name":"Alfa Travel Premium","description":"Самая выгодная карта для путешествий","imageUrl":"/alfa-card-travel.png"},
  {"id":3,"name":"CashBack Premium","description":"Заправь свою карту. Кэшбэк на АЗС, в кафе и ресторанах","imageUrl":"/alfa-card-cashback.png"}
]