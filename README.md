# Game1

An online racing game for Windows, for up to 4 players: everyone adds pieces to the track, then you race on it. The game itself is in Italian.

## Download

**[Get the latest version](https://github.com/fabiogamba98/game/releases/latest)**: download `Game1.zip`, extract the whole folder and open `Game1.exe`. Keep the `.dll` files next to it.

If Windows shows "Windows protected your PC", choose **More info > Run anyway**. It appears because the game has no paid digital signature.

## Playing online

1. Everyone opens Steam, then the game. You need to be Steam friends with the host.
2. The host chooses **Ospita una partita** ("Host a game").
3. The others choose **Entra da un amico** ("Join a friend") and pick the game from the list.

For now Steam says you are playing "Spacewar". That is Valve's test name, and it is normal.

### Without Steam

1. The host sets **Impostazioni > Ospito con > Indirizzo IP** ("Settings > Host with > IP address") and hosts a game. If Windows asks for network access, allow both private and public networks. The game uses UDP port 24555.
2. The others choose **Entra da un amico**, type the host's address and press **Entra** ("Join").

If you are not on the same network, everyone also needs [Hamachi](https://vpn.net): use the host's Hamachi address, which starts with `25.`.

Everyone needs the same version of the game. The same instructions, in Italian, are in `LEGGIMI.txt`.

## Updates

The game tells you in the menu when a new version is out. Press **Aggiorna** ("Update") and it downloads the new version and restarts.
