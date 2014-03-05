# Disable Registration

This can be done via an environment variable or by creating and editing config/fulcrum.rb
## Environment variable
This is the best solution for Heroku deployments
```
DISABLE_REGISTRATION=1
```

## config/fulcrum.rb

Copy config/fulcrum.example.rb to config/fulcrum.rb and edit it.