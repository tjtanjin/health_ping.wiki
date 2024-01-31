# Overview

Welcome to the package tutorial! **HealthPing** is extremely lightweight and its usage is also very straightforward - so this tutorial will be short and sweet!

Before using **HealthPing**, you need to pick a monitoring service that provides a unique URL for your application to ping and inform of its liveness. Personally, I am using [Healthchecks.io](https://healthchecks.io/) but there are plenty of other alternatives out there and HealthPing is flexible enough to cater to them! Once you've obtained a unique URL, **HealthPing** will happily handle the rest of the magic for you.

# Installation

**HealthPing** is published on [**pypi**](https://pypi.org/project/health-ping/1.0.0/) and can be easily installed with:
```
python3 -m pip install health_ping
```

# Import

There is only a single class that can be imported from **HealthPing** as shown below:
```
from health_ping import HealthPing
```

# Usage
When instantiating a `HealthPing` instance, the only mandatory parameter is the `URL`. Hence, the minimal working example would look as such:
```
HealthPing(url="https://YOUR_MONITORING_URL.com")
```
However, **the above line alone does nothing**. To fire a ping request, you can either use the `fire()` method or the `start()` method. The `fire()` method **immediately** pings the `url` and does this in the foreground. A working example would look as such:
```
HealthPing(url="https://YOUR_MONITORING_URL.com").fire()
```
Note that if you use `start()` in the above example, it will default to an hourly schedule. This is because unlike `fire()`, the `start()` method initializes a scheduler to ping your `url` at intervals. Since there is no `schedule` defined in the `HealthPing` instance above, the `start()` method will use the default schedule which is hourly. That said, a working example that pings every day at midnight UTC+8:00 would then look as such:
```
HealthPing(url="https://hc-ping.com/<id>", timezone="UTC+8:00", schedule="0 0 * * *").start()
```
There are more parameters that can be tuned as you will see in the following section.

# Parameters
Below is a table of the parameters you can pass into `HealthPing` instance. The usage of each parameter is further elaborated on below this table.
| Parameter  | Type             | Default Value   | Description                                        |
|------------|------------------|-----------------|----------------------------------------------------|
| url        | str              | -               | The URL to send the ping request to.               |
| method     | str              | "GET"           | The HTTP method to use for the ping request.       |
| headers    | dict             | {}              | Headers to include in the ping request.            |
| body       | dict             | {}              | The body of the ping request.                      |
| timezone   | str              | System Timezone | Timezone to use for scheduling (e.g. 'UTC+8:00').  |
| schedule   | str or None      | "0 * * * *"     | Cron schedule for ping requests.                   |
| retries    | list[int]        | []              | List of seconds to wait before retrying.           |
| pre_fire   | function or None | None            | Function to execute before firing the ping.       |
| post_fire  | function or None | None            | Function to execute after firing the ping.         |
| log_file   | str or None      | None            | File to write logs to.                             |
| debug      | bool             | False           | Enable debugging mode.                             |

**URL**

The `URL` parameter is required when instantiating a `HealthPing` instance. The URL here has to be provided by a monitoring service of your choice such as [Healthchecks.io](https://healthchecks.io/). Note that this URL should be treated as a secret since anyone with this URL can falsely ping the endpoint to misrepresent the liveness of your application.

**Method**

For typical use cases, the default `method` (GET) serves the purpose of pinging the monitoring endpoint. However, should you find yourself in need of specifying other HTTP methods, then this is the parameter to tune.

**Headers**

By default, `headers` is empty and most of the time, there is no need to specify any request headers. However, this option remains available in the rare occasions that `headers` are required.

**Body**

By default, `body` is empty and most of the time, there is no need to specify any request body. However, this option remains available in the rare occasions that `body` is required.

**Timezone**

Setting the `timezone` is important if you want to ping your monitoring endpoint at a specific time of the day (e.g. every day at 12 midnight). However, it may not matter in cases where your intervals are independent of the time of day (e.g. hourly). Depending on your desired intervals, `timezone` may be a parameter you want to tune. Do note that currently, the `timezone` must be specified in **UTC**. Examples are provided below:
- UTC+08:00
- UTC-5:00
- UTC+2:00

**Schedule**

The `schedule` parameter takes in a cron schedule that is described in [this crontab library](https://github.com/josiahcarlson/parse-crontab/). Note that familiarity with cron schedule is assumed.

**Retries**

By default, the scheduled pings will not retry upon failure. However, there may be situations where a very brief network error causes your ping to not reach your monitoring service and in such scenarios, specifying `retries` will be useful. The `retries` parameter takes in a list of seconds which represents the delay before trying again. Note that the delay is cumulative, which means for an input of `[60, 300, 600]`, the third retry will occur 960 seconds (60 + 300 + 600) after the first ping attempt.

**Pre-fire**

The `pre-fire` parameter specifies a function to run right before a ping to your monitoring endpoint is fired. An example use case would be appending logs to the `body` of the `HealthPing` instance right before pinging the endpoint.

**Post_fire**

The `post_fire` parameter specifies a function to run right after a ping to your monitoring endpoint is fired. An example use case would be checking the `result` of the ping to determine further actions.

**Log-file**

The `log_file` parameter specifies a path to log ping executions. By default, nothing is logged but you may find this parameter useful if you wish to keep a track of scheduled pings.

**Debug**

The `debug` parameter is useful for testing and prints output to the console for debugging purposes.

***Result**

Unlike all other parameters above, the `result` is an attribute that cannot be passed into the `HealthPing` instance during instantiation. Instead, it is set automatically after every ping to your monitoring endpoint. It is of type `PingResult` and contains 2 attributes:
- success: `True` if ping was successful, `False` otherwise
- data: Request `response` if successful, `Exception` otherwise

# Methods
The `HealthPing` instance comes with four methods you can use which are listed below:
| Method     | Description                                                               |
|------------|---------------------------------------------------------------------------|
| start      | Initializes a schedule to ping endpoint (requires `schedule` to be set)   |
| stop       | Stops any existing schedule for pinging endpoint.                         |
| fire       | Immediately fires a ping to endpoint (non-async)                          |
| next_time  | Returns a datetime object representing the next time a ping will be fired |

The usage of the above methods are relatively straightforward. If you require more help, the next section provides some examples.

# Examples

**Pinging Once (and never again)**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com").fire()
```

**Pinging Every Hour**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com", schedule="0 * * * *").start()
```

**Pinging Every Hour With Retries**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com", schedule="0 * * * *", retries=[60, 300, 900]).start()
```

**Pinging Everyday 12 midnight (UTC+8)**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com", timezone="UTC+8:00", schedule="0 * * * *").start()
```

**Pinging Every Monday (UTC-5)**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com", timezone="UTC-5:00", schedule="0 0 * * 1").start()
```

**Pinging Every Second (you really should not be doing this)**
```
from health_ping import HealthPing
HealthPing(url="https://YOUR_MONITORING_URL.com", schedule="* * * * * * *").start()
```
To re-emphasize, **HealthPing** depends on [crontab](https://github.com/josiahcarlson/parse-crontab/) for scheduling. The cron syntax provided by [crontab](https://github.com/josiahcarlson/parse-crontab/) will thus work for **HealthPing** as well. If you need further assistance, please do not hesitate to reach out on [**discord**](https://discord.gg/X8VSdZvBQY)!