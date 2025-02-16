# Инструкция по подключению к хранилищу

**Задача:** Связать локальное устройство с удаленным хранилищем для осуществления разметки

### Шаг 1: Скачать и установить CyberDuck
Первые пункты [Инструкции](https://cloud.ru/docs/s3e/ug/topics/quickstart.html#cyberduck)

### Шаг 2: Настроить CyberDuck
В настройках указать креды (из PrivateBin):
**"Tenant ID:Access Key ID"** : ...
**"SecretKey"** : ...
Далее нажмите Подключить.

### Шаг 3: Установить AWS CLI
```
sudo apt install awscli  # Linux
brew install awscli  # macOS
choco install awscli  # Windows
```

### Шаг 4: Настроить AWS CLI
В настройках указать креды (из PrivateBin):
```
aws configure
AWS Access Key ID [none]: ...
AWS Secret Access Key [none]: ...
Default region name [none]: ru-central-1
Default output format [none]: json
```
После подключения должно быть:
```
user@user:~$ aws s3 ls --endpoint-url https://s3.cloud.ru
0000-00-00 00:00:00 xyle-net
```