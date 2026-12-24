# Formal Lean 4 Proof: `d <= 27` for Microsoft `Det152` `[[912, 6]]` 4D Geometric Code

This repository contains a standalone, zero-dependency Lean 4 (`v4.33.1`) kernel-verified proof tightening the code-capacity distance upper bound of the **Det152** 4D loop-only toric code (`[[912, 6, <=30]]`) from Table 1 of Aasen, Hastings, Kliuchnikov, Bello-Rivas et al., *A Topologically Fault-Tolerant Quantum Computer with Four Dimensional Geometric Codes* (`arXiv:2506.15130v1`) from **`d <= 30` down to `d <= 27`** (both `d_Z <= 27` and `d_X <= 27`).

This lowers the guaranteed code-capacity error correction of `Det152` from `14` errors to `13` errors (`floor((27 - 1) / 2) = 13`).

## Verification

Requires only bare Lean 4 (`leanprover/lean4:v4.33.1`, zero Mathlib, zero external packages, zero `sorry`, zero `native_decide`):

```bash
lean MSFT_Det152_d27.lean
```

Exit code `0` with zero output confirms all 10 kernel-checked theorems:
- Exact HNF lattice `L = [[1,0,0,115],[0,1,0,124],[0,0,1,136],[0,0,0,152]]` (`Det = 152`, `n = 912`, `608` X-checks, `608` Z-checks).
- `det152_vZ_weight`, `det152_vZ_in_kerHX`, `det152_uX_in_kerHZ`, `det152_vZ_nontrivial` (`d_Z <= 27`).
- `det152_vX_weight`, `det152_vX_in_kerHZ`, `det152_uZ_in_kerHX`, `det152_vX_nontrivial` (`d_X <= 27`).

## Attribution

Ravipati Ajay Kumar, RKR Networks.
