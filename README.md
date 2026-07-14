# fat-child-bmi

## 🧪 Dosing Logic Engine
The application employs a robust mathematical model to determine the appropriate weight base for dosing:

| Drug Category | Dosing Weight Basis | Correction Factor (F) |
| :--- | :--- | :--- |
| **Aminoglycosides** | ABW | 0.4 |
| **Vancomycin** | TBW | N/A |
| **Phenytoin (Loading)** | ABW | 0.3 |
| **Furosemide** | IBW | N/A |

*Logic: $ABW = IBW + F \times (TBW - IBW)$*
