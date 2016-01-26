
## Android Functional Test
https://github.com/couchbase/couchbase-lite-java-core/issues/908#issue-125718509

## Android/Java 1.2 zip file distribution
https://github.com/couchbase/couchbase-lite-java-core/issues/938

## Unit Test
### Android (real device)
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | Notes
-------- | -------- | -------- | -------- | -------- | -------- 
Nexus 9 (Android 6.0.1/API 23 / 64bit / tablet) | PASS | PASS | PASS | PASS | Tips: Once test became bad state, it needs to delete test app from device. It seems old db files might causes problem. The problem could be caused by the device enters sleep mode.
Nexus 6 (Android 6.0.1/API 23) | PASS | PASS | PASS | PASS |    
Nexus 5x (Android 6.0.1/API 23 / 64bit) | PASS | PASS | PASS | PASS |
Nexus 4 (Android 5.1.1/API 22 / 32bit) | PASS | PASS | PASS  | PASS |
Samsung S3 (Android 4.1.2/API 16) | PASS | PASS | PASS | PASS | re-run after fixing 930 
Motorola Xoom (Android 4.1.2/API 16) | PASS | PASS  | PASS | PASS | by fixing the [issue](https://github.com/couchbase/couchbase-lite-java-core/issues/930), all test can be passed.
- Note: Device's sleep mode tends to make test fails 

### Android (emulator)
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB  | Notes
-------- | -------- | -------- | -------- | -------- | -------- 
Android 6.0   (API 23/ARMv7a) | PASS | PASS | PASS | PASS |  |  
Android 6.0   (API 23/x86) | PASS | PASS | PASS | PASS |  
Android 6.0   (API 23/x86_64) | PASS | PASS | PASS | PASS |  RouterTest.testDatabase() intermittently fails
Android 5.1.1 (API 22/ARMv7a) | PASS | PASS | PASS | PASS |  
Android 5.0.1 (API 21/ARMv7a) | PASS | PASS | PASS | PASS |  
Android 4.4.2 (API 19/ARMv7a) | PASS | PASS | PASS | PASS |  
Android 4.4.2 (API 19/x86) | PASS | PASS | PASS | PASS |  
Android 4.1.2 (API 16/ARMv7a) | PASS | PASS | PASS | PASS | Run test per storage type separately. It seems sqlite and forestdb test together makes test fragile with old Android api

### Java
Platform | Custom SQLite | SQLCipher | ForestDB | Notes
-------- | -------- | -------- | -------- | -------- 
OSX 64bit (Yosemite) | PASS | PASS | PASS | JDK 1.7.0
OSX 64bit (El Capitan) | PASS | PASS | PASS | JDK 1.7.0. **testGoOffline intermittently hangs.**
Linux (Ubuntu 64bit/15.10) |PASS | PASS | PASS |  JDK 1.8.0
Linux (Ubuntu 64bit/14.04) | PASS | PASS | PASS |  JDK 1.7.0
Windows 10 64 bits | PASS  | PASS | PASS |  JDK 1.7.0
Windows Server 2012 R2 | PASS | PASS | PASS |  JDK 1.8.0 ReplicationTest.testExcessiveCheckpointingDuringPushreplication hangs (not 100% reproducible). This test hangs frequently if sqlite and forestdb test run together. individual test mode can not cause this. This issue was caused by [#930](https://github.com/couchbase/couchbase-lite-java-core/issues/930)

## Android ToDo Lite Test
### Replication Test against Sync Gateway v1.2.0
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | ForestDB with Encryption | SQLite 1.1.0
-------- | -------- | -------- | -------- | -------- | --------  | -------- | --------
Nexus 9 (64bit) | PASS | PASS | NG (NOTE: Attachment is not pushed https://github.com/couchbase/couchbase-lite-java-core/issues/947) | PASS | NG (Same issue with SQLCipher version) | PASS

### Database upgrade test
Platform | SQLite 1.1 -> SQLite  1.2 | SQLite 1.1 -> ForestDB 1.2 | SQLite 1.2 -> ForestDB 1.2 | ForestDB 1.2 -> SQLite 1.2 (Not Allow) 
-------- | -------- | -------- | -------- | -------- 
Genymotion Emulator | PASS | PASS | PASS |  NOT SUPPORTED

### Database upgrade test
Platform | SQLite 1.2 -> SQLCipher 1.2 | ForestDB 1.2 -> ForestDB (Encryption) | SQLCipher 1.2 -> SQLite 1.2 | ForestDB (Encryption) 1.2 -> ForestDB |
-------- | -------- | -------- | -------- | -------- 
Genymotion Emulator | NOT SUPPORTED | NOT SUPPORTED | NOT SUPPORTED | NOT SUPPORTED 

NOTE: Upgrade from non-encrypted database to encrypted database is not supported.

## Android GrocerySync Test
### Replication Test against Sync Gateway v1.2.0
Platform | System SQLite | Custom SQLite | SQLCipher | ForestDB | ForestDB with Encryption | SQLite 1.1.0
-------- | -------- | -------- | -------- | -------- | --------  | -------- | --------
Nexus 9 (64bit) | PASS |  |  |  |    |  | 
