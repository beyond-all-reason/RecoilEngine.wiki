# How to profile the engine using tracy

## Preparation steps:

1. Download Tracy, unzip it anywhere: https://github.com/wolfpld/tracy/releases/tag/v0.9.1

2. Get the exact engine version we are currently using from https://engine-builds.beyondallreason.dev/index.html

3. Unzip the engine to BAR/data/engine

4. Get the BAR Debug Launcher exe file from here: https://github.com/beyond-all-reason/bar_debug_launcher/tree/main . Install it to BAR root folder (next to beyond-all-reason.exe)

5. In the BAR Debug launcher, select the tracy engine build you unzipped in step 2, and select "Spring-launcher with rapid://byar-chobby:test"

6. Hit Start in the BAR Debug launcher

![image](https://github.com/beyond-all-reason/spring/assets/109391/dfa95d82-f132-4f86-b1db-f4d532340ba7)

7. Launch Tracy.exe, and hit connect. If it throws an instrumentation error, connect again. 

![image](https://github.com/beyond-all-reason/spring/assets/109391/830e5c6e-b37f-48ab-9adc-cc297cefff46)

8. Analyze profile. 