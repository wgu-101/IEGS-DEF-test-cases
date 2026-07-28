# IEGS dynamic energy flow test cases

Parameters of the two integrated electricity and gas system test cases.

| File | Gas network | Power system |
|---|---|---|
| `case1_133node_118bus.xlsx` | 134 nodes, 132 pipelines, 1 compressor | 118 buses, 186 branches, 54 generators |
| `case2_254node_300bus.xlsx` | 254 nodes, 252 pipelines, 1 compressor | 300 buses, 411 branches, 77 generators |

Each workbook holds one sheet per data table: `setting`, `node`, `pipe`, `pump`, `GT`, `P2G`, `bus`, `branch`, `gen`.

Units: `p` in MPa, `fl` and `fs` in kg/s, `Diameter` and `Length` in m, `Friction` dimensionless; electrical quantities in MW, Mvar and per unit on `baseMVA`.

Node type 3 is the pressure-controlled slack, 2 a node with a prescribed supply `fs`, 1 a node with a prescribed draw `fl`. Bus type 3 is the slack, 2 PV, 1 PQ.

All indices are 1-based.
