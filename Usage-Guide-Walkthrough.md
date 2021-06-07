After you have installed the dependencies and complete the necessary setup steps documented in the [README](https://github.com/jdlubrano/pitch-deck-uploader), you should be ready to use this app.

This application is meant to be run locally (it has not been productionized)

Running locally:
```
overmind s -f Procfile.dev
```

Once the app has started, the startup logs should reveal which port the Rails app is running on.  If you use `overmind`, it will most likely be port `5000`.  The remainder of this guide assumes the app is running on port `5000`.

If you visit `http://localhost:5000`, you should see the pitch decks index page.

[[https://github.com/jdlubrano/pitch-deck-uploader/blob/main/doc/pitch_decks_index.png|alt=pitch_decks_index]]

You shouldn't have any pitch decks uploaded yet, so let's follow the link to upload a new pitch deck.  You will need a PDF file to upload.  If you do not have one, you can use [this sample](https://github.com/jdlubrano/pitch-deck-uploader/blob/main/doc/sample_pitch_deck.pdf).

[[https://github.com/jdlubrano/pitch-deck-uploader/blob/main/doc/new_pitch_deck.png|alt=new_pitch_deck]]

Once you click the submit button, your pitch deck should be uploaded to the back-end Rails app.  The Rails app will begin generating preview images of the pitch deck in a background process.

[[https://github.com/jdlubrano/pitch-deck-uploader/blob/main/doc/pitch_deck_processing.png|alt=pitch_deck_processing]]

Once the pitch deck preview images are available, the preview will be loaded onto the page automatically.

[[https://github.com/jdlubrano/pitch-deck-uploader/blob/main/doc/pitch_deck_preview.png|alt=pitch_deck_preview]]