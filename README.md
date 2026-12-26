<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img src="assets/terminal-light.svg" alt="Douglas Ejiroghene Dominic: Software and Infrastructure Engineer, Engineering Lead. Focus: cloud security, identity and access control, applied ML. Now building Seto and Sysdeck." width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/douglas-ejiroghene-4979a5150"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:edominicdouglas@gmail.com"><img src="https://img.shields.io/badge/Email-111827?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

**Now:** building [Seto](https://github.com/xi6th/seto-lang) and [Sysdeck](https://github.com/xi6th/sysdeck) · based in Abuja, Nigeria

---

I build secure systems and the infrastructure they run on: authentication and authorisation, business applications, Linux tooling and self-hosted AI. I hold a BSc in Computer Science from Imo State University.

My research interest is **adaptive cloud security**: combining access control, machine learning-based threat detection and automated incident response so that distributed systems stay both protected and available.

## Featured projects

### [Sysdeck](https://github.com/xi6th/sysdeck): Linux system monitor and Docker client
A Flutter desktop app for watching a machine and managing Docker, with read-only checks for firewalls, Secure Boot, kernel settings, AppArmor and SELinux.

<a href="https://github.com/xi6th/sysdeck"><img src="https://raw.githubusercontent.com/xi6th/sysdeck/HEAD/docs/screenshots/dashboard-dark.png" alt="Sysdeck dashboard in the dark theme" width="760" /></a>

### [Seto](https://github.com/xi6th/seto-lang): a programming language written in Rust
Statically typed and compiled straight to x86-64, with no VM and no garbage collector. Includes [a book](https://seto-docs-e56287.gitlab.io/) covering the language.

```python
def greet(name: str, punctuation: str = "!") -> str:
    return "Hello, " + name + punctuation

print(greet("Ada"))
print(greet(punctuation="?", name="Grace"))
```

### [ML](https://github.com/xi6th/ML): language models and reinforcement learning on a CPU
A GPT-style decoder in PyTorch and JAX, LoRA fine-tuning, GRPO, Q-learning, DQN and PPO, and tool calling for a small local model.

### More
| Project | What it is |
|---|---|
| [MediPulse.ai](https://github.com/xi6th/healthcare-ehr) | Front-end prototype of an electronic health records system (Next.js, TypeScript) |
| [Container Monitor](https://github.com/xi6th/container-monitor) | GNOME Shell extension to monitor and control Docker and Podman containers |
| [Resource Monitor](https://github.com/xi6th/resource-monitor) | GNOME Shell extension for CPU, memory, network, disk and temperature |

## Open source

- **University of Neuchâtel, `mps_toolbox`:** fixed NumPy 2.0 compatibility ([merged pull request #42](https://github.com/UniNE-CHYN/mps_toolbox/pull/42)).

## Research

- **Intelligent Adaptive Access Control:** a proposed multi-tenant authorisation design combining role, attribute, relationship and context rules.
- **Cardiac arrest classification:** machine learning on clinical signal data (ongoing).
- **Final-year project:** weighted k-nearest neighbours for real-time file transfer classification in wireless networks.

## Toolbox

**Languages** &nbsp;Python · TypeScript · Dart · Rust · Bash

**Frameworks** &nbsp;FastAPI · Django · Frappe/ERPNext · Flutter · Next.js · PyTorch

**Security** &nbsp;OAuth 2.0 · OpenID Connect · RBAC · MFA · IAM · WAF · Linux hardening

**Infrastructure** &nbsp;AWS · DigitalOcean · Docker · Kubernetes · Terraform · Ansible · PostgreSQL · Redis · CI/CD

## Community

- Technical member and facilitator, Google Developer Groups Warri (Associate Cloud Engineer training)
- AI+ member, Data Science Nigeria
