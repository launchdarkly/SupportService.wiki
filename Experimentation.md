### NPS Survey Style
This feature flag will alternate between 2 different styles of an NPS survey. The idea behind this is a fictional scenario in which we are trying to determine what layout is more effective, that will ultimately lead to a higher completion rate. Refreshing the page and clicking anywhere inside of the table, will randomly choose between 2 styles to display for the user.

#### Try It Out
You can try this out with the following steps.

1. In LaunchDarkly, create a new boolean feature flag called 'show-nps-survery'
2. Under the feature flag targeting rules select "false" as the variation to serve when targeting is turned off.
3. Set the default rule to a percentage rollout and set it to 50% true and 50% false
4. Create a custom goal and set the the event key to 'nps-complete'
5. In the newly created feature flag, tie the goal to the feature flag in the insights tab

#### How It Works

The way A/B testing works within LaunchDarkly, users can only convert 1 time once the goal is setup. This creates an issues as the logged in user can only convert one time and wouldnt make for a very exciting demo. As a result, we ended up adding the ability to add a random user for the route so that we could trigger multiple completions. This is implemented across the following files:

`models.py` - This method was created to randomly generate a new user whenever the experiments route is called.
```python
def get_random_ld_user(self):
    user = {'key': str(uuid.uuid1())}
    return user
```

`routes.py` - the experiments route is used to handle the loading of the experiments page. Important thing to note is the variable random_user that is utilizing get_random_ld_user
```python
@core.route('/experiments')
def experiments():
    ....
    random_user = current_user.get_random_ld_user()
```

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
