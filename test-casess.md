# 🧪 Test Cases

| TC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|---|
| TC_001 | Verify Addition | Calculator opened | Enter 10 + 5 and click = | 10 + 5 | Result should display 15 | High | Pass |
| TC_002 | Verify Subtraction | Calculator opened | Enter 20 - 8 and click = | 20 - 8 | Result should display 12 | High | Pass |
| TC_003 | Verify Multiplication | Calculator opened | Enter 7 × 6 and click = | 7 × 6 | Result should display 42 | High | Pass |
| TC_004 | Verify Division | Calculator opened | Enter 20 ÷ 4 and click = | 20 ÷ 4 | Result should display 5 | High | Pass |
| TC_005 | Verify Decimal Calculation | Calculator opened | Enter 5.5 + 2.3 | 5.5 + 2.3 | Result should display 7.8 | Medium | Pass |
| TC_006 | Verify Negative Numbers | Calculator opened | Enter -5 + 3 | -5 + 3 | Result should display -2 | Medium | Pass |
| TC_007 | Verify Division by Zero | Calculator opened | Enter 10 ÷ 0 | 10 ÷ 0 | Error message should appear | High | Pass |
| TC_008 | Verify Invalid Characters | Calculator opened | Enter A + B | A + B | Invalid input error displayed | Medium | Pass |
| TC_009 | Verify Large Number Calculation | Calculator opened | Enter 999999 + 1 | 999999 + 1 | Result should display 1000000 | Low | Pass |
| TC_010 | Verify Clear Button | Calculator opened | Perform calculation and click C | Any values | Calculator should reset | Medium | Pass |

---

# ⚠️ Edge Case Testing

| TC ID | Edge Case | Expected Result |
|---|---|---|
| EC_001 | Empty Input | No calculation performed |
| EC_002 | Multiple Operators | Syntax error displayed |
| EC_003 | Very Large Decimal Values | Accurate calculation |