# Operator Runbook

This page is for recurring execution, validation, and release readiness.

For first-time setup, use [Getting Started](Getting-Started).

## Standard Daily Flow

1. Set active profile and scope:

```bash
profiles list
profiles set <profile_name>
compartments set
```

2. Enumerate baseline data:

```bash
modules run enum_comp --save
modules run enum_all --download --get --comp --opengraph
```

3. Build OpenGraph output:

```bash
modules run enum_oracle_cloud_hound_data --reset --out opengraph.json
```

4. Export operator review artifacts:

```bash
data export excel --out-dir ./report_excel
```

## Auto-Save Behavior

- `module_auto_save` defaults to `true`.
- Use `--no-save` for dry runs.

```bash
configs get module_auto_save
configs set module_auto_save false
modules run enum_identity --no-save
```

## Output Location Guidelines

- Default output root:
  `./ocinferno_output`
- Prefer explicit output paths for repeatable investigations:

```bash
modules run enum_oracle_cloud_hound_data --out ./artifacts/opengraph.json
data export json --out-dir ./artifacts/export_json
```

- Default OpenGraph export path (without `--out`):
  `./ocinferno_output/<workspace_id>_<workspace_name>/exports/opengraph/<compartment_or_tenancy_ocid>/bloodhound/oracle_cloud_hound.json`

## Release Gate (OpenGraph + Core)

Run before merging graph-model or edge-behavior changes:

```bash
PYTHONPATH=. pytest -q \
  tests/integration/opengraph_golden_iam/test_opengraph_golden_scenarios.py \
  tests/integration/opengraph_basic_group_membership/test_group_membership_graph_builder.py \
  tests/integration/opengraph_dynamic_group_membership/test_dynamic_group_membership_graph_builder.py \
  tests/integration/test_smoke_export_and_logging_pipeline.py

PYTHONPATH=. pytest -q tests/unit
```

## Golden Refresh Procedure

When a behavior change is intentional:

```bash
OCINFERNO_REGEN_GOLDEN=1 PYTHONPATH=. pytest -q \
  tests/integration/opengraph_golden_iam/test_opengraph_golden_scenarios.py \
  tests/integration/opengraph_basic_group_membership/test_group_membership_graph_builder.py \
  tests/integration/opengraph_dynamic_group_membership/test_dynamic_group_membership_graph_builder.py
```

Then rerun the full release gate commands above.

## Troubleshooting Quick Checks

1. Missing OpenGraph edges:
   verify source module tables were saved (`--save` or `module_auto_save=true`).
2. Identity-domain edge gaps:
   rerun `enum_identity --save` in the target scope.
3. Empty graph sections:
   confirm whether `--include-all` is needed for your analysis mode.
4. Golden mismatches:
   only use `OCINFERNO_REGEN_GOLDEN=1` when behavior changes are intentional.

## Related References

- Module flags: [CLI Module Reference](CLI-Module-Reference)
- Graph internals: [OpenGraph - Node/Edge Tables](OpenGraph-Node-Edge-Tables)
- Conditional behavior: [OpenGraph - IAM Conditionals](IAM-Conditionals)
