# CBL Android

SQLite

|Test                    |Parameters                       |1.2.1 (ms)         |1.3.0 (ms)         |1.3.1 (ms)         |1.4.0 (ms)         |
|------------------------|---------------------------------|-------------------|-------------------|-------------------|-------------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |1735               |1522               |1654               |1627               |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |8227               |9600               |9398               |7617               |
|Test03_ReadDocs         |dz=1000, nd=1000                 |750                |808                |778                |682                |
|Test04_CreateAttachments|az=500000, nd=100                |2731               |2688               |2800               |2844               |
|Test05_ReadAttachments  |az=500000, nd=100                |966                |978                |1084               |999                |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |11496              |1917(1246)         |1501               |1779               |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |~~1636~~           |~~1571(1363)~~     |5110               |3356               |
|Test08_DocRevisions     |dz=100, nu=25                    |16277              |20083              |20915              |16345              |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |48                 |116                |116                |79                 |
|Test10_DeleteDB         |dz=1000, nd=1000                 |9                  |11                 |14                 |7                  |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |8749               |10536              |10750              |8476               |
|Test12_IndexView        |nd=1000                          |624                |582                |535                |465                |
|Test13_QueryView        |nd=1000                          |54                 |57                 |109                |51                 |
|Test14_ReduceView       |nd=1000                          |82                 |89                 |96                 |76                 |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |29                 |33                 |37                 |28                 |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|4718               |2203               |2404               |2121               |

ForestDB

|Test                    |Parameters                       |1.2.1 (ms)         |1.3.0 (ms)         |1.3.1 (ms)         |1.4.0 (ms)         |
|------------------------|---------------------------------|-------------------|-------------------|-------------------|-------------------|
|Test01_CreateDocs       |dz=1000, nd=1000                 |659                |802                |619                |695                |
|Test02_CreateDocsNoTrans|dz=1000, nd=1000                 |8000               |6626               |7469               |4597               |
|Test03_ReadDocs         |dz=1000, nd=1000                 |322                |297                |254                |240                |
|Test04_CreateAttachments|az=500000, nd=100                |2486               |2712               |2675               |2287               |
|Test05_ReadAttachments  |az=500000, nd=100                |1050               |977                |971                |919                |
|Test06_PushReplication  |dz=1000, az=0, nd=1000           |1127               |1376( 1385)        |1179               |1096               |
|Test07_PullReplication  |dz=1000, az=0, nd=1000           |~~1833~~           |~~1278(1357)~~     |2859               |1968               |
|Test08_DocRevisions     |dz=100, nu=25                    |19968              |16341              |19086              |12503              |
|Test09_LoadDB           |dz=1000, nu=1000, nr=5           |252                |273                |186                |194                |
|Test10_DeleteDB         |dz=1000, nd=1000                 |18                 |10                 |18                 |6                  |
|Test11_DeleteDocs       |dz=1000, nd=1000                 |4950               |8680               |6875               |4266               |
|Test12_IndexView        |nd=1000                          |359                |459                |252                |263                |
|Test13_QueryView        |nd=1000                          |63                 |94                 |59                 |63                 |
|Test14_ReduceView       |nd=1000                          |89                 |105                |134                |88                 |
|Test15_AllDocsQuery     |dz=1000, nd=1000                 |110                |81                 |73                 |71                 |
|Test16_CompactDB        |dz=1000, az=100000, na=1, nrev=25|590                |844                |498                |491                |

###Note
- Device: Nexus 6 with Android 6.0.1
- Test07_PullReplication result with v1.3.0 is invalid test because of the [issue](https://github.com/couchbase/couchbase-lite-android/issues/955)
- Test07_PullReplication result which were measured with test version 1.3.0 are invalid test because of [link](https://github.com/couchbase/couchbase-lite-android/commit/c690c74581a5d79d32678b3582ecec5d51283def).

###Parameters
- dz=doc size
- nd=number of docs
- az=attachment size
- na=number of attachments per doc
- nrev = number of revisions per doc
- nr=number of test rounds
- nu=number of updates