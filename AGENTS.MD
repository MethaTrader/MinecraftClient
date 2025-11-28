\# AGENTS.MD — Technical Specification for Minecraft Launcher 1.12.2



\## PROJECT NAME



\*\*Minecraft Launcher 1.12.2 (Electron Edition)\*\*

Minimalistic, stable, Windows-only launcher with built-in Java management, Forge environment, GitHub synchronization, and flexible resource control.



---



\# 1. CORE REQUIREMENTS



\## 1.1 Operating System



\* Supported: \*\*Windows 10 / Windows 11\*\*

\* Architecture: \*\*x64\*\*



\## 1.2 Minecraft Version



\* Core: \*\*Minecraft 1.12.2\*\*

\* Mod Loader: \*\*Forge 1.12.2\*\* (exact version defined in repository)

\* Client directory: \*\*Custom local gameDir\*\*, independent from system `.minecraft`



\## 1.3 Licensing



\* Supports \*\*offline accounts\*\*

\* No requirement for Mojang/Microsoft authentication (architecture should allow adding later)



---



\# 2. SYSTEM MODULES (AGENTS)



\## 2.1 ENVIRONMENT AGENT



Responsible for ensuring the system environment is ready: Java availability, directory structure, permissions.



\### Functions:



\* Check for Java 8.

\* Silent install of Java 8 if missing (local JRE/JDK inside launcher directory).

\* Create required directories:



&nbsp; \* `/runtime/java/`

&nbsp; \* `/game/`

&nbsp; \* `/logs/`

&nbsp; \* `/temp/`

\* Validate write permissions.

\* Write environment logs to `/logs/launcher-env.log`.



---



\## 2.2 INSTALLATION AGENT



Manages initial installation of Minecraft and Forge.



\### Functions:



\* Download Minecraft 1.12.2 assets and client files.

\* Download and configure Forge.

\* Extract libraries and generate the launch profile.

\* Verify installed files using hashes.

\* Log all install operations to `/logs/launcher-install.log`.



---



\## 2.3 UPDATE \& SYNC AGENT



Synchronizes the client with a GitHub repository.



\### Repository Structure:



```

/mods/

/config/

/resourcepacks/ (optional)

manifest.json

```



\### Functions:



\* Fetch and read `manifest.json`.

\* Compare local files against the manifest.

\* Download missing or changed files.

\* Remove files not present in the manifest.

\* Log to `/logs/launcher-sync.log`.



\### Update Trigger:



\* Only runs when user presses \*\*“Update”\*\*.



---



\## 2.4 LAUNCH AGENT



Responsible for forming and executing the game launch command.



\### Parameters:



\* Path to \*\*local Java\*\*.

\* Xms/Xmx values (RAM allocation from settings).

\* `--gameDir` path.

\* Forge launch profile.

\* Offline username.

\* Local UUID generator.



\### Additional:



\* Log launch command, runtime errors, exit codes.

\* Handle missing/invalid configurations.



---



\## 2.5 UI AGENT



Frontend built using Electron.



\### Main Screens:



1\. \*\*Main Screen\*\*



&nbsp;  \* Play button

&nbsp;  \* Update button

&nbsp;  \* Status messages (Ready / Missing Java / Requires Update)



2\. \*\*Settings\*\*



&nbsp;  \* RAM allocation slider (1–8 GB)

&nbsp;  \* Optional game path selector

&nbsp;  \* "Open game folder" button



3\. \*\*System Notifications\*\*



&nbsp;  \* Toast errors

&nbsp;  \* Toast success/info

&nbsp;  \* Progress bars during downloads



\### UI Requirements:



\* Minimalistic, Minecraft-inspired palette (greens, browns, pixel accents).

\* Min width: 900px.

\* High performance, no UI freezing during updates.



---



\# 3. DATA STRUCTURE



\## 3.1 Local Config (config.json)



```json

{

&nbsp; "javaPath": "runtime/java/bin/java.exe",

&nbsp; "allocatedRAM": 4096,

&nbsp; "username": "Player123",

&nbsp; "gamePath": "game/",

&nbsp; "firstRun": true

}

```



\## 3.2 manifest.json (GitHub)



```json

{

&nbsp; "version": "1.0.3",

&nbsp; "files": \[

&nbsp;   {

&nbsp;     "path": "mods/SomeMod.jar",

&nbsp;     "hash": "sha256:xxxxxxxx",

&nbsp;     "size": 123456

&nbsp;   },

&nbsp;   {

&nbsp;     "path": "config/config.cfg",

&nbsp;     "hash": "sha256:yyyyyyyy",

&nbsp;     "size": 43210

&nbsp;   }

&nbsp; ]

}

```



---



\# 4. WORKFLOW (SEQUENCE)



\## 4.1 First Launch



1\. ENVIRONMENT AGENT checks Java → installs if missing.

2\. INSTALLATION AGENT checks game → installs if missing.

3\. UI AGENT displays \*\*Ready to Play\*\*.



\## 4.2 Normal Launch



1\. Validate Java.

2\. Validate client files.

3\. User clicks \*\*Play\*\*.

4\. LAUNCH AGENT builds command.

5\. Game runs.

6\. Logs written to `/logs/launcher.log`.



\## 4.3 Update Flow



1\. User clicks \*\*Update\*\*.

2\. UPDATE \& SYNC AGENT downloads manifest.

3\. Compares hashes.

4\. Downloads/removes files.

5\. UI shows \*\*Update Complete\*\*.



---



\# 5. NON-FUNCTIONAL REQUIREMENTS



\## 5.1 Performance



\* Full modpack sync (100–300 MB) ≤ 60 seconds.

\* Java silent install ≤ 30 seconds.



\## 5.2 Stability



Launcher must survive:



\* Internet loss

\* GitHub downtime

\* Corrupt files



\## 5.3 Logs



\* Format: `\[YYYY-MM-DD HH:MM:SS] \[LEVEL] message`

\* Levels: INFO, WARN, ERROR



---



\# 6. SECURITY \& PROTECTION



\* Do not execute arbitrary scripts from GitHub.

\* Validate SHA256 hashes for all files.

\* No telemetry by default.



---



\# 7. FUTURE EXTENSIONS



\* Auto-updater for launcher.

\* Embedded changelog viewer.

\* Microsoft login.

\* Additional UI tabs: News, Guides, Server Status.



---



\# 8. READY FOR DEVELOPMENT



This document defines the architecture, data flows, agents, and UI/logic structure. The project is ready for implementation of:



\* Repository setup

\* Electron project structure

\* Manifest server logic

\* UI prototyping



