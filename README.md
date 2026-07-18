# Локальный стенд TeamCity, TeamCity Agent и Nexus

Это руководство описывает полное восстановление учебного стенда для задания Netology «TeamCity» на локальном компьютере с Windows, Vagrant и VirtualBox.

В результате будут созданы три виртуальные машины:

| VM | IP | Назначение | Доступ |
|---|---|---|---|
| `vm11` | `192.168.33.111` | TeamCity Server | <http://192.168.33.111:8111> |
| `vm12` | `192.168.33.112` | TeamCity Agent | Через страницу Agents в TeamCity |
| `vm13` | `192.168.33.113` | Nexus Repository | <http://192.168.33.113:8081> |

## Домашнее задание

Полное условие домашнего задания Netology:

<https://github.com/netology-code/mnt-homeworks/blob/MNT-video/09-ci-05-teamcity/README.md>

Исходный каталог `infrastructure`:

<https://github.com/netology-code/mnt-homeworks/tree/MNT-video/09-ci-05-teamcity/infrastructure>

## 1. Архитектура стенда

```text
Windows host
│
├── vm11 — Ubuntu 22.04 — Docker — TeamCity Server :8111
│                                  ▲
│                                  │ SERVER_URL
├── vm12 — Ubuntu 22.04 — Docker — TeamCity Agent
│
└── vm13 — Ubuntu 22.04 — systemd — Nexus OSS :8081
                              ▲
                              │ Ansible playbook (local connection)
                              └── /vagrant/mnt-homeworks/...
```

VirtualBox создаёт NAT-интерфейс для выхода VM в интернет и host-only-интерфейс с постоянным адресом `192.168.33.x`. Каталог проекта Windows автоматически монтируется в гостевые системы как `/vagrant`.

## 2. Требования к компьютеру

Необходимо установить:

- Windows 10 или Windows 11;
- Git;
- OpenSSH Client;
- Oracle VirtualBox;
- HashiCorp Vagrant;
- PowerShell.

В текущем стенде использовались:

- VirtualBox `7.2.4`;
- Vagrant `2.4.9`;
- box `bento/ubuntu-22.04`, версия `202309.08.0`.

Каждая VM получает 8 ГБ RAM и 4 CPU. При одновременном запуске требуется до 24 ГБ RAM и 12 виртуальных CPU. Если компьютер имеет меньше 32 ГБ RAM, рекомендуется уменьшить ресурсы в `Vagrantfile`, например до 4 ГБ и 2 CPU на VM.

### Проверка установленных версий

```powershell
vagrant --version
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
git --version
ssh -V
```

### Несовместимость Vagrant и VirtualBox

Vagrant 2.4.3 не поддерживает VirtualBox 7.2. При такой комбинации появляется сообщение:

```text
The provider 'virtualbox' ... isn't usable
VirtualBox installed that is not supported by this version of Vagrant
```

Обновите Vagrant из PowerShell, запущенного от имени администратора:

```powershell
winget upgrade --id Hashicorp.Vagrant --exact
```

После обновления закройте и снова откройте терминал:

```powershell
vagrant --version
```

В данном рабочем каталоге также сохранена локально извлечённая версия Vagrant 2.4.9:

```powershell
$vagrant = "E:\Students-netology\.tools\vagrant-2.4.9\Vagrant\bin\vagrant.exe"
& $vagrant --version
```

На другом компьютере предпочтительна обычная системная установка актуального Vagrant.

## 3. Создание SSH-ключа

В стенде используется отдельная пара ключей `id_rsa_meta`.

```powershell
ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\.ssh\id_rsa_meta"
```

Будут созданы:

- приватный ключ: `C:\Users\<пользователь>\.ssh\id_rsa_meta`;
- публичный ключ: `C:\Users\<пользователь>\.ssh\id_rsa_meta.pub`.

Приватный ключ нельзя добавлять в Git, отправлять другим людям или вставлять в `Vagrantfile`.

Проверка fingerprint:

```powershell
ssh-keygen -lf "$env:USERPROFILE\.ssh\id_rsa_meta.pub"
```

## 4. Конфигурация Vagrant

Актуальная конфигурация находится в [Vagrantfile](./Vagrantfile). Она:

1. читает публичный ключ из `~/.ssh/id_rsa_meta.pub`;
2. создаёт правило `NOPASSWD` для пользователя `vagrant`;
3. описывает три VM через один общий цикл;
4. назначает постоянные IP;
5. добавляет публичный ключ пользователям `vagrant` и `root`;
6. обновляет пакеты Ubuntu при provisioning.

Ключ читается с компьютера пользователя:

```ruby
ssh_pub_key_path = File.expand_path("~/.ssh/id_rsa_meta.pub")
ssh_pub_key = File.read(ssh_pub_key_path).strip
```

Машины описаны компактной таблицей:

```ruby
machines = {
  "vm11" => "192.168.33.111",
  "vm12" => "192.168.33.112",
  "vm13" => "192.168.33.113"
}
```

### NOPASSWD

Provisioner создаёт `/etc/sudoers.d/99-vagrant-nopasswd`:

```sudoers
vagrant ALL=(ALL) NOPASSWD: ALL
```

Права файла должны быть `0440`, а синтаксис обязательно проверяется через `visudo -cf`.

### Валидация Vagrantfile

```powershell
cd E:\Students-netology
vagrant validate
```

Ожидаемый результат:

```text
Vagrantfile validated successfully.
```

## 5. Запуск виртуальных машин

Первый запуск:

```powershell
cd E:\Students-netology
vagrant up vm11 vm12 vm13 --provider=virtualbox
```

Проверка:

```powershell
vagrant status
```

Ожидается состояние `running` для всех VM.

Provisioning выполняет полный `apt upgrade` и может занять продолжительное время. Не прерывайте VM во время работы `apt`/`dpkg`.

Полезные команды:

```powershell
vagrant halt                         # корректно остановить все VM
vagrant up --no-provision            # запустить без повторного apt upgrade
vagrant reload vm11 --no-provision   # перезагрузить одну VM
vagrant provision vm11               # повторить provisioning
```

## 6. Подключение по SSH

Поскольку приватный ключ имеет нестандартное имя, SSH не всегда выбирает его автоматически. Явная команда:

```powershell
ssh -i ~/.ssh/id_rsa_meta -o IdentitiesOnly=yes vagrant@192.168.33.111
ssh -i ~/.ssh/id_rsa_meta -o IdentitiesOnly=yes vagrant@192.168.33.112
ssh -i ~/.ssh/id_rsa_meta -o IdentitiesOnly=yes vagrant@192.168.33.113
```

Если выполнить только `ssh vagrant@192.168.33.111`, SSH может запросить пароль. Это не означает, что ключ на сервере отсутствует: клиент просто не выбрал `id_rsa_meta`.

Для коротких команд добавьте в `C:\Users\<пользователь>\.ssh\config`:

```sshconfig
Host vm11
    HostName 192.168.33.111
    User vagrant
    IdentityFile ~/.ssh/id_rsa_meta
    IdentitiesOnly yes

Host vm12
    HostName 192.168.33.112
    User vagrant
    IdentityFile ~/.ssh/id_rsa_meta
    IdentitiesOnly yes

Host vm13
    HostName 192.168.33.113
    User vagrant
    IdentityFile ~/.ssh/id_rsa_meta
    IdentitiesOnly yes
```

После этого:

```powershell
ssh vm11
ssh vm12
ssh vm13
```

Проверка `NOPASSWD` внутри VM:

```bash
sudo -n whoami
sudo -n -l
```

Первая команда должна вывести `root` без запроса пароля.

## 7. Клонирование учебного репозитория

На Windows-хосте:

```powershell
cd E:\Students-netology
git clone --branch MNT-video --single-branch `
  https://github.com/netology-code/mnt-homeworks.git `
  mnt-homeworks
```

Нужный каталог исходного учебного репозитория:

```text
mnt-homeworks/09-ci-05-teamcity/infrastructure
```

Благодаря synced folder он доступен внутри VM как:

```text
/vagrant/mnt-homeworks/09-ci-05-teamcity/infrastructure
```

Готовая самодостаточная версия Ansible-конфигурации из этого проекта находится
в каталоге `ansible` и доступна внутри VM как `/vagrant/ansible`.

## 8. Установка TeamCity Server на vm11

Подключитесь к `vm11`:

```powershell
ssh vm11
```

Установите Docker:

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y docker.io
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
```

Создайте постоянные Docker volumes:

```bash
sudo docker volume create teamcity-server-datadir
sudo docker volume create teamcity-server-logs
```

Скачайте образ отдельно. Это упрощает диагностику и не теряет прогресс при разрыве SSH:

```bash
sudo docker pull jetbrains/teamcity-server:latest
```

Запустите сервер:

```bash
sudo docker run -d \
  --name teamcity-server \
  --restart unless-stopped \
  -p 8111:8111 \
  -v teamcity-server-datadir:/data/teamcity_server/datadir \
  -v teamcity-server-logs:/opt/teamcity/logs \
  jetbrains/teamcity-server:latest
```

Проверки:

```bash
sudo docker ps
sudo docker logs -f teamcity-server
curl -I http://localhost:8111
```

С компьютера Windows откройте:

<http://192.168.33.111:8111>

### Первоначальная настройка TeamCity

При первом запуске TeamCity может возвращать HTTP `503`. Если в логах есть строка `Startup confirmation is required`, это ожидаемое состояние.

В браузере необходимо:

1. подтвердить запуск;
2. выбрать встроенную БД для учебного стенда;
3. дождаться инициализации базы;
4. принять лицензионное соглашение;
5. создать учётную запись администратора.

Пока этот этап не выполнен, агент будет сообщать `TeamCity Server is starting` и повторять регистрацию.

## 9. Установка TeamCity Agent на vm12

Подключитесь к `vm12` и установите Docker:

```powershell
ssh vm12
```

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y docker.io
sudo systemctl enable --now docker
```

Создайте volume и скачайте образ:

```bash
sudo docker volume create teamcity-agent-conf
sudo docker pull jetbrains/teamcity-agent:latest
```

Запустите агент, указав адрес `vm11`:

```bash
sudo docker run -d \
  --name teamcity-agent \
  --restart unless-stopped \
  -e SERVER_URL=http://192.168.33.111:8111 \
  -v teamcity-agent-conf:/data/teamcity_agent/conf \
  jetbrains/teamcity-agent:latest
```

Проверки:

```bash
sudo docker ps
sudo docker logs -f teamcity-agent
```

У агента нет отдельного веб-интерфейса. После завершения первоначальной настройки сервера откройте:

- <http://192.168.33.111:8111/agents.html>;
- вкладку `Unauthorized`;
- выберите агент и нажмите `Authorize`.

Если агент не появляется, проверьте из `vm12`:

```bash
curl -I http://192.168.33.111:8111
sudo docker inspect teamcity-agent | grep SERVER_URL
sudo docker logs --tail 100 teamcity-agent
```

## 10. Подготовка плейбука Nexus для Ubuntu

Исходный плейбук рассчитан на RHEL/CentOS и устанавливает пакеты:

```yaml
name: [java-1.8.0-openjdk, java-1.8.0-openjdk-devel]
```

На Ubuntu используется минимальная OS-aware адаптация в [site.yml](./mnt-homeworks/09-ci-05-teamcity/infrastructure/site.yml):

```yaml
name: "{{ ['openjdk-8-jdk'] if ansible_os_family == 'Debian' else ['java-1.8.0-openjdk', 'java-1.8.0-openjdk-devel'] }}"
```

Поскольку Ansible запускается непосредственно на `vm13`, inventory использует local connection. Файл [hosts.yml](./mnt-homeworks/09-ci-05-teamcity/infrastructure/inventory/cicd/hosts.yml):

```yaml
all:
  hosts:
    nexus-01:
      ansible_host: localhost
      ansible_connection: local
  children:
    nexus:
      hosts:
        nexus-01:
  vars:
    ansible_user: vagrant
```

Это исключает необходимость копировать приватный SSH-ключ внутрь VM.

## 11. Запуск плейбука Nexus на vm13

Подключитесь к `vm13`:

```powershell
ssh vm13
```

Установите Ansible и ACL:

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y ansible acl
```

Запустите самодостаточный плейбук из каталога проекта:

```bash
cd /vagrant/ansible
ANSIBLE_CONFIG=/vagrant/ansible/ansible.cfg ansible-playbook site.yml
```

Переменная `ANSIBLE_CONFIG` указана явно, потому что Ansible по соображениям
безопасности игнорирует конфигурационный файл в world-writable каталоге
VirtualBox `/vagrant`. Альтернативный запуск без использования `ansible.cfg`:

```bash
cd /vagrant/ansible
ansible-playbook -i inventory/hosts.yml site.yml
```

Успешный результат заканчивается примерно так:

```text
PLAY RECAP
nexus-01 : ok=17 changed=15 unreachable=0 failed=0
```

Плейбук:

- создаёт пользователя и группу `nexus`;
- устанавливает OpenJDK 8;
- скачивает Nexus OSS `3.14.0-04`;
- создаёт каталоги и конфигурацию;
- создаёт и включает systemd unit `nexus.service`;
- запускает Nexus;
- ожидает открытия порта `8081`.

Проверки:

```bash
sudo systemctl status nexus --no-pager
sudo journalctl -u nexus -n 100 --no-pager
ss -lntp | grep 8081
curl -I http://localhost:8081
```

С Windows откройте:

<http://192.168.33.113:8081>

Не фиксируйте пароль Nexus в документации или Git. Получайте/меняйте его согласно экрану входа и файлам конкретной установленной версии.

## 12. Итоговая проверка стенда

На Windows:

```powershell
vagrant status
curl.exe -I http://192.168.33.111:8111
curl.exe -I http://192.168.33.113:8081
```

Проверка VM и sudo:

```powershell
ssh vm11 "hostname; sudo -n whoami; sudo docker ps"
ssh vm12 "hostname; sudo -n whoami; sudo docker ps"
ssh vm13 "hostname; sudo -n whoami; systemctl is-active nexus"
```

Критерии готовности:

- `vagrant status` показывает три `running`;
- TeamCity открывается на порту `8111`;
- контейнер `teamcity-server` имеет статус `Up`;
- контейнер `teamcity-agent` имеет статус `Up`;
- после первичной настройки агент виден в TeamCity и авторизован;
- `nexus.service` имеет состояние `active`;
- Nexus возвращает HTTP 200 на порту `8081`.

## 13. Типичные проблемы и решения

### SSH требует пароль

Причина: SSH не выбрал ключ с нестандартным именем.

```powershell
ssh -i ~/.ssh/id_rsa_meta -o IdentitiesOnly=yes vagrant@192.168.33.111
```

Затем настройте `~/.ssh/config`, как описано выше.

### `No usable default provider could be found`

Проверьте наличие VirtualBox и совместимость его версии с Vagrant:

```powershell
vagrant --version
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
vagrant up vm11 --provider=virtualbox
```

### `dpkg was interrupted`

Не удаляйте lock-файлы вручную. Выполните внутри проблемной VM:

```bash
sudo env DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a dpkg --configure -a
sudo env DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a apt-get -f install -y
```

### `docker: invalid reference format`

При передаче многострочного shell-кода из Windows в Linux причиной могут быть окончания строк CRLF. Запускайте команды непосредственно в SSH-сеансе, используйте LF-файл или передавайте короткую однострочную команду.

### Docker pull зависает и VM не отвечает по SSH

TeamCity Server — крупный образ. При трёх VM по 8 ГБ Windows-хост может начать активно использовать swap.

1. Проверьте ping и состояние VirtualBox.
2. Не перезагружайте VM, пока есть прогресс и SSH отвечает.
3. Временно остановите другие VM:

   ```powershell
   vagrant halt vm12 vm13
   ```

4. Дождитесь `docker pull` на `vm11`.
5. Верните VM без повторного provisioning:

   ```powershell
   vagrant up vm12 vm13 --no-provision
   ```

Аппаратный reset допустим только когда VM длительное время не отдаёт SSH banner и не восстанавливается после освобождения ресурсов. После reset дождитесь запуска Docker и повторите `docker pull`: уже скачанные слои обычно используются из кеша.

### TeamCity отвечает HTTP 503

Проверьте:

```bash
sudo docker logs --tail 100 teamcity-server
```

Если есть `Startup confirmation is required`, откройте TeamCity в браузере и завершите первоначальную настройку. Это ожидаемое состояние нового сервера.

### Agent пишет `TeamCity Server is starting`

Сначала полностью настройте TeamCity Server. Агент автоматически повторяет подключение. После готовности сервера авторизуйте его на странице Agents.

### Nexus не запускается

```bash
sudo systemctl status nexus --no-pager -l
sudo journalctl -u nexus -n 200 --no-pager
java -version
sudo -u nexus test -w /home/nexus/sonatype-work/nexus3 && echo writable
```

Проверьте порт:

```bash
ss -lntp | grep 8081
```

## 14. Повторный запуск после перезагрузки компьютера

```powershell
cd E:\Students-netology
vagrant up --no-provision
vagrant status
```

Контейнеры TeamCity созданы с `--restart unless-stopped`, а Nexus включён через systemd. Поэтому после загрузки VM сервисы должны стартовать автоматически.

Проверка:

```powershell
curl.exe -I http://192.168.33.111:8111
curl.exe -I http://192.168.33.113:8081
```

## 15. Полное удаление и восстановление

Удаление уничтожает VM и все данные внутри них:

```powershell
vagrant destroy vm11 vm12 vm13
```

Для восстановления:

1. убедитесь, что `~/.ssh/id_rsa_meta.pub` существует;
2. выполните `vagrant validate`;
3. запустите `vagrant up`;
4. установите Docker на `vm11` и `vm12`;
5. создайте volumes и контейнеры TeamCity;
6. установите Ansible на `vm13`;
7. запустите Nexus playbook;
8. завершите настройку TeamCity и авторизуйте агент.

Перед `vagrant destroy` экспортируйте или сохраните необходимые данные из Docker volumes и `/home/nexus`.

## 16. Текущее состояние, проверенное при создании документа

- `vm11`, `vm12`, `vm13`: `running`;
- `sudo -n`: работает на всех VM;
- Docker: `active` на `vm11` и `vm12`;
- Nexus: `active` на `vm13`, HTTP 200;
- TeamCity: контейнер запущен, сервер ожидает завершения первоначальной настройки и поэтому возвращает HTTP 503.

После завершения настройки TeamCity последний пункт должен измениться на HTTP 200, а агент появиться в списке Unauthorized/Agents.
