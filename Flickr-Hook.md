The Flickr Hook requires the following information inside the `hook_tokens` field:

* `user_id`
* `api_key`

If **must** be placed in the `hook_tokens` field like this:

`user_id:YOURUSERID;api_key:YOURAPIKEY`

You'll have to obtain an API key. You can either use an [app you've already created](https://www.flickr.com/services/api/keys/), or you can [create a new one](https://www.flickr.com/services/apps/create/). The next thing you'll need is your User ID. You can obtain that a few different ways; you can explore a method like [flickr.people.getInfo](https://www.flickr.com/services/api/explore/flickr.people.getInfo) and it'll be listed off to the right under a **Useful Values** section. Or, you can use [idGettr](http://idgettr.com/). Honestly, the first option works perfectly fine.