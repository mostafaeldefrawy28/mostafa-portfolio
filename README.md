# Mostafa ElDefrawy — Cloud & DevOps Portfolio

[![CI](https://github.com/mostafaeldefrawy28/mostafa-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/mostafaeldefrawy28/mostafa-portfolio/actions/workflows/ci.yml)

Single-page Cloud & DevOps portfolio for Mostafa ElDefrawy (Cairo, Egypt · open to remote).
One self-contained HTML file — inline CSS, no build step, no external dependencies — served on Vercel.

**Live site:** https://mostafa-portfolio-defo3.vercel.app/

## What's inside

- **About** — Cloud & DevOps profile focused on AWS, Azure, Kubernetes, Terraform, CI/CD and GitOps
- **Technical skills** — cloud, containers, IaC, CI/CD, observability, security, systems and databases
- **Projects** — Kubernetes delivery, infrastructure automation, observability and DevSecOps. The project cards link to the [EC2 reporting changes](https://github.com/mostafaeldefrawy28/terraform-security-aws-cost-optimization/pull/8), [Minikube alert delivery test](https://github.com/mostafaeldefrawy28/kubernetes-monitoring-stack/pull/12) and [ECS secret handling changes](https://github.com/mostafaeldefrawy28/microservices-devsecops/pull/38).
- **Experience & education** — freelance DevOps work, B.Sc. in Artificial Intelligence,
  DevOps Engineering Professional Certificate (Route Academy)
- **Contact** — email, phone, LinkedIn, GitLab and GitHub links on the page

## Run locally

```bash
python3 -m http.server 8000
# then open http://127.0.0.1:8000/
```

## Editing

Everything lives in `index.html`. Keep it self-contained (inline CSS/JS only),
and keep project metrics accurate and defensible.

The CV (`Mostafa_ElDefrawy_CV.pdf`) is linked from the hero and contact sections. Both links use a relative path so the PDF works on Vercel and under the GitHub Pages project path.
