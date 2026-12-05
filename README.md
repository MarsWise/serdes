# serdes

Parameterized BH+BSV SerDes PCS with 8b/10b codec, K28.5 comma detection, PRBS-7/15 BIST, and `RegIf` control registers.

## Parameters & Features

| Knob | Kind | Default | Description |
| :--: | :--: | :--: | :--: |
| `width` | `param` (`[8, 10]`) | `10` | Parallel lane width |
| `prbs` | `feature` (`bool`) | `true` | PRBS-7 / PRBS-15 generator and checker |
| `code8b10b` | `feature` (`bool`) | `true` | 8b/10b codec and K28.5 comma detection |
