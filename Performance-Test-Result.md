# CBL Android

SQLite

|Test                    |Parameters                       |1.2.1 (ms)         |1.3.0 (ms)         |
|------------------------|---------------------------------|-------------------|-------------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |890(1735)          |799(1522)          |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |4939(8227)         |4739(9600)         |
|Test03_ReadDocs         |dz=1000, nd=1000                 |445(750)           |449(808)           |
|Test04_CreateAttachments|az=500000, nd=100                |1145(2731)         |1122(2688)         |
|Test05_ReadAttachments  |az=500000, nd=100                |514(966)           |507(978)           |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |4427(11496)        |1421(1917)         |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1557(1636)         |1206(1571)         |
|Test08_DocRevisions     |dz=100, nu=25                    |17969(16277)       |16447(20083)       |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |49(48)             |54(116)            |
|Test10_DeleteDB         |dz=1000, nd=1000                 |5(9)               |10(11)             |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |7843(8749)         |7588(10536)        |
|Test12_IndexView        |nd=1000                          |295(624)           |298(582)           |
|Test13_QueryView        |nd=1000                          |29(54)             |32(57)             |
|Test14_ReduceView       |nd=1000                          |49(82)             |31(89)             |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |15(29)             |30(33)             |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|3401(4718)         |1329(2203)         |

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)         |1.3.0 (ms)         |
|------------------------|---------------------------------|-------------------|-------------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |378(659)           |383(802)           |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |4910(8000)         |5500(6626)         |
|Test03_ReadDocs         |dz=1000, nd=1000                 |208(322)           |191(297)           | 
|Test04_CreateAttachments|az=500000, nd=100                |1093(2486)         |1050(2712)         |
|Test05_ReadAttachments  |az=500000, nd=100                |456(1050)          |434(977)           |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1281(1127)         |1241(1376)         |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |1718(1833)         |1244(1278)         |
|Test08_DocRevisions     |dz=100, nu=25                    |11362(19968)       |11065(16341)       |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |227(252)           |193(273)           |
|Test10_DeleteDB         |dz=1000, nd=1000                 |4(18)              |3(10)              |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |5573(4950)         |5050(8680)         |
|Test12_IndexView        |nd=1000                          |239(359)           |198(459)           |
|Test13_QueryView        |nd=1000                          |35(63)             |33(94)             |
|Test14_ReduceView       |nd=1000                          |52(89)             |53(105)            |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |41(110)            |41(81)             |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|415(590)           |415(844)           |

###Note
- v1.2.1/1.3.0: All tests ran on an Nexus 6P with Android 6.0.1
- Number in () is measured by using Nexus 6 with Android 6.0.1

###Parameters
- dz=doc size
- nd=number of docs
- az=attachment size
- na=number of attachments per doc
- nrev = number of revisions per doc
- nr=number of test rounds
- nu=number of updates
