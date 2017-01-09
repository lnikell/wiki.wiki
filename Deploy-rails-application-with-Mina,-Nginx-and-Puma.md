### What's Mina?
Mina is the tool for deploy like Capistrano. The big advantage of using Mina is speed. Mina works really fast because it's a deploy Bash script generator. It generates an entire procedure as a Bash script and runs it remotely in the server.Also, it supports smart command execution, so if you did not change assets(CSS, JS, images) it will not execute assets precompile and same for migrations.

- [Github](https://github.com/mina-deploy/mina)
- [Mina vs. Capistrano](https://infinum.co/the-capsized-eight/faster-web-application-deployments-using-mina-instead-of-capistrano)

### Setup Mina

Let's take a look at Mina setup with Puma. At first, you need to add Mina and mina-puma in Gemfile at development section.  Mina changed maintainer, so new repository is [here](https://github.com/untitledkingdom/mina-puma) so it will be better to install it from Git.

```
gem 'mina', require: false
gem 'mina-puma', require: false,  github: 'untitledkingdom/mina-puma'
```

Add puma gem to the global section if you are using Rails less than 5 version.

Then let's install gems and execute initial mina command for generating config/deploy.rb file.

```
bundle
mina init
```

For Mina 1.0.0 you can find the example of default config [here](https://gist.github.com/lnikell/045b17b4105c66a1478895fc13b68df4). The full config with that configuration you can find [here](https://gist.github.com/lnikell/1fdf4cb97b3a2cabc3e6438106159cea).

### Detailed explanations of Mina deploy file.
```ruby
set :domain, 'yourdomain.ru'
```

Set your domain or ip address of the remote server.

```ruby
set :deploy_to, 'path/to/directory'
```

Set the folder of the remote server where Mina will deploy your application

```ruby
set :repository, 'git@...'
```

Set link to the repository. Example: git@bitbucket.pixelpoint/myapp.git

```ruby
set :branch, 'master'
```

Set name of a branch you plan to deploy, be default master.

```ruby
set :shared_dirs, fetch(:shared_dirs, []).push('log', 'tmp/pids', 'tmp/sockets', 'public/uploads')
set :shared_files, fetch(:shared_files, []).push('config/database.yml', 'config/secrets.yml', 'config/puma.rb')
```

Fill the name of files and directories which will be symlinks to the shared directory. All folders will be created automatically ``on mina setup``. Don't forget to add path to the uploads folder if you are using dragonfly or carrierwave otherwise you will lose your uploads on each deploy.

```ruby
set :user, 'username' 
```

Username of ssh user for access to the remote server

```ruby
set :application_name, 'MyApplication'
```
Not required field, using to set application name for recognition.

```ruby
task :environment do
  invoke :'rvm:use', 'ruby-2.4.0@default'
end
```

Set ruby version. If you have RVM installed globaly you also need to set rvm path like ``set :rvm_use_path, '/usr/local/rvm/scripts/rvm'``. You can find rvm location by ``rvm info`` command.

```ruby
task :setup do
  command %[touch "#{fetch(:shared_path)}/config/database.yml"]
  command %[touch "#{fetch(:shared_path)}/config/secrets.yml"]
  command %[touch "#{fetch(:shared_path)}/config/puma.rb"]
  comment "Be sure to edit '#{fetch(:shared_path)}/config/database.yml', 'secrets.yml' and puma.rb."
end
```

By default mina will create all folders mentioned at ``shared_dirs`` and ``shared_files``, but you can add in setup section auto creation of empty files and fill them later.

After these actions you are ready to run mina setup for prepare all necessary file structure at the remote server.

Your deploy section in deploy.rb should look like this
```ruby
task :deploy do
  deploy do
    comment "Deploying #{fetch(:application_name)} to #{fetch(:domain)}:#{fetch(:deploy_to)}"
    invoke :'git:clone'
    invoke :'deploy:link_shared_paths'
    invoke :'rvm:load_env_vars'
    invoke :'bundle:install'
    invoke :'rails:db_migrate'
    command %{#{fetch(:rails)} db:seed}
    invoke :'rails:assets_precompile'
    invoke :'deploy:cleanup'

    on :launch do
      invoke :'puma:phased_restart'
    end
  end
end
```

### Setup Puma
Create or fill ``puma.rb`` file in config folder.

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

You have to point path to pumactl.sock at ``activate_control_app``  otherwise mina puma:stop and restart will not work.

###Fill database.yml and secrets.yml
Go to shared folder and make sure that you fill these two files.

### Setup nginx
Create file myapp.conf in ``/nginx/etc/conf.d`` folder with similiar content

```ruby
upstream mysite {
  server unix:///home/admin/mysite/shared/tmp/sockets/puma.sock fail_timeout=0;
}

server {
  listen 80;
  listen [::]:80;

  server_name mysite.com;
  root /home/admin/mysite/current/public;

  location ~ ^/assets/ {
    expires max;
    gzip_static on;
    gzip_vary on;
    add_header Cache-Control public;
    break;
  }


  location / {
    proxy_pass http://mysite;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

  location ~ ^/(500|404|422).html {
    root /home/admin/mysite/current/public;
  }

  error_page 500 502 503 504 /500.html;
  error_page 404 /404.html;
  error_page 422 /422.html;

  client_max_body_size 4G;
  keepalive_timeout 10;
}
```

### Generate ssh keys
Generate new ssh keys on your server by using that command ssh-keygen and then export it to deploys keys of your github/bitbucket project.

### Mission Completed
That's all. Now you ready to deploy your application, so run ``mina deploy`` if you have already executed ``mina setup`` and wait.

### Troubleshooting
If you have problems on git clone, check that you exported ssh pub key to your repository and try to clone repository directly from the server.

Use mina puma:start on first launch instead of phased_restart.

### Useful links:
[Mina and multi-stages](https://github.com/mina-deploy/mina/blob/2608e50049cf21b1425c8bb7c3e5dd0e964b725f/docs/cookbook.md) 