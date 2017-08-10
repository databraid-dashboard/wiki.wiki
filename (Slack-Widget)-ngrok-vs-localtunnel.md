### A note on the use of _ngrok_ versus _localtunnel_...

Both of these applications perform essentially the same job.  They securely expose your localhost as a given port to the outside world as an `https` URL.  Very useful.

For our purposes, both may be used.  However, there are two major differences between them (when you are using free versions) to consider:
1. _ngrok_ is far more stable.  I had it running for days without an issue.  However, you cannot get a consistent subdomain unless you pay them at least $60/yr.  That is to say, the first time you map a URL to your localhost at, say, port 8000, you might receive
    - `https://n5hsrd.ngrok.io -> localhost:8000`

    However, if you have to shut it down and then start it again a couple days later, you'll have to use a new and different subdomain such as
    _ `https://pPma78.ngrok.io -> localhost:8000`
    
    This means that you'll have to go through all the place where the URL is referenced including the 2 URLs plugged into the Slack App and alter them, then go through the process of re-verifying the new URL with the Slack App.  That is a pain in the ass.

2. Using _localtunnel_ alleviates the changing subdomain issue since it allows you to request which subdomain you wish to use for free.  So now every time you want to launch the tunneling service to your localhost port, it can always be, say, 
    - `https://databraid.localtunnel.me`

    However, localtunnel is not terribly stable.  It goes down.  Often.  So you need to constantly be monitoring the terminal in which you have it running.  The nice thing is it takes only a moment to start up again and you need not mess around with changing anything.

### Reccomendations

I'd use (and am using) _localtunnel_ for __development__ since it is so much easier to not only maintain across development sessions on my own laptop as changes happen but also far easier if you want to have another person use their local environment as the server.  All I need to do is shut down my instance and they can start it on theirs with the same subdomain request.

IF you need to use one of these services in a more permanent situation (or in the weird case where you feel you'd need to use it in production), it might be better to use _ngrok_ for that since it is stable and - presumably - there would not be constant changes being made.  Yes, you'll need top reconfigure the things mentioned above, but it will be only be once and you are set.
