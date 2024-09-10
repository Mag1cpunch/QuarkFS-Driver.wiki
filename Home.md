### Superblock structure:
| Offset        | Size in bytes           | Field  |
| ------------- |:-------------:| -----:|
| 0 | 3 | JMP instruction |
| 3 | 3 | Signature |
| 6 | 2 | Bytes per sector |
| 8 | 2 | Sectors per clusters |
| 10 | 8 | Sector count |
| 18 | 8 | Root entry count |
| 26 | 1 | Media type |
| 27 | 8 | Indexes per table |
| 35 | 8 | First table pointer |
| 43 | 8 | Last free index pointer |
| 51 | 8 | Last recorded entries limit |
| 59 | 8 | Index log pointer |
| 67 | 1 | Extended boot code exist(can be 0 - false or 1 - true) |
| 68 | 441 | Boot code |
| 509 | 3 | Extended boot code JMP instruction |