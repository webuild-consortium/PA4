## MVP Test Matrix – PA4 Scenario 2

Which companies demo against each other in the MVP. One Seller is always matched with one Buyer: the Seller issues the eInvoice and eReceipt, the Buyer receives them. Each company uses its own Business Wallet (EBW), which can have one or several tech providers.

![PA4 Scenario 2 – MVP constellations](PA4_Scenario2_Constellation.svg)

### Participants

| Company          | Business Wallet – tech provider(s) | Status |
|:-----------------|:-----------------------------------|:------:|
| DATEV (DE)       | T-Systems                          |   ✅    |
| Bosch (DE)       | Procivis                           |   ✅    |
| SBB (CH)         | Spherity, Procivis                 |   ✅    |
| Sage Company A   | Procivis (via intermediary Sage)   |   ✅    |
| Sage Company B   | Procivis (via intermediary Sage)   |   ✅    |
| Sphereon Company | Sphereon                           |   ⏳    |

**Sphereon Company** is a placeholder. It is to be confirmed with Sphereon 

### Matrix (rows = Buyer, columns = Seller)

| Buyer ↓ / Seller →   | DATEV (DE) | Bosch (DE) | SBB (CH) | Sage Company A | Sphereon Company |
|:---------------------|:----------:|:----------:|:--------:|:--------------:|:----------------:|
| **DATEV (DE)**       |     –      |     ✅      |          |                |        ⏳         |
| **Bosch (DE)**       |     ✅      |     –      |    ✅     |       ⏳        |        ⏳         |
| **SBB (CH)**         |            |     ✅      |    –     |                |        ⏳         |
| **Sage Company B**   |            |     ⏳      |          |       ✅        |                  |
| **Sphereon Company** |     ⏳      |     ⏳      |    ⏳     |                |        –         |

✅ planned · ⏳ to be confirmed · – same company · empty = no demo

