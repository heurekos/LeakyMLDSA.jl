# Required Signatures

*Determination of the number of informative signatures required for key recovery using the NLP attack.*

The data files `data/{exact,noisy}/{MLDSA44,MLDSA65,MLDSA87}.json` were generated using a beta version of this package.
Since generating these files was computationally expensive, we did not regenerate them using the current version.
We include these files merely to document the values shown in [Figure 10](https://tches.iacr.org/plugins/generic/pdfJsViewer/pdf.js/web/viewer.html?file=https%3A%2F%2Ftches.iacr.org%2Findex.php%2FTCHES%2Farticle%2Fdownload%2F13623%2F12912%2F18921#figure.10) and [Figure 11](https://tches.iacr.org/plugins/generic/pdfJsViewer/pdf.js/web/viewer.html?file=https%3A%2F%2Ftches.iacr.org%2Findex.php%2FTCHES%2Farticle%2Fdownload%2F13623%2F12912%2F18921#figure.11), which the code below computes from these files.

### Helper Functions

```@example required_signatures
using DataFrames
using JSON
using LeakyMLDSA
using Plots
using PrettyTables

parameter_sets = ["MLDSA44", "MLDSA65", "MLDSA87"]

function statistics(identifier; dir = joinpath(pkgdir(LeakyMLDSA), "data"))
    df = DataFrame(; lambda = Int[], p_err = Float64[], nsigs = Int[])

    for experiment in JSON.parsefile(joinpath(dir, "$(identifier).json"))
        p = experiment["parameters"]
        push!(df, (p["lambda"], p["p_err"],
            minimum(r["nsigs"] for r in experiment["history"] if r["success"])))
    end

    return combine(groupby(df, [:lambda, :p_err]),
        :nsigs => (v -> sum(v) / length(v)) => :mean,
        :nsigs => minimum => :min,
        :nsigs => maximum => :max)
end

function print_statistics(df, title)
    println()
    pretty_table(df;
        title = title,
        column_labels = ["λ", "p_err", "Average", "Minimum", "Maximum"],
        formatters = [fmt__printf("%.2f", [2]), fmt__printf("%.0f", [3])],
        minimum_data_column_widths = [0, 0, 10, 10, 10],
        display_size = (-1, -1))
end

function plot_exact_statistics(df, title)
    return plot(df.lambda, df.mean;
        ribbon = (df.mean .- df.min, df.max .- df.mean),
        yaxis = :log2, yticks = 2 .^ (9:3:30),
        marker = :circle, label = false,
        title = title, xlabel = "λ", ylabel = "signatures")
end

function plot_noisy_statistics(df, title)
    p = plot(; yaxis = :log2, yticks = 2 .^ (9:3:30),
        xticks = 0:0.1:0.5, xlabel = "p_err", ylabel = "signatures",
        title = title, legend = :topleft)

    for lambda in reverse(unique(df.lambda))
        sub = df[df.lambda .== lambda, :]
        plot!(p, sub.p_err, sub.mean;
            ribbon = (sub.mean .- sub.min, sub.max .- sub.mean),
            marker = :circle, label = "λ = $lambda")
    end

    return p
end

function save_plots(plots, filename)
    savefig(plot(plots...;
        layout = (3, 1), size = (600, 900), margin = 5Plots.mm), filename)
    return nothing
end

nothing # hide
```

### Exact Leakage

Across 100 experiments per row, we obtain for the number of signatures required for key recovery:

```@example required_signatures
plots = []
for parameter_set in parameter_sets
    df = statistics("exact/$(parameter_set)")
    print_statistics(df, parameter_set)
    push!(plots, plot_exact_statistics(df, parameter_set))
end

save_plots(plots, "exact.svg")
```

```@raw html
<img src="../exact.svg" style="width: 100%; height: auto; margin-top: 5mm;">
```

### Noisy Leakage

Across 10 experiments per row, we obtain for the number of signatures required for key recovery:

```@example required_signatures
plots = []
for parameter_set in parameter_sets
    df = statistics("noisy/$(parameter_set)")
    print_statistics(df, parameter_set)
    push!(plots, plot_noisy_statistics(df, parameter_set))
end

save_plots(plots, "noisy.svg")
```

```@raw html
<img src="../noisy.svg" style="width: 100%; height: auto; margin-top: 5mm;">
```
