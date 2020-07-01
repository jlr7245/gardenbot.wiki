### Initial requirements

For a minimum viable product, the bot should have the ability to...
- Manage a queue of visitors
- Read messages
  - in order to make a Post
  - it should keep track of the message and who its author is
  - it should be able to track edits to messages and update posts accordingly
- DM users
  - in order to distribute dodo codes

### Tech

This bot will be written in Javascript and use a [Redis](https://redis.io/) cacheing storage.

### Deployment

As part of the initial setup, I connected this github repo to a Heroku instance. The bot's Heroku instance is on an account specifically for the bot, attached to an email specifically for the bot. It is set to deploy when the `main` branch is updated. This allows for a relatively hands-off approach to hosting; the bot should handle itself, and keeping the accounts bot-specific will allow any mods who need access to the bots' internal workings to manage them.

## Bot Structure

Here's the existing structure of the bots:

|                        | Marketplace | Noticeboard | Thanks | Quiz |
|------------------------|-------------|-------------|--------|------|
| Queue                  | Yes         | Yes         | -      | -    |
| Handle reactions       | Yes         | Yes         | Yes    | Yes  |
| Auto remove post       | Yes         | Yes         | -      | -    |
| PM Dodo                | Yes         | Yes         | -      | -    |
| Timeout post/queue     | Yes         | Yes         | -      | -    |
| Edit capabilities      | Yes         | Yes         | -      | -    |
| Handle roles           | -           | -           | Yes    | Yes  |
| Trading functions      | Yes         | -           | -      | -    |
| Thanks functions       | -           | -           | Yes    | -    |
| Quiz functions         | -           | -           | -      | Yes  |
| Handle channel access  | -           | -           | -      | Yes  |
| Log                    | Yes         | Yes         | -      | -    |

It seems to me that we have two separate types of things here.
- Active bots -- bots that make posts and handle queues, DM users, etc. Largely based around making posts to message boards.
- Reactive bots -- bots that take in user input and grant roles, etc.

While everything ideally should live under one overarching bot, it makes sense to organize our code around **active** and **reactive** bots. (Possibly post-focused and user-focused is a better distinction for these? also there has to be a better naming convention. Continue to think about.) So I imagine that the bot will be listening to two types of commands (TODO: elaborate on this once more familiar with the discord API) and will pipe the command into one of two paths.

### `Post` class

For the post-focused / active side of things, everything should center around a `Post` class.

`Post`
- Accepts arguments `creatorId`, `messageId`, `type` as required; timeout as optional
  - generates a unique UUID per post for tracking purposes
- method `createPost`: puts together the post and adds it to whatever channel
- method `updatePost`: takes the text of the edited message and puts it into whatever channel
- method `createQueue`: creates a queue on a new `Post`. this would accept a dodo code as an argument
- method `remove`: removes the post from the server
- method `addVisitor`: adds a visitor to the post and, if the post has a dodo associated with it, DMs them the dodo code

`Post` should have several subclasses.
- `MarketPost` (has trading functionalities)
- `NoticePost` (has anything extra that's needed for notices)
  - Visitor, DIY, and Turnip could all be valid subclasses here, or they could be mixins / composables of some kind so you could include more than one of them in a post (TODO: figure out how to best do this!)

### User-focused bots

[TODO: Come back to this.] These will be pretty different from the `Post` class; I imagine this will be more a composition-based structure than an inheritance-based one, since the similarities they share are more incidental and less a fundamental part of them.

## Data storage

I definitely want to stay away from long-term storage; I don't see any reason to keep a record of people's messages (this can definitely be a [big problem](https://seraymeric-discord-spyware.tumblr.com/)) especially since any posts made by the bot will be linked directly to another message in discord; we can rely on getting the contents of that message whenever we need to. With a combination of UUIDs, message IDs, and user IDs, we can handle everything without having to store any kind of plain text except for Dodo codes.

For this reason, and since we don't want to hold onto most of this data for more than a day at the most, a caching utility like [Redis](https://redis.io/) makes the most sense to me. We don't need any kind of relationality in our database, which means that SQL would be overkill; we aren't storing documents of any kind. The most we are doing is saying "this instance of Post is connected to this instance of discord message", which sounds like a key-value store to me.

Here are some possible key-value sets that would be reasonable:
- `[server]:post:[message_id]`: `[uuid]`
- `[server]:post:[uuid]-dodo`: `[dodo code]`
- `[server]:post:[uuid]-queue`: sorted set of user ids with timestamps
- some sort of list like `[server]:posts` that contains a list of active posts with timestamps; these can be sifted through with a job that runs every x minutes to track and get rid of old ones, triggering deletion of the other keys related to old posts & the post itself on the server

(TODO: Consider whether the uuid is necessary or we can rely on the message id? Initial thought is yes: we need to be able to link the original message and the post together. More exploration required.)

And so on. These are easily queryable through the Redis interface and contain no information beyond strings of random numbers. They can also be set to expire after a certain amount of time. (TODO: Exploration required around event listeners listening to Redis expiration events? Hmmm. Seems like it should be possible but I haven't thought about it for a hot second. Cron job would work just as well.) Redis is also highly performant and outperforms relational and document-driven databases by miles, leading to faster reaction times from the bot.

## What's next?

I think the order to work on these things is:
- Noticeboard (13-21 points)
- Thanks (5-8 points)
- Redd
- Cataloguing
- Quiz
- Trading

Based on the volume of traffic each one tended to in the server, and separating out Redd from, for ex, resource or Nook Miles items trading, both of which would require a different approach to the key-value storage laid out above.

Starting with Noticeboard, here's a rough outline of steps:
- Queue-less posts
- Queued posts
- **I think this would be a good point to do a v0.1.0 release and add the bot to the server**
- Add queue limits

Timeouts are a frequently requested feature; I think that given the need to work from several vectors at once, it would make sense for me (J) to move on to the thanks bot at that point, and let other contributors work on timeouts.

## How can I help?

- If you know Javascript, read up on [Redis](https://redis.io/) and maybe try building a little something using [node-redis](https://github.com/NodeRedis/node-redis) if you haven't before! Try working with sorted sets and key expirations. This will make it easier to work with the data store I have in mind.
- If that seems outside your comfort zone, I would love to have tests for this thing but likely will not have the time to set that up. Imagine being able to use CircleCI or something to test the bot before it deploys... A Jest or Mocha/Chai suite would be _great_.
- Architecture and code review! Even if Javascript isn't your language, the concepts I've described here should be familiar to those with a wide range of programming experience. I'm aware of my tendency to sometimes overengineer things so a second pair of eyes is always helpful.
- Project management! I love doing PM things but, again, a second pair of eyes is always helpful. And two people sitting down to say "Well, should we really work on this right now this moment or should we make sure we get that done first?" is more fruitful than just one person doing this.