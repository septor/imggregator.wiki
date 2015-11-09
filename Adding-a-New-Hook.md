# Introduction

Wait. What is a hook? Oh, well, that's what a third-party site, or service, will be referred to in Imggregator.

For now, at least until I get the plugin more fleshed out, the hook database table contains 2 things. The `hook_name` and the `hook_tokens`. `hook_name`, if it weren't already obvious, is the name of the hook you're going to use. As you will notice, the `hook_name` cannot be customized, you're limited to the dropdown selection box of services, sorry hooks, that Imggregator supports. `hook_tokens` is where you come in. This is where your OAuth, or whatever authentication system a hook's API requires, information goes. This will commonly be something along the lines of; `client_id`, `client_secret`, `access_token`, `user_id`, something. Whatever it is, it'll be explained on the API page for whatever hook (service) you want to use.

So, before we get into the individual hooks, let's talk a bit about the structure your `hook_tokens` information **HAS** to be in. When I say **has** to, I really mean it. I'm not saying stuff will break, I'm just saying stuff won't work. Here's an example of what the Instagram `hook_tokens` field should look like:

`user_id:91936827,access_token:91936827.c7b465d.5e71e0f7d4654d2947j1tsmb1d9d1d53`

Notice there are no spaces? Notice how the option and the parameter are split by a colon(:)? Notice how each item is split by a semicolon(;)? Yeah. Let's keep it that way, or you'll get angry with me and I won't be able to do anything about it and we may never speak again.

# Hooks

Here's a list of the currently support Hooks. You can go to each Hook for more information on what needs to be placed inside the `hook_tokens` field.

* [Instagram](#)
* [Flickr](#)