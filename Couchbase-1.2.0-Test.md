## Unit Test
### Android (real device)
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | Notes
-------- | -------- | -------- | -------- | -------- | -------- 
Nexus 9 (64bit/tablet) | |  |  | NG see Notes |  DatabaseTest.testGetActiveReplications(), ManagerTest.testClose(), RouterTest.testCallReplicateTwice(), RouterTest.testPullReplicate(), RouterTest.testPushReplicate(), BulkDownloaderTest.testErrorHandling() tests intermittently fails
Nexus 6 | PASS | PASS | PASS | PASS |    
Nexus 5x (64bit) |  |  |  |  |    
Nexus 4 |  |  |  |  |    
Samsung S3 |  |  |  |  |   

- Note: Device's sleep mode tends to make test fails 

### Android (emulator)
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB  | Notes
-------- | -------- | -------- | -------- | -------- | -------- 
Android 6.0   (API 23/ARMv7a) |  |  |  |  |  |  
Android 6.0   (API 23/x86) | PASS | PASS | PASS | PASS |  
Android 6.0   (API 23/x86_64) | PASS |  |  | PASS (See Notes) |  RouterTest.testDatabase() intermittently fails
Android 5.1.1 (API 22/ARMv7a) |  |  |  |  |  
Android 5.0.1 (API 21/ARMv7a) |  |  |  |  |  
Android 4.4.2 (API 19/ARMv7a) |  |  |  |  |  
Android 4.4.2 (API 19/x86) |  |  |  |  |  
Android 4.1.2 (API 16/ARMv7a) |  |  |  |  |  

### Java
Platform | Custom SQLite | SQLCipher | ForestDB | Notes
-------- | -------- | -------- | -------- | -------- 
OSX 64bit (Yosemite) | PASS | PASS | PASS  | JDK 1.7.0
OSX 64bit (El Capitan) | | |  |  
Linux (Ubuntu 64bit/15.10) | PASS | PASS | PASS |  
Linux (Ubuntu 64bit/14.10) | PASS |  |  |  
Windows 64bit | PASS  |  | PASS |  JDK 1.7.0, Windows 10
Windows Server 2012 R2 |  |  | |  JDK 1.8.0 ReplicationTest.testExcessiveCheckpointingDuringPushreplication hangs(not 100% reproducible)

## ToDo Lite Test
### Android
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | ForestDB with Encryption | SQLite 1.1.0
-------- | -------- | -------- | -------- | -------- | --------  | -------- | --------
Nexus 9 (64bit) | PASS |  |  |  |    |  | 
Nexus 6 |  |  |  |  |    |  | 

## GrocerySync Test
### Android
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | ForestDB with Encryption
-------- | -------- | -------- | -------- | -------- | --------  | --------
Nexus 9 (64bit) |  |  |  |  |    |  
Nexus 6 |  |  |  |  |    |  