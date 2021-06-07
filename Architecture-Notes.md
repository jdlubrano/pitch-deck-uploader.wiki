## Rails + React (via Webpacker)

I like Rails, I like React, but I don't love Webpacker.  Webpacker feels a little too magical for me.  I also had trouble getting Webpacker to play nicely with Docker although I am not a Docker expert, so I don't know whether Webpacker was the root cause of some mysterious MIME type errors that I encountered at one point.

## Database Models

* PitchDeck
  * `name`: String
  * `file`: ActiveStorage attachment for the originally uploaded pitch deck file (i.e. the PDF)

* PitchDeckPreview
  * `pitch_deck_id`: Foreign key to pitch_decks table
  * `images`: One PNG image for each page of the PitchDeck file stored as an ActiveStorage attachment

## Image Processing

Image processing happens in background processes by means of `ActiveJob`.  I am more familiar with using Resque or Sidekiq directly, but using `ActiveJob` provides a friendlier developer experience because you need not run Redis locally.  In the past, I have run into issues where image processing (and CAD file processing) were worth separating from the business's primary Rails app.  Firstly, depending on what image processing you are doing, it may become painful for each new developer to set up their environment for image processing features that may have become quite stable after they have been deployed to production.  Furthermore, the image processing can introduce workloads that are particularly well-suited for server-less processing.  Offloading the heavy workloads can make scaling your web app much more predictable.  You can also save on database connections that tend to get gobbled up by `ActiveJob` workers as they spin up and down.  You need to figure out exactly how your server-less functionalities are going to communicate success versus failure with your primary web app, but webhooks work just fine in my experience.

## Polling for Pitch Deck Previews

This is an admitted shortcut.  In a production setting we might consider using WebSockets to asynchronously update our front-end apps when a PitchDeck's preview becomes available.  I haven't used WebSockets in years and I have never used ActionCable, so I chose to omit that for now.  I am also not sure how well-supported WebSockets might be in iOS or Android, so if our API is serving multiple front-end client apps, polling would work for all cases.  We could also fairly easily incorporate caching for the `/api/pitch_deck/:id` endpoint.  Alternatively we could always create a `PitchDeckPreview` in a `processing` state when a user uploads a `PitchDeck`.  We could use the `id` of the `processing` `PitchDeckPreview` to poll a separate endpoint specifically for previews that could be fairly heavily cached.  Given the limited feature set of the app at this point, I chose to avoid the complexity of a `processing` state, though.  If there is no preview for a `PitchDeck`, we assume that it is processing.