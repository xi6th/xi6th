<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/greeting-dark.svg">
  <img src="assets/greeting-light.svg" alt="Hello, I'm Ejiro. Hei, olen Ejiro. Hej, jag heter Ejiro. Hola, soy Ejiro." width="420">
</picture>

I build backends, infrastructure and Linux tools, usually somewhere security matters.

<h3 align="center"><img src="https://media.giphy.com/media/VgCDAzcKvsR6OM0uWg/giphy.gif" width="50" alt="Cat"> Tools I use</h3>

<p align="center">
  <kbd>
    <kbd>Languages</kbd><br><br>
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python" title="Python">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/dart/dart-original.svg" alt="Dart" title="Dart">
    <img width="30" src="https://cdn.simpleicons.org/rust/CE412B" alt="Rust" title="Rust">
    <img width="30" src="https://cdn.simpleicons.org/gnubash/4EAA25" alt="Bash" title="Bash">
  </kbd>
  <kbd>
    <kbd>Frameworks</kbd><br><br>
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" alt="FastAPI" title="FastAPI">
    <img width="30" src="https://cdn.simpleicons.org/django/44B78B" alt="Django" title="Django">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flutter/flutter-original.svg" alt="Flutter" title="Flutter">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch">
  </kbd>
  <kbd>
    <kbd>Infrastructure</kbd><br><br>
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" title="Docker">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg" alt="Terraform" title="Terraform">
    <img width="30" src="https://cdn.simpleicons.org/ansible/EE0000" alt="Ansible" title="Ansible">
  </kbd>
  <kbd>
    <kbd>Other</kbd><br><br>
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" alt="Linux" title="Linux">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git" title="Git">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL">
    <img width="30" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" alt="Redis" title="Redis">
  </kbd>
</p>

<p align="center">
  <img src="https://media.giphy.com/media/7j2hfyeVcDtf2/giphy.gif" width="50" alt="Bird">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
    <img src="assets/languages-light.svg" alt="Most used languages: TypeScript 23%, Rust 23%, Dart 14%, Python 13%, CSS 6%, HTML 5%, JavaScript 3%" width="420">
  </picture>
</p>

### What I work on

- 🔐 **Security and identity:** OpenID Connect provider with PKCE and key rotation, role-based access, Linux hardening
- ☁️ **Cloud and infrastructure:** AWS, DigitalOcean, Docker, Terraform and Ansible
- 🐧 **Linux tools:** [sysdeck](https://github.com/xi6th/sysdeck), [container-monitor](https://github.com/xi6th/container-monitor) and [resource-monitor](https://github.com/xi6th/resource-monitor)
- ⚙️ **Programming languages:** [seto](https://github.com/xi6th/seto-lang), written in Rust and compiling straight to x86-64 ([book](https://seto-docs-e56287.gitlab.io/))
- 🧠 **Machine learning:** [transformers, LoRA and RL](https://github.com/xi6th/ML) that run without a GPU
- 🏢 **Business software:** ERPNext apps, payroll and procurement approvals
- 🏥 **Health tech:** [MediPulse.ai](https://github.com/xi6th/healthcare-ehr), a front-end prototype for health records

### Access control, as I'm designing it

A proposed design: hard rules can only deny, and the previous decision is remembered so access does not flip back and forth when risk scores wobble.

```mermaid
flowchart LR
    R([Request]) --> G{"Token, tenant<br/>and hard denies"}
    G -- pass --> M{"Scope, roles, relationships,<br/>attributes, separation of duties"}
    G -- fail --> D[Deny]
    M -- fail --> D
    M -- pass --> H{"Context risk<br/>+ previous decision"}
    H --> A[Allow]
    H --> S[Step-up auth]
    H --> RO[Read only]
    H --> D
```

I also [fixed NumPy 2 support](https://github.com/UniNE-CHYN/mps_toolbox/pull/42) in a University of Neuchâtel toolbox.

### Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xi6th&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xi6th&theme=github" alt="Contributions over the last year" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=xi6th&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=xi6th&theme=github" alt="GitHub statistics" width="42%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=xi6th&theme=github-dark-blue">
    <img src="https://streak-stats.demolab.com/?user=xi6th" alt="Contribution streak" width="55%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xi6th/xi6th/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/xi6th/xi6th/output/snake.svg" alt="Snake eating my contribution squares" width="100%">
  </picture>
</p>

📫 [Email me](mailto:edominicdouglas@gmail.com) · 📄 [My CV](assets/Douglas_Ejiroghene_CV.pdf)
