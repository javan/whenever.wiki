<notextile>
In your schedule.rb file you can specify the redirection options for your commands at a global or command level by setting the 'output' variable.  
This example is global level:

```ruby
  # adds ">> /path/to/file.log 2>&1" to all commands
  set :output, '/path/to/file.log'
```
and you should put this global level `set :output` above your job definition, otherwise it wouldn't work  
Example:  

```Ruby
# This works
set :output, {:error => '~/Desktop/z.error.log', :standard => '~/Desktop/z.standard.log'}

every 1.minute do
  command "python ~/Desktop/whe/config/z.py"
end
```


```Ruby
every 1.minute do
  command "python ~/Desktop/whe/config/z.py"
end

# This won't work
set :output, {:error => '~/Desktop/z.error.log', :standard => '~/Desktop/z.standard.log'}
```

<br />

`Rails.root` and `RAILS_ROOT` will be unavailable, however `Whenever.path` (or just `path`) will deliver the Rails root path in most cases. Alternatively, if you want to access environment or application config values, simply add

```ruby 
# makes Rails.root as well as other environment specific Rails.application.config values available
require File.expand_path(File.dirname(__FILE__) + "/environment")
``` 


Or you can STDOUT and STDERR separately,

```ruby
  # adds ">> cron.log 2> error.log" to all commands
  set :output, {:error => 'error.log', :standard => 'cron.log'}

  # adds ">> cron.log" to all commands
  set :output, {:standard => 'cron.log'}

  # adds "2> error.log" to all commands
  set :output, {:error => 'error.log'}
```

Additionally you can set these values at the command level,

```ruby
  every 3.hours do
    runner "MyModel.some_process", :output => 'cron.log'     
    rake "my:rake:task", :output => {:error => 'error.log', :standard => 'cron.log'}
    command "/usr/bin/cmd"
  end  
```

If you need to pipe output into a command, e.g. syslog (`logger`), use a lambda:

```ruby
set :output, lambda { "2>&1 | logger -t whenever_cron" }
```

In all cases you can if you explicitly set the value of any output to 'nil' it will add a redirect to /dev/null

```ruby
  # adds ">> /dev/null 2>&1" to all commands
  set :output, nil
  set :output, {:error => nil, :standard => nil}

  # adds ">> /dev/null" to all commands
  set :output, {:standard => nil}

  # adds "2> /dev/null" to all commands
  set :output, {:error => nil}
```

In Rails, to get log file into the logs directory you can use

```ruby
  set :output, "#{path}/logs/cron.log"
```


</notextile>