# Featured

See [Remark 30](https://tches.iacr.org/plugins/generic/pdfJsViewer/pdf.js/web/viewer.html?file=https%3A%2F%2Ftches.iacr.org%2Findex.php%2FTCHES%2Farticle%2Fdownload%2F13623%2F12912%2F18921#remark.30) and [Remark 31](https://tches.iacr.org/plugins/generic/pdfJsViewer/pdf.js/web/viewer.html?file=https%3A%2F%2Ftches.iacr.org%2Findex.php%2FTCHES%2Farticle%2Fdownload%2F13623%2F12912%2F18921#remark.31).

In the following examples, key recovery is typically possible with the provided number of signatures `n_inf`.
However, `n_inf` is neither optimized to be minimal nor guaranteed to suffice for every `seed`.

```@example
using LeakyMLDSA

for (p_err, lambda, n_inf) in [
    (0.00, 4,     1_500),
    (0.00, 5,     3_000),
    (0.00, 6,     6_000),
    (0.00, 7,     9_000),
    (0.00, 8,    12_000),
    (0.45, 4,   200_000),
    (0.45, 5,   400_000),
    (0.45, 6,   800_000),
    (0.45, 7, 1_600_000),
    (0.45, 8, 3_200_000),
]
    @info "running attack" p_err lambda n_inf

    elapsed = @elapsed result = begin
        mldsa = MLDSA44(; p_err, lambda)
        sigs = Signatures(mldsa; count = n_inf, seed = 0)

        attack = ContinuousNLPAttack(sigs)

        attack = CombinatorialNLPAttack(sigs;
            initial_guess = key_guess(run_attack(attack)), timeout = 300)

        run_attack(attack)
    end

    if attack_succeeded(result)
        @info "succeeded in $(elapsed) s"
    else
        @warn "failed in $(elapsed) s" sig_violations(result) key_violations(result)
    end
end
```
