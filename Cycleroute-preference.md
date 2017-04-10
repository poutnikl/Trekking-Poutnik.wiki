The system of cycle route prioritization was reworked in Trekking-Poutnik v2.6. 

There is used numerical parameter **cycleroute_pref** with value range 0.0 - 1.0 as before.
The raw costfactor CF is modified as CF = CF + correction.

For non cycleroutes:               correction = cycleroute_pref.
For international cycleroutes:     correction =  boostcoef = ( 1 - CF ) * cycleroute_pref.
    For cycleroute_pref=1.0, final costfactor is always 1.0

For national cycleroutes NCN and "local" cycleroutes ( LCN, RCN ),
the correction is a weighted average of the above corrections.
correction = cycleroute_pref * ncrcoef + boostcoef * ( 1 - ncrcoef )
correction = cycleroute_pref * lcrcoef + boostcoef * ( 1 - lcrcoef )

lcrcoef = cycleroute_pref
ncrcoef = cycleroute_pref * 0.2

| CRP | CF   | CF No CR | CF LCR | CF NCR | CR iCR |
|-----|------|----------|--------|--------|--------|
| 0   | 1.00 | 1.00     | 1.00   | 1.00   | 1.00   |
| 0.2 | 1.00 | 1.20     | 1.04   | 1.01   | 1.00   |
| 0.5 | 1.00 | 1.50     | 1.25   | 1.05   | 1.00   |
| 0.8 | 1.00 | 1.80     | 1.64   | 1.13   | 1.00   |
| 1   | 1.00 | 2.00     | 2.00   | 1.20   | 1.00   |
|     |      |          |        |        |        |
| 0   | 1.50 | 1.50     | 1.50   | 1.50   | 1.50   |
| 0.2 | 1.50 | 1.70     | 1.46   | 1.41   | 1.40   |
| 0.5 | 1.50 | 2.00     | 1.63   | 1.33   | 1.25   |
| 0.8 | 1.50 | 2.30     | 2.06   | 1.29   | 1.10   |
| 1   | 1.50 | 2.50     | 2.50   | 1.30   | 1.00   |
|     |      |          |        |        |        |
| 0   | 2.00 | 2.00     | 2.00   | 2.00   | 2.00   |
| 0.2 | 2.00 | 2.20     | 1.88   | 1.82   | 1.80   |
| 0.5 | 2.00 | 2.50     | 2.00   | 1.60   | 1.50   |
| 0.8 | 2.00 | 2.80     | 2.48   | 1.46   | 1.20   |
| 1   | 2.00 | 3.00     | 3.00   | 1.40   | 1.00   |