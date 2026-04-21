# Certified Argo Project Associate (CAPA) — Study Repository

Exam preparation workspace for the CAPA certification, aligned with the LFS256 course: **DevOps and Workflow Management with Argo**.

Reference repo: https://gitlab.com/cncf-exams/certified-argo-project-associate-capa

---

## Exam Weight Distribution

| Domain          | Weight | Questions (of 40) |
|-----------------|--------|-------------------|
| Argo Workflows  | 36%    | ~14               |
| Argo CD         | 34%    | ~14               |
| Argo Rollouts   | 18%    | ~7                |
| Argo Events     | 12%    | ~5                |

---

## Structure

```
capa-exam-ai/
├── argo-workflows/
│   ├── labs/       # YAML manifests and hands-on exercises
│   └── notes/      # Concepts, architecture, key takeaways
├── argo-cd/
│   ├── labs/
│   └── notes/
├── argo-rollouts/
│   ├── labs/
│   └── notes/
├── argo-events/
│   ├── labs/
│   └── notes/
└── practice-exam.md   # 40-question practice exam with answers
```

---

## Study Approach

1. Read the notes in each domain folder
2. Apply concepts by working through the labs (YAML files)
3. Test knowledge with `practice-exam.md`
4. Reference official docs for gaps:
   - [Argo Workflows](https://argoproj.github.io/argo-workflows/)
   - [Argo CD](https://argo-cd.readthedocs.io/)
   - [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
   - [Argo Events](https://argoproj.github.io/argo-events/)
