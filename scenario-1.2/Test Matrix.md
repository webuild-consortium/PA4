## MVP Test Matrix – PA4 Scenario 2

Which companies demo against each other in the MVP. One Seller is always matched with one Buyer: the Seller issues the eInvoice and eReceipt, the Buyer receives them. Each company uses its own Business Wallet (EBW), which can have one or several tech providers.

![PA4 Scenario 2 – MVP constellations](PA4_Scenario2_Constellation.png)

### Participants

| Company          | Intermediary | Business Wallet – tech provider(s) | Status |
|:-----------------|:-------------|:-----------------------------------|:------:|
| DATEV (DE)       | DATEV        | T-Systems                          |   ✅    |
| Bosch (DE)       | –            | Procivis                           |   ✅    |
| SBB (CH)         | –            | Spherity, Procivis                 |   ✅    |
| Sage Company A   | Sage         | Procivis                           |   ✅    |
| Sage Company B   | Sage         | Procivis                           |   ✅    |
| Sphereon Company | –            | Sphereon                           |   ⏳    |

Where an intermediary is involved (DATEV, Sage), the company is connected through the intermediary, which in turn uses a tech provider for the Business Wallet.

**Sphereon Company** is a placeholder. It is to be confirmed: Sphereon still needs to run the PA3 flow (incl. onboarding), and the company is not yet known.

### Matrix (rows = Buyer, columns = Seller)

| Buyer ↓ / Seller →   | DATEV (DE) | Bosch (DE) | SBB (CH) | Sage Company A | Sphereon Company |
|:---------------------|:----------:|:----------:|:--------:|:--------------:|:----------------:|
| **DATEV (DE)**       |     –      |     ✅      |          |                |        ⏳         |
| **Bosch (DE)**       |     ✅      |     –      |    ✅     |       ⏳        |        ⏳         |
| **SBB (CH)**         |            |     ✅      |    –     |                |        ⏳         |
| **Sage Company B**   |            |     ⏳      |          |       ✅        |                  |
| **Sphereon Company** |     ⏳      |     ⏳      |    ⏳     |                |        –         |

✅ planned · ⏳ to be confirmed · – same company · empty = no demo

### Demo pairs


<img width="2720" height="1600" alt="image" src="https://github.com/user-attachments/assets/94135d44-17a4-488e-8a1b-989eaf61e232" />
