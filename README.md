# BoliSetu — Before the First Cut

BoliSetu helps a customer and tailor check a sleeve alteration before
cutting the fabric. Both people describe the same job. The app shows
whether they agree on how much fabric to remove or keep.

## Start the prototype

Start Docker Desktop. Open a terminal in the folder containing
docker-compose.yml and run:

```sh
docker compose up --build
```

Open http://localhost:3000 in a browser. The main screen says
“Before the first cut.” No API key or .env file is required.
The first launch needs internet access to download the web server image.

## Try a spoken order

1. Click Customer’s request and use Wispr Flow or device dictation
   to say “Shorten the sleeve by two inches.”
2. Click Tailor’s read-back and dictate “Shorten the sleeve to two inches.”
3. Click Compare instructions. The app asks whether the customer means
   the amount to remove or the finished length.
4. Change the tailor’s instruction to “Shorten the sleeve by two inches.”
   Compare again and select Both speakers confirm.

You can also click Try a mix-up to test the comparison without a microphone.
The prototype supports a limited set of English sleeve instructions.

## Stop the prototype

Press Ctrl+C in the terminal, then run `docker compose down`.
