## Используемые библиотеки  
Библиотека `cutlify`  - позволяет считывать данные с response в формате curl, которую потом можно использовать например через запрос в Postman  
Установить через poetry и далее вызвать в файле 
`from curlify import to_curl`  
И можно использовать эти данные добавив в allure report  

Пример использования в коде  
```python
def post_reqres(url, **kwargs):
    with step(f"POST {url}"):
        response = requests.post(url=url, **kwargs)
        curl = to_curl(response.request)
        allure.attach(body=curl, name="curl", attachment_type=allure.attachment_type.TEXT, extension='txt')
        return response
```  
Так же можно получить ответ в виде json файла, для этого используем библиотеку `json` и функцию `json.dumps`, где `indent` - это количество отступов в json схеме  
```python
allure.attach(body=json.dumps(response.json(), indent=4), name="response",
                      attachment_type=allure.attachment_type.JSON, extension='json')
```  
## Логирование консоли  
Нужно добавить в конфигурационный файл следующие параметры в файл `pyrest.ini`:  
```
[pytest]
log_cli = 1
log_level = INFO
```  
Для файла `pyproject.toml` прописывается следующим образом  
```python
[tool.pytest.ini_options]
log_cli = true
log_cli_level = "INFO"
```  
### Примечание  
Тк мы указали в конфигурационном файле уровень - INFO а в файле далее `logging.debug` - он ниже `INFO` то выводиться усеченная информация.
Если хочется чтобы выводилась вся инфа то надо ставить уровень `log_cli_level = "DEBUG"`  
Так можем регулировать печать тех логов которые нужны через файлы `pytest.ini` или `pyproject.toml`  
Уровни логирования:  
1. ERROR
2. WARNING  
3. INFO  
4. DEBUG  
5. CRITICAL  

И далее это так же добавляется в код:  
```python
logging.debug(to_curl(response.request))
logging.info(f'status code: {response.status_code}')
```  
Как вариант когда надо подробный log file можно выводить в лог всю информацию:  
```python
logging.info(to_curl(response.request))
```  


[Хороший разбор по log-cli](https://stackoverflow.com/questions/4673373/logging-within-pytest-tests)  

Итоговый файл с логированием и включением в отчет allure может выглядеть следующим образом:  
```python
import json
import logging

import allure
import requests
from allure_commons._allure import step
from curlify import to_curl


def post_reqres(url, **kwargs):
    with step(f"POST {url}"):
        response = requests.post(url=url, **kwargs)
        curl = to_curl(response.request)
        logging.debug(to_curl(response.request))
        logging.info(f'status code: {response.status_code}')
        allure.attach(body=curl, name="curl", attachment_type=allure.attachment_type.TEXT, extension='txt')
        allure.attach(body=json.dumps(response.json(), indent=4), name="response",
                      attachment_type=allure.attachment_type.JSON, extension='json')
        return response


def get_reqres(url, **kwargs):
    with step(f"GET {url}"):
        response = requests.get(url=url, **kwargs)
        curl = to_curl(response.request)
        logging.info(to_curl(response.request))
        logging.info(f'status code: {response.status_code}')
        allure.attach(body=curl, name="curl", attachment_type=allure.attachment_type.TEXT, extension='txt')
        allure.attach(body=json.dumps(response.json(), indent=4), name="response",
                      attachment_type=allure.attachment_type.JSON, extension='json')
        return response
```  
