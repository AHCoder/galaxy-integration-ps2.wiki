Index               | Location
------------------- | --------
Installation folder | %LOCALAPPDATA%\GOG.com\Galaxy\plugins\installed
Game times file     | %LOCALAPPDATA%\GOG.com\Galaxy\Configuration\plugins\ps2\games_times.json
Config file         | %LOCALAPPDATA%\GOG.com\Galaxy\Configuration\plugins\ps2\config.ini

2. Decide whether to use the local PCSX2 database (default), the Giant Bomb API (requires an account) or reading your iso files directly for pulling ids and game names

    #### Local PCSX2 database method

    1. Name all your files exactly as they are in the database (it's stored in the installation folder as GameIndex.txt)
    2. If the name of the game has a ":" simply leave it out of your file name
    
    #### Giant Bomb method

    1. When you have an account go here: https://www.giantbomb.com/api/
    2. Set your API key at the authentication prompt when you connect the plugin (don't share this key with anyone)