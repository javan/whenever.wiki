If you're using bundler with your project you are going to want to override the rake job type in your schedule.rb to use **bundle exec rake**.

schedule.rb:

`job_type :rake, "cd :path && RAILS_ENV=:environment bundle exec rake :task :output"`