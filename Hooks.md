## Polar FlowSync

Polar FlowSync uses LGPL Qt libraries for (among other things) network communications. To get access to these communications, Bipolar provides its own replacement Qt5Network.dll which is a drop-in replacement for the one that ships with FlowSync. This drop-in replacement DLL extends the `QNetworkAccessManager::post` function to record POST data to files. 

### Which Data / Where?

FlowSync POSTs to several URLs - the drop-in replacement DLL only records data for those containing the `training-sessions` string, so for example, login requests are not logged.

POST data is logged in an `export` directory, under the writable `QStandardPaths::DataLocation` location - typically something like `C:\Uses\<user>\AppData\Local\Polar\PolarFlowSync\export`.  Each file is named the same as the POST URL path, but with unsafe characters (such as `/`) replaced with `-` instead.  So, for example, a POST to a URL like: `www.remotepolar.com/v2/users/1234567/training-sessions/23456789/exercises/34567890/autolaps` will result in a file like: `C:\Uses\<user>\AppData\Local\Polar\PolarFlowSync\export\v2-users-1234567-training-sessions-23456789-exercises-34567890-autolaps`.

Each file contains the raw POST data - which in the case of Polar FlowSync, is binary Google Protocol Buffers data (@todo Document v2 protocol buffers formats).

### Installation
1. Locate the Polar FlowSync installation; eg `C:\Program Files (x86)\Polar\Polar FlowSync\`.
2. Backup the `Qt5Network.dll` file in that directory; eg rename it to something like `Qt5Network.dll.backup`.
3. Copy the new `Qt5Network.dll` file into that directory.
4. Restart Polar FlowSync.

### Removal
1. Copy the backed-up DLL (from step #2 of the installation) back to `Qt5Network.dll`.
2. Restart Polar FlowSync.