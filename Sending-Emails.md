### Gotchas

If your cron reports errors like this:

> A sender (Return-Path, Sender or From) required to send a message (ArgumentError)

You might have to specify _return_path_ and _sender_ in your mailer, even if you have your production environment configuration to send through an account like GMail.

```
default from: "Your Name <your.name@example.com>",
        return_path: 'your.name@example.com',
        sender: 'your.name@example.com'
```

In the context of a mailer:

```ruby
class YourMailer < ActionMailer::Base
  helper :application
  default from: "Your Name <your.name@example.com>",
          return_path: 'your.name@example.com',
          sender: 'your.name@example.com'

  def your_mailer_email
    # your mailer logic
  end
end

```