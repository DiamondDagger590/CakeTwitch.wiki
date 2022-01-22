EventSub is the protocol offered by Twitch that allows servers to get notifications about the current events on Twitch. This protocol allows to get events like channel rewards without messages, followers and hype trains as different events from the usual protocol.

You'll require the next material to be able to use EventSub:

* [Configured updater](https://github.com/DiamondDagger590/CakeTwitch/wiki/Updater)
* Domain
* Configurable Apache/Nginx Server (In this tutorial, we'll use Nginx as it's what I use)
* Knowledge of available ports in your minecraft server

You must follow this steps in order to get EventSub work on your server:

1. Go to your domain manager and generate a new A registry with any kind of name. This registry will point to your HTTP server, which will receive the information from Twitch. Every DNS provider has a different domain manager, check your own one to know how to create this registry.

2. Make sure you can edit your Apache/Nginx Server. In this case, I'll show you which configuration you require to create a Proxy server that you'll require for the EventSub protocol:

    1. Get some Let's Encrypt certificates from the new A registry you created

    2. Once you have the certificates, use the next configuration to generate a proxy on your Nginx server with the location of your certificates, the IP of your server and the available port on it.

![Imgur Image](https://i.imgur.com/CfhM6Yi.png)

    3. Restart the service, and check using a browser or any other software that your proxy is pointing to the minecraft server.

3. With everything done, configure your settings with the available port on your minecraft server used on the Proxy and the domain as on the next configuration.

![Imgure Image](https://i.imgur.com/6gWArVG.png)