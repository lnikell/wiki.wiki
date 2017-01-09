### Что такое Mina?

Mina - это инструмент деплоя аналогичный capistrano. Преимущества Mina, это скорость. Скорость достигается за счёт того, что Mina формирует shell-скрипт и выполняет его в рамках одного соединения, в отличие от capistrano, которая создаёт отдельное ssh-соединение для каждой задачи.
Еще одной особенностью является умное выполнение команд. При добавлении нового гема и повторном деплое, не будет вызываться assets:precompile и db:migrate.

* [GitHub](https://github.com/mina-deploy/mina)
* [Сравнение производительности Mina vs Capistrano](https://infinum.co/the-capsized-eight/articles/faster-web-application-deployments-using-mina-instead-of-capistrano)

### Настройка mina

Рассмотрим настройку mina вместе с puma и nginx.
Добавляем гемы mina и mina-puma в Gemfile секцию **development**. У mina-puma сменился maintainer, так что пока-что актуальную версию лучше брать из гита.

```ruby
gem 'mina', require: false
gem 'mina-puma', require: false,  github: 'untitledkingdom/mina-puma'
```

А также ``gem 'puma'`` в глобальную секцию, если вы используйте Rails меньше 5й версии.

Затем выполняем установку гемов и инициализацию базового конфига mina ``config/deploy.rb``.

```sh
bundle
mina init
```

В версии Mina 1.0.0 базовый конфиг можно найти по [ссылке](https://gist.github.com/lnikell/045b17b4105c66a1478895fc13b68df4). Полный конфиг с использованием puma [тут](https://gist.github.com/lnikell/1fdf4cb97b3a2cabc3e6438106159cea).  

### Подробное описание строчек в конфиге mina.
```ruby
set :domain, 'yourdomain.ru'
```
Указываем домен или ip адрес удаленного сервера.

```ruby
set :deploy_to, 'path/to/directory'
```

Путь до папки в которой будет хранится структура папок необходимая для деплоя приложения. Пример /home/vagrant/myapp

```ruby
set :repository, 'git@...'
```
Репозиторий для клонирования. Пример: git@bitbucket.org:mystand/myapp.git

```ruby
set :branch, 'master'
```

Установка git branch

```ruby
set :shared_dirs, fetch(:shared_dirs, []).push('log', 'tmp/pids', 'tmp/sockets', 'public/uploads')
set :shared_files, fetch(:shared_files, []).push('config/database.yml', 'config/secrets.yml', 'config/puma.rb')
```
Прописываем пути до файлов/папок которые будут симлинками до соответствующих файлов и папок в shared папке. Незабываем указывать в данном списке путь до папки с uploads, иначе все загруженные файлы будут убиваться при каждом деплое.

```ruby
set :user, 'username' 
```
Пользователь под которым будет осуществляться ssh соединение.

```ruby
task :environment do
  invoke :'rvm:use', 'ruby-2.3.0@default'
end
```
Прописываем версию ruby которая будет использоваться rvm. Если RVM установлено глобально, то вам необходимо задать путь до rvm с помощью строчки ``set :rvm_use_path, '/usr/local/rvm/scripts/rvm'``. Посмотреть местоположение rvm можно командой ``rvm info`` 

```ruby
task :setup do
  command %[touch "#{fetch(:shared_path)}/config/database.yml"]
  command %[touch "#{fetch(:shared_path)}/config/secrets.yml"]
  command %[touch "#{fetch(:shared_path)}/config/puma.rb"]
  comment "Be sure to edit '#{fetch(:shared_path)}/config/database.yml', 'secrets.yml' and puma.rb."
end
```
По-умолчанию мина создаст все папки используемые в путях shared_dirs и shared_files. В блоке setup вы можете добавить создание пустых файлов для дальнейшего заполнения их конфигами представлеными ниже. 
После заполнения файла выполняем ``mina setup`` для настройки всей необходимой инфраструктуры.

```ruby
task :deploy do
  deploy do
    comment "Deploying #{fetch(:application_name)} to #{fetch(:domain)}:#{fetch(:deploy_to)}"
    invoke :'git:clone'
    invoke :'deploy:link_shared_paths'
    invoke :'bundle:install'
    invoke :'rails:db_migrate'
    invoke :'rails:assets_precompile'
    invoke :'deploy:cleanup'

    on :launch do
      invoke :'puma:phased_restart'
    end
  end
end
```

Последовательность команд деплоя. Клонирование проекта, линковка shared путей, установка гемов, миграции, прекомпайл, рестарт пумы.


### Конфигурация puma
Необходимо создать на сервере файл config/puma.rb со следующими строчками
```ruby
environment "production"

bind  "unix:///{path_to_your_app}/shared/tmp/sockets/puma.sock"
pidfile "/{path_to_your_app}/shared/tmp/pids/puma.pid"
state_path "/{path_to_your_app}/shared/tmp/sockets/puma.state"
directory "/{path_to_your_app}/current"

workers 2
threads 1,2

daemonize true

activate_control_app 'unix:///{path_to_your_app}/shared/tmp/sockets/pumactl.sock'

prune_bundler

```
Обязательно указываем activate_control_app, иначе не будет работать puma:stop и соотвественно puma:restart

### Создаем shared files с конфигурацией
Заполняем конфиги в database.yml, secrets.yml в shared папке

### Настройка nginx
Создаем файл с названием нашего проекта в /etc/nginx/sites-available/{project_name}. #TODO добавить в конфиг gzip и убрать sites-available

```ruby
upstream trubnik {
  server unix:///{path_to_your_directory}/shared/tmp/sockets/puma.sock;
}

server {
  listen 80;
  listen [::]:80 ipv6only=on;

  root {path_to_your_directory}/current/public;

  server_name yourdomain.ru;

  location / {
    proxy_pass http://{upstream_name};
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

  location ~* ^/assets/ {
    # Per RFC2616 - 1 year maximum expiry
    expires 1y;
    add_header Cache-Control public;

    # Some browsers still send conditional-GET requests if there's a
    # Last-Modified header or an ETag header even if they haven't
    # reached the expiry date sent in the Expires header.
    add_header Last-Modified "";
    add_header ETag "";
    break;
  }
}
```

Создаем symlink в sites-enabled и перезапускаем nginx

```sh
sudo ln -sf /etc/nginx/sites-available/{project_name} /etc/nginx/sites-enabled/{project_name}
sudo service nginx restart
```

### Первичная настройка

```shell
mina setup
```

### Деплой

```shell
mina deploy
```
В случае возникновения ошибки клонирования репозитория. Попробуйте склонировать репозиторий по ssh. Ошибка возникает при отсутствие на сервере в known_host удаленного репозитория.

# Привязываем домен к серверу
В нашем случае мы используем reggi.ru. Заходим в профиль - Мои домены - mystand.ru - Вкладка ручное управление зоной. Добавляем в раздел A(address record) название поддомена и ip адрес сервера.

# Работа с несколькими окружениями

Для работы с несколькими окружения для mina можно установить gem [mina-multistage](https://github.com/endoze/mina-multistage).

Добавляем гем в девелопмент секцию
```ruby
gem 'mina-multistage', require: false 
```

Выполняем ``bundle``

Подключаем `mina-multistage` **в конце `deploy.rb`** или после установки переменных, которые собираетесь переопределять для разных стейджингов.

```ruby
...

task setup: :environment do
  ...
end

desc 'Deploys the current version to the server.'
task deploy: :environment do
  ...
end

...
require 'mina/multistage'
```

Выполняем `mina multistage:init`

На выходе получим дефолтные `config/deploy/production.rb` и `config/deploy/staging.rb`
Переносим в них отличающиеся конфиги из `deploy.rb` и всё.

Обращаю внимания что при наличии двух разных enviroments для `staging` и `production` сервера обязательно указываем для `staing.rb`

```
set :puma_env, 'staging'
```

Деплой определённого окружения

```shell
mina staging deploy
mina production deploy
```