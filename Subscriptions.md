Meteor uses a library called Minimongo to allow the client to access the database. The client doesn't actually manipulate the data in the mongo database directly, the client actually keeps a local "copy" of the database using Minimongo. The client and server periodically sync up data.
  
Minimongo is the reason why you can call database functions directly on the client. However, there is a caviat!
  
# Publishing Subscriptions
You must define what you are sending over to the client using subscriptions.
  
```
    Meteor.publish("userData", function () {
        return Meteor.users.find({});
    });
```
  
This is an example of a subscription called `userData`. This will send *all* the users over to the client. For now, this is fine since we are prototyping. Maybe in the future when you use Meteor you might want to limit what users a certain user can "see."
  
The function that you defined inside the *publish* will be called every time the user requests certain data. This means that you can do checks to see if the user really needs this information.
  
# Subscribing to a Subscription
Often sprinkled throughout the Meteor code you'll see something like this:  
```
    Meteor.subscribe("userData");
```

This is fine if we were making a single-page application, however since we are using FlowRouter we have to use that function specifically in our FlowRouter routes.

```
FlowRouter.route('/profile/:id', {
    subscriptions: function() {
        this.register('userData', Meteor.subscribe('userData'));
    },
    action: function(params) {
        FlowRouter.subsReady(function() {
            var user = Meteor.users.findOne({_id: params.id});
            BlazeLayout.render("layout", {
                area: "profile",
                params: params,
                user: user
            });
        });
    }
});
```
  
As you can see above, we "register" our subscription inside our FlowRouter routes. We also call `FlowRouter.subsReady` in the actions setting of our route.
  
What does this do?
  
It waits until we get all the data in our subscription THEN it will render the page. This is crucial for when you are trying to get initial data!