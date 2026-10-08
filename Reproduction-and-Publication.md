The synthetic audit runs independently of the production chemistry and training stack. Use the research branch and a separate Python environment. Heavy chemistry or training work belongs on approved compute resources after scheduler discovery, not a login node.

## Reproduce checkpoint 01

```bash
git switch research/precision-conditioned-increments
python -m pip install -r benchmarks/precision_conditioning/requirements.txt
python benchmarks/precision_conditioning/audit.py --dry-run
python benchmarks/precision_conditioning/audit.py --output runs/precision-conditioning/audit.json
python benchmarks/precision_conditioning/build_report.py runs/precision-conditioning/audit.json
python benchmarks/precision_conditioning/plot.py runs/precision-conditioning/audit.json
python -m pytest tests/test_precision_conditioning_audit.py tests/test_precision_conditioning_pages.py -q
```

The original numerical audit has seven focused tests. The Pages publisher has separate smoke tests. Full repository verification also needs the production dependencies, including Torch and Cantera; focused tests do not replace it.

## Build the review site

```bash
python benchmarks/precision_conditioning/publish_pages.py runs/precision-conditioning/audit.json --output runs/research-pages --dry-run
python benchmarks/precision_conditioning/publish_pages.py runs/precision-conditioning/audit.json --output runs/research-pages
```

The publisher consumes the audit JSON and adjacent figure. It generates the landing page, complete report, downloadable audit and publication metadata. It does not upload files, invoke Git or access credentials.

## Deployment boundary

The current research site is served from the root of the `research-pages` branch. Publish only the generated site files to that branch, then check the GitHub Pages build and the public URLs. Keep scientific code on the research branch and review it through the draft PR; publishing a report does not merge the research code into `main`.

The repository also has an existing documentation Pages workflow. Before changing the repository-wide docs deployment, reconcile that workflow with this research site so one deployment does not replace the other unexpectedly. The current research deployment does not modify `main`.

Wiki content has its own Git history at `DFODE-kit.wiki.git`. Keep it a concise guide; use links to versioned source and checkpoint evidence instead of duplicating every experiment log.
