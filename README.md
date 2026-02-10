# GT2FLS + ASO for IoT-WSN (ns-3)

This repository is a **GitHub-ready** ns-3 module + scratch script implementing a practical, computationally-feasible
version of the methodology in your manuscript:

- WSN simulation in ns-3 (500 nodes, 1000×1000, IEEE 802.11, CBR, 512 bytes)
- **GT2FLS-like** (FOU interval approximation) Mamdani inference + KM-like type-reduction + centroid defuzz
- **ASO routing** over a CH graph with discrete-path mutation (explore/exploit)

> NOTE: A full generalized type-2 fuzzy engine (full secondary MF and exact KM for every fired set) is extremely heavy
> for ns-3 at this scale. This implementation follows the same pipeline and table parameters but uses an interval/FOU
> approximation that is standard for performant simulation.

## How to use
1) Copy `src/gt2fls-aso` into your ns-3 `src/` folder  
2) Copy `scratch/gt2fls_aso_wsn.cc` into your ns-3 `scratch/` folder  

From your ns-3 root:
```bash
./ns3 configure --enable-examples
./ns3 build
./ns3 run scratch/gt2fls_aso_wsn
```

## Tuning knobs
- `Gt2FlsApprox::Params` in `gt2fls.h`: `fouWidth`, `kmMaxIter`, `kmTol`
- `AsoRouter::Params` in `aso.h`: `popSize`, `maxIter`, `pollinationProb`, `wStart`, `wEnd`, `maxHops`
- `WsnClusterRouter::Params` in `wsn-cluster-router.h`: rounds, CH fraction, tx range, energy constants, etc.

## Files
- `src/gt2fls-aso/model/gt2fls.*` : fuzzy scoring
- `src/gt2fls-aso/model/aso.*`    : ASO path optimizer
- `src/gt2fls-aso/model/wsn-cluster-router.*` : round-based clustering + routing policy
- `src/gt2fls-aso/helper/*` : helper to install router
- `scratch/gt2fls_aso_wsn.cc` : runnable scenario

## Output
The scratch program prints total received bytes at the sink (node 0). You can add FlowMonitor and metrics logging
to reproduce figures/tables.
