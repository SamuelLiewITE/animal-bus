# Animal bus

A narrated, animated learning game for young children. It runs in any modern web browser, with nothing to install.

- **Numbers:** five quick games (fill the bus, find the number, number train, which has more, find a buddy) that grow from 20 to 100, and a hundred chart
- **Opposites:** 36 animated pairs, such as hot and cold
- **Emotions:** 24 animated feelings, such as happy and sad
- **Categories:** 48 pictures to sort, such as vehicles, plants and buildings
- **Shapes:** 8 biscuit shapes to draw with a finger, such as a circle and a star
- **Writing:** small and capital letters to watch, trace and write, then 12 short words such as cat and car
- **What is it for?:** 24 everyday things, such as a stove; he says what each is for, or taps a picture

Progress is saved only in the player's own browser. The game has no accounts, ads or tracking.

"What is it for?" asks a grown-up before it uses the microphone. The browser turns speech into words and may send the sound to its own speech service (such as Google or Apple). The game saves no sound, and the microphone can be turned off under "For grown-ups".

## Run it on a computer

The recorded voice needs a small web server. From this folder, run `python -m http.server`, then open http://localhost:8000.

## Credits

- Voice: made with [Chatterbox](https://github.com/resemble-ai/chatterbox) by Resemble AI (MIT)
- Font: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) (SIL Open Font License), loaded from Google Fonts
- Letter reader in Writing: trained on [EMNIST](https://www.nist.gov/itl/products-and-services/emnist-dataset), handwriting collected by NIST. It runs on the device, so drawings are not sent anywhere
