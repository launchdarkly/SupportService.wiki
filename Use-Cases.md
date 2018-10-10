Run book for Feature Flagging use cases in the SupportService project 

## Contents
### [Operational Use Cases](#operational)
* [Disable Cache Dynamically](#disable-cache-dynamically)
* [Change Logging Level Dynamically](#change-logging-level-dynamically)

### [Release Management Use Cases](#release-management)
* [Display Widgets](#display-widgets)
* [Dark Theme](#dark-theme)
* [ChatBox](#chatbox)


## Operational 

### Disable Cache Dynamically
There is a [famous quote](https://martinfowler.com/bliki/TwoHardThings.html) in computer science. 

> There are only two hard things in Computer Science: cache invalidation and naming things.
> 
> -- Phil Karlton

Caching is really great, until its not. With feature flags you are able to 
dynamically change the caching layer of your application without having to 
clear the cache, or restart your service. 

#### Try It Out 
You can try out this use case with the following steps. 

1. In LaunchDarkly, create a new boolean feature flag called `caching-disabled`
2. Under the feature flag targeting rules select "false" as the variation to 
serve when targeting is turned off. 
3. Turn on targeting. You should now see that the cache is bypassed in 
the SupportService application. 
4. Turn off targeting. You should now see that the cache is used in the 
SupportService application.

#### How It Works
The SupportService application uses the [Flask Caching](https://flask-caching.readthedocs.io) library backed by redis. This exposes 
a decorator that you can use on your routes to cache things. The decorator takes an argument called `unless` which expects a callable that returns a boolean 
value. We have a configuration level feature flag in our application factory 
that allows you determine if caching should be disabled. 

```python
class CachingDisabled:
    def __call__(self):
        return ldclient.get().variation('caching-disabled', getLdMachineUser(), False)
```

```python
@cache.cached(timeout=CACHE_TIMEOUT(), unless=CachingDisabled())
```

When you change the LaunchDarkly feature flag, it updates the 
variation in local memory to disable caching. This causes the callable to 
return True and bypasses the caching system for all requests. 

### Change Logging Level Dynamically 
Debug logs provide a large amount of information to help teams figure out 
the issue when things go wrong. However, running an application in debug 
mode in production is not a viable solution because it would generate a 
massive amount of log data. Traditionally in order to change the logging 
level of an application you would change a configuration file and restart 
the application. 

With feature flags, you are able to dynamically change the logging level of 
your application without having to restart it. 

#### Try It Out
You can try out this use case with the following steps. 

1. In LaunchDarkly, create a new multivariate feature flag called `set-logging-level` 
with the following variations: 
    * Value: 50 Name: CRITICAL
    * Value: 40 Name: ERROR
    * Value: 30 Name: WARNING
    * Value: 20 Name: INFO
    * Value: 10 Name: DEBUG
2. Under the feature flag targeting rules select "INFO" as the variation to serve 
when targeting is turned off. 
3. Turn on targeting and select the "DEBUG" variation. You should now see debug 
logs show up for all subsequent requests. 
4. Turn off targeting. You should no longer see debug logs show up for all
subsequent request.  

#### How This Works 
We have some simple middleware in the application that checks the log level before
each request and updates it if there is a change. You can see this in the 
`app.factory` file. 

```python
@app.before_request
def setLoggingLevel():
    """Set Logging Level Based on Feature Flag

    This uses LaunchDarkly to update the logging level dynamically.
    Before each request runs, we check the current logging level and
    it does not match, we update it to the new value.

    Logging levels are integer values based on the standard Logging library
    in python: https://docs.python.org/3/library/logging.html#logging-levels 

    This is an operational feature flag.
    """
    from flask import request
    logLevel = ldclient.get().variation("set-logging-level", getLdMachineUser(request), logging.INFO)

    app.logger.info("Log level is {0}".format(logLevel))

    # set app 
    app.logger.setLevel(logLevel)
    # set werkzeug
    logging.getLogger('werkzeug').setLevel(logLevel)
    # set root
    logging.getLogger().setLevel(logLevel)
```

When you change the log level via the LaunchDarkly feature flag, it updates the 
variation in local memory. When the variation call occurs on each subsequent 
request it changes the log level for the application. 

#### Further Exploration 
The use case described above is interesting in its own right. But there are also
some other neat things worth discussing. LaunchDarkly has a concept of a "user" 
which in a traditional web application will refer to the human being that is 
using the application. 

However, in operational use cases, there may not be a human on the other 
end of the request. In these cases you can think about the "user" object 
as simply the current request context.

In the example code above, we make a call to the `getLdMachineUser` function to 
get a "machine" user that refers to the server where the app is running.  

```python
def getLdMachineUser(request=None):
    """
    Representation of a non human "user" for use with LaunchDarkly
    """
    if request:
        request_ip = request.remote_addr
    else:
        request_ip = None

    user = {
        "key": socket.gethostname(),
        "ip": request_ip,
        "custom": {
            "type": "machine"
        }
    }

    logging.debug(user)

    return user
```

If we take a closer look at this helper function we will observe the following:
    * The "user" is not a human 
    * The "user" object contains:
        * a key that refers to the hostname 
        * an IP address (if a request context is present) 
        * a custom attribute called "type" 

This means that in addition to changing the logging level for the entire
application. We can also change the logging level for speicific hostnames,
specific or a range of IP addresses, and for specific types. 

The screenshot below illustrates some of the possible targeting rules. 

![Targeting Rules in LaunchDarkly](https://s3-us-west-2.amazonaws.com/ld-solutions-public/logging_level_targeting.png)

Notice how we are setting different logging levels based on the hostname, IP, 
and type. Along with serving an entirely different logging level for everything else.

## Release Management

### Display Widgets
This is a great implementation of a front end feature flag that can be accessed from the home page. When enabled, it will display widgets for comments, tasks, and tickets. It will dynamically update the page and show the widgets to the user, without requiring them to refresh the page.

#### Try It Out
You can try this out with the following steps.

1. In LaunchDarkly, create a new boolean feature flag called 'display-map-view'
2. Under the feature flag targeting rules select "false" as the variation to serve when targeting is turned off.
3. Turn on targeting. You will now see that the widgets being displayed on the home page.
4. Turn off targeting. You will now see that the widgets are not being displayed on the home page.

#### How It Works

This feature flag has been implemented using both our python SDK + our Javascript SDK. As part of the setup, we are bootstrapping the values from the backend to the front end. This is implemented across the following files:

`base.html` - This where we are initializing the Javascript SDK for the given user. The initial set of feature flag values are bootstrapped from the Python SDK (being passed in from jinja).
```javascript
var ldclient = LDClient.initialize("{{ LD_FRONTEND_KEY }}", {{ user | safe }}, options = {
                bootstrap: {{ all_flags | safe }}                
            });
```

`index.html` - This is the HTML that is dynamically appearing/disappearing based on the state of the feature flag. When the page initially loads, this section is not being displayed as indicated by the attribute `style="display:none"`
```html
<div id="widgets" class="row" style="display:none">
```

`partials/footer.html` - The footer is where the logic is taking place to control when the widgets appear/disappear. We are grabbing the div element for the widgets and tying it to the variable `displayWidget`. The variable `renderButton` is then responsible for calling the function to determine whether or not the widgets are being displayed. The way we trigger the function is by subscribing to feature flag changes so that when an update to the flag has been made, `renderButton` is called. 
```javascript
       var displayWidget = document.getElementById('widgets');
       var renderButton = function() {
           var showFeature = ldclient.variation("show-widgets", false);
   
           if (showFeature) {
               displayWidget.style.display = "block";
           } else {
               displayWidget.style.display = "none";
           }
       }
...
       ldclient.on('change', function() {
           renderButton();
       });
```

### Dark Theme
This feature flag will change the layout of the site from a light theme to a dark theme. I usually like talking about this in the context of releasing new functionality to beta testers, by creating a rule specifically targeting any user that the customer attribute `user_type` set to `Beta`. Once enabled, the drop down in the user section of the navbar, will then display a new option for dark theme.

#### Try It Out
You can try this out with the following steps.

1. In LaunchDarkly, create a new boolean feature flag called 'dark-theme'
2. Under the feature flag targeting rules select "false" as the variation to serve when targeting is turned off.
3. Turn on targeting. In the navbar, select the user icon and you will see an option for dark theme enabled. Selecting it will change the site layout.
4. Turn off targeting. In the navbar, select the user icon and you will notice that there is no option for dark theme (note this only disables it while you are currently in the light theme).

#### How It Works

This feature flag is a using a combination of routes and the user model in order properly display the expected UI. In particular, we are checking to see what the value is set for the column `user_type`. If its set to `Beta` then we are updating the `set_path` and changing where the user is navigating to. Here is a breakdown of the different files being used:

`routes.py` - There are several moving pieces here to determine which set of html files to direct the user down. The index route is checking to see if the url requesting it is passing an argument and if that is the case then it is calling the method `updateTheme` to change the `set_path` column. The `set_path` column ultimately determines which route to take the user down. If it is set to 'default', then we show the light theme and if it is set to 'beta' then we show the dark theme. This is indicated by the set_theme variable that we define in index and subsequently pass via the render_template. We are also using the feature flag beta_features to determine whether we show the button or not.
```python
def index():
    theme = request.args.get("theme")
    if theme:
        updateTheme(theme)
    set_theme = '{0}/index.html'.format(current_user.set_path)
    beta_features = ldclient.get().variation('dark-theme', current_user.get_ld_user(), False)
    return render_template(set_theme, title='Home', display_widgets=display_widgets, 
      all_flags=all_flags, show_beta=beta_features, LD_FRONTEND_KEY=LD_FRONTEND_KEY, user=user)

def updateTheme(theme):
    if theme == "dark":
        current_user.set_path = 'beta'
    else:
        current_user.set_path = 'default'
    db.session.commit()
```

`base.html` - Here we are checking to see if show_beta is set to true and if that is the case then we will display the button for the user. Else, the user will not see the option.
```html
{% if show_beta %}
<li><a href="{{ url_for('core.index', theme='dark') }}"><i class="fa fa-adjust fa-fw"></i> Dark Theme</a>
</li>
{% endif %}
```

### Chatbox
This feature flag will toggle a fixed-position chatbox modeleded after the Gchat boxes to appear in the bottom right corner of the screen. Typically this can be positioned as an Entitlements Use Case, such that groups with 'VIP' (or 'Gold Plan,' etc.) will be the only ones enabled for this additional level of support. Created through front-end javascript and can be toggled dynamically.

#### Try It Out
You can try this out with the following steps.

1. In LaunchDarkly, create a new boolean feature flag called 'chatbox'
2. Under the feature flag targeting rules select "false" as the variation to serve when targeting is turned off.
3. Turn on targeting. In the bottom corner of the page you'll see a chatbox pop-up! 
4. Typically I like to add additional targeting for specific entitlements cases like VIP, or Gold (make sure your current user is in the segment!)

#### How It Works

This is being loaded through the front-end JavaScript SDK. The HTML/CSS needs to exist for the code (in the ```chat.html``` partial, and the ```custom.css``` file respectively). The outermost div of the chatbox div (with class "chatbox") should be hidden by default, as such: 

```html
<div class="chatbox chatbox--tray" style="display:none;" >
```

The code for the chatbox function exists in the ```footer.html``` file. It is initialized on the LDClient 'ready' event, and an event listener that fires the LDclient on 'change' that will trigger a show or a hide of the function depending on the state of the chatbox feature flag. 

```javascript

       // LD Client Rendering
       ldclient.on('ready', function() {
           console.log("It's now safe to request feature flags");
           console.log(ldclient);
           renderButton();
           renderChatbox();
       });
   
       ldclient.on('change', function() {
           console.log('this should change')
           renderButton();
           renderChatbox();
       });
```