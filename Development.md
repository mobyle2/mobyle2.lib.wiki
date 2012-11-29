# Tips

## Travis status

https://api.travis-ci.org/repos/USERNAME/PROJECTNAME/builds

## Errbit logger

To configure a log handler with errbit, add [airbrakepy](https://github.com/pulseenergy/airbrakepy) to requirements and add to config file:


    [handler_errbitHandler]
    class=airbrakepy.logging.handlers.AirbrakeHandler
    level=DEBUG
    args=(api_key="xxx", environment="dev", component_name="mobyle", node_name="mytestserver", use_ssl=False, timeout_in_ms=3000, airbrake_url="http://localhost:3000/notifier_api/v2/notices")

Do not forget to call logging.shutdown() to clean the logging on application shudown