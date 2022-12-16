# Engine Settings Config File (SpringSettings.cfg)

This configration file is used to configure the non-simulation aspects of the engine. (For Simulation Configure see Mod Rules)

* `DumpGameStateOnDesync`. When set to true (1) on the server, the server will request all clients to produce a local copy of the current game state the first time a desync is detected in a match (effectively calling /dumpstate.) `Default: false (0)`