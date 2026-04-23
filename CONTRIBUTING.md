# Contributing

Thanks for your interest in contributing to **Awesome Graph-Agnostic Learning**. This list thrives
on community curation — every meaningful paper you add helps researchers working on the same
problems find each other.

## What to Contribute

Suitable contributions include:

- **Research papers** — peer-reviewed, on arXiv, or published at major venues (ICML, NeurIPS, ICLR,
  KDD, ICCV, CVPR, AAAI, IJCAI, WWW, AISTATS, TMLR, JMLR, etc.)
- **Code repositories** that implement graph-agnostic methods
- **Benchmarks & datasets** relevant to cross-graph generalisation
- **Tutorials, blog posts, or lecture notes** of sufficient depth
- **Corrections** to existing entries (wrong authors, broken links, better primary sources)

## Scope

An entry should **clearly relate to graph-agnostic learning** — i.e. the method, model, or
resource should be useful for reasoning about *multiple* graphs rather than being tied to a
single graph instance. Work that is purely about single-graph learning (node classification on
Cora, link prediction on OGBL-Collab) is typically **out of scope** unless it introduces
techniques explicitly designed for transfer.

When in doubt, include a one-line rationale in your PR description.

## Entry Format

All entries should follow this format:

```markdown
- **Paper Title** · *First Author et al., Venue Year* · [paper](https://arxiv.org/abs/XXXX.XXXXX) · [code](https://github.com/...)
```

Optional extras (use sparingly, only if they add real value):

- `· [project page](url)` for projects with demo sites
- `· [slides](url)` for talks
- `· [video](url)` for conference presentations

## Style Guidelines

- **Alphabetical or chronological** within each subsection — prefer chronological (newest first)
  unless the section is already alphabetical.
- **Avoid emoji spam** in entries — reserve them for section headers.
- **Consistent author format**: `Last et al.` for multi-author papers; full names for the first author only.
- **One entry per paper** — if a paper fits multiple sections, place it in the most specific one
  and (if needed) add a `See also:` line in the related section.

## Adding a New Section

If you think a new category is warranted, open an Issue first to discuss — we want to keep the
taxonomy coherent.

## Code of Conduct

Be kind. Assume good faith. No harassment, no self-promotion beyond adding your own good paper.

---

Thank you for helping build this resource.
