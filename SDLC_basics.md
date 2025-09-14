# 📘 Software Development Life Cycle (SDLC) – Interview Preparation Guide

---

## 1. **Overview of SDLC**

- **Definition**: SDLC is a structured process that defines the stages of planning, creating, testing, and deploying a software system.
- **Purpose**: Ensures software is **delivered on time, within budget, and with expected quality**.
- **Why It Matters in Real-World Design**:

  - Provides **predictability** → reduces risks of failure.
  - Helps in **managing complexity** of large projects.
  - Improves **communication between teams** (dev, QA, business).
  - Ensures **traceability of requirements** → fewer missed features.

**Typical Phases of SDLC (common to all models):**

1. Requirement Gathering & Analysis
2. Feasibility Study
3. System Design
4. Implementation (Coding)
5. Testing
6. Deployment
7. Maintenance

---

## 2. **Major SDLC Models**

### 🔹 **Waterfall Model**

- **Workflow**: Sequential flow → Requirements → Design → Implementation → Testing → Deployment → Maintenance.
- **Advantages**:

  - Simple & easy to understand.
  - Works well for projects with **fixed, well-defined requirements**.
  - Good for government/defense systems.

- **Disadvantages**:

  - Rigid → changes are costly once you move ahead.
  - Testing starts late.

- **Limitations**: Not suitable for **dynamic requirements**.
- **Case Study**: NASA space projects (where requirements are stable & correctness is critical).

---

### 🔹 **Agile Model**

- **Workflow**: Iterative & incremental → Requirements evolve in **sprints (2–4 weeks)**.
- **Advantages**:

  - Adapts to changing requirements.
  - Continuous customer feedback.
  - Faster delivery of usable product.

- **Disadvantages**:

  - Hard to predict timelines/cost.
  - Requires active customer involvement.

- **Limitations**: Not ideal for projects where **requirements are fixed and safety-critical**.
- **Case Study**: Startups building **AI apps, mobile apps, SaaS platforms**.

---

### 🔹 **V-Model (Verification & Validation)**

- **Workflow**: Extension of Waterfall. Every development phase has a **corresponding testing phase** (parallel validation).
- **Advantages**:

  - Testing is integrated early.
  - Defects found sooner.

- **Disadvantages**:

  - Rigid & costly to change requirements.

- **Limitations**: Not flexible for evolving requirements.
- **Case Study**: Used in **medical devices & automotive software** (ISO 26262, FDA compliance).

---

### 🔹 **Spiral Model**

- **Workflow**: Combines iterative + risk analysis. Each cycle = **Planning → Risk Analysis → Engineering → Evaluation**.
- **Advantages**:

  - Great for **large, complex, high-risk projects**.
  - Continuous risk management.

- **Disadvantages**:

  - Expensive, requires skilled risk assessment.

- **Limitations**: Not suitable for **small projects** (too much overhead).
- **Case Study**: **Aerospace & military projects** where risk assessment is critical.

---

### 🔹 **Iterative Model**

- **Workflow**: Build an initial version (MVP) → improve in iterations until final system.
- **Advantages**:

  - Early working product.
  - Easier debugging & feedback.

- **Disadvantages**:

  - Requires strong planning.
  - Risk of scope creep.

- **Limitations**: Not ideal for **very short deadlines**.
- **Case Study**: Microsoft Office versions (incremental releases).

---

### 🔹 **Big Bang Model**

- **Workflow**: No formal planning → just coding and fixing along the way.
- **Advantages**:

  - Very simple.
  - Good for **small, experimental projects**.

- **Disadvantages**:

  - No structure, risky for large projects.

- **Limitations**: Not for **serious commercial software**.
- **Case Study**: Startups/individual developers hacking quick prototypes.

---

### 🔹 **Prototype Model**

- **Workflow**: Build a **prototype (mockup)** → get client feedback → refine → final system.
- **Advantages**:

  - Users see product early.
  - Reduces risk of misunderstanding requirements.

- **Disadvantages**:

  - May increase cost/time.
  - Users may think prototype = final product.

- **Limitations**: Not suitable if client is unavailable for feedback.
- **Case Study**: **UI/UX heavy apps** like fintech dashboards.

---

### 🔹 **RAD (Rapid Application Development)**

- **Workflow**: Uses **prototyping + time-boxed iterations** → focus on speed.
- **Advantages**:

  - Faster delivery.
  - Encourages user feedback.

- **Disadvantages**:

  - Requires strong skilled team.
  - Not suitable for performance-critical apps.

- **Limitations**: Not great for **large, distributed teams**.
- **Case Study**: Enterprise **ERP systems** where quick module delivery is needed.

---

## 3. **Case Studies (Quick Reference)**

- **Waterfall** → NASA, defense projects.
- **Agile** → Startups, AI/ML apps, mobile apps.
- **V-Model** → Automotive, medical devices.
- **Spiral** → Aerospace, high-risk systems.
- **Iterative** → Microsoft, Google products.
- **Big Bang** → Student projects, hackathons.
- **Prototype** → UI/UX apps, fintech dashboards.
- **RAD** → Enterprise software (SAP modules).

---

## 4. **Comparison Between Models**

| Feature        | Waterfall   | Agile         | Spiral            | Iterative           |
| -------------- | ----------- | ------------- | ----------------- | ------------------- |
| Flexibility    | Low         | Very High     | Medium-High       | Medium              |
| Cost of Change | High        | Low           | Medium            | Medium              |
| Risk Handling  | Low         | Medium        | Very High         | Medium              |
| Best For       | Stable req. | Changing req. | Risky large proj. | Incremental improv. |

---

## 5. **Common Interview Questions**

### Easy:

- What is SDLC?
- Difference between Waterfall and Agile?
- Phases of SDLC?

### Medium:

- Advantages/disadvantages of Spiral?
- When to use Prototype model?
- Why Agile is preferred today?

### Hard/Case-based:

- Which SDLC model would you choose for:

  - **AI Startup** → Agile (fast iterations, dynamic reqs).
  - **Banking Application** → V-Model/Waterfall (compliance, stability).

- How would you adapt SDLC for a project with uncertain budget & requirements?

---

## 6. **Practice Problem-Solving Qs**

1. Client changes requirements mid-project → Which model handles this best? (Answer: Agile/Iterative).
2. Testing in SDLC → Where does it fit in Waterfall vs Agile?
3. If time is fixed but requirements may change, which model? (Agile or RAD).
4. Trade-off Q: “You want high quality but limited budget → which model?” (Iterative or Prototype).

---

## 7. **Explaining SDLC to Non-Technical Client**

👉 “Think of building software like **constructing a house**:

- First, you discuss requirements with the architect (requirement analysis).
- Then you design blueprints (system design).
- Builders start constructing (coding).
- Inspectors check for defects (testing).
- You move in (deployment).
- Later, repairs and upgrades are done (maintenance).”

Different SDLC models = **different approaches to house-building** (e.g., strict blueprint = Waterfall, flexible design = Agile).

---

## 8. **Summary Table for Quick Revision**

| Model     | Workflow            | Pros                        | Cons                      | Best Use Case       |
| --------- | ------------------- | --------------------------- | ------------------------- | ------------------- |
| Waterfall | Sequential          | Simple, structured          | Rigid                     | Govt/defense        |
| Agile     | Iterative (sprints) | Flexible, customer feedback | Hard to predict cost/time | Startups, SaaS      |
| V-Model   | Dev & Test parallel | Early defect detection      | Rigid                     | Medical, automotive |
| Spiral    | Iterative + risk    | Risk mgmt                   | Expensive                 | Aerospace           |
| Iterative | Incremental         | Early working system        | Scope creep               | Software products   |
| Big Bang  | No structure        | Simple for small proj       | Risky, chaotic            | Hackathons          |
| Prototype | Build mockups       | Clear requirements          | Misleading for users      | UI/UX apps          |
| RAD       | Fast prototyping    | Quick delivery              | Needs skilled team        | ERP systems         |

---

# 🛠️ SDLC Tools & Techniques Used in Companies

## 1. **Requirement Gathering & Analysis**

**Goal**: Capture what the client/business really wants.
**Techniques**:

- **Interviews, surveys, workshops** with stakeholders.
- **Use case diagrams** (UML), **user stories**, **storyboarding**.
- **Prototyping / Wireframing** → early mockups for client feedback.

**Tools**:

- **Jira, Confluence** (Agile requirement tracking).
- **Trello, Asana, Notion** (Startups → lightweight project boards).
- **Balsamiq, Figma, Miro** (prototyping, wireframing, collaborative design).
- **IBM DOORS, Jama** (Enterprise-grade requirement management).

---

## 2. **System Design**

**Goal**: Translate requirements into architecture & detailed design.
**Techniques**:

- **UML diagrams**: Class, sequence, activity, component diagrams.
- **ER diagrams** for database design.
- **Design patterns** (Factory, Observer, MVC, etc.).

**Tools**:

- **Lucidchart, Draw\.io, Visual Paradigm** (diagramming).
- **Enterprise Architect, Rational Rose** (formal modeling in enterprises).
- **Figma / Miro** (UI/UX collaboration in startups).

---

## 3. **Implementation (Coding)**

**Goal**: Writing and managing code.
**Techniques**:

- **Version control** → Git (branching, merging).
- **Code reviews** (pair programming, pull requests).
- **Test-driven development (TDD)** in Agile.

**Tools**:

- **GitHub, GitLab, Bitbucket** (source control + CI/CD).
- **VS Code, IntelliJ, Eclipse, PyCharm** (IDEs).
- **Docker, Kubernetes** (for dev/test environments).
- **Slack, MS Teams, Discord** (collaboration in startups).

---

## 4. **Testing**

**Goal**: Ensure quality at every stage.
**Techniques**:

- **Unit testing, Integration testing, System testing, UAT**.
- **Automation testing** for regression.
- **Shift-left testing** (test early & continuously).

**Tools**:

- **JUnit, PyTest, NUnit** (unit testing frameworks).
- **Selenium, Cypress** (web app automation).
- **Postman, JMeter** (API & load testing).
- **SonarQube** (static code analysis).
- **Jenkins CI/CD** (automated build + test).

---

## 5. **Deployment**

**Goal**: Release working software to production.
**Techniques**:

- **Continuous Integration (CI) / Continuous Deployment (CD)** pipelines.
- **Blue-Green deployment** → two identical environments, switch traffic gradually.
- **Canary releases** → deploy to subset of users first.

**Tools**:

- **Jenkins, GitHub Actions, GitLab CI** (CI/CD).
- **AWS CodePipeline, Azure DevOps, Google Cloud Build**.
- **Docker, Kubernetes, Helm** (container orchestration).
- **Terraform, Ansible** (Infrastructure as Code).

---

## 6. **Maintenance**

**Goal**: Handle bug fixes, updates, scaling, and monitoring.
**Techniques**:

- **Bug tracking & patching**.
- **Performance monitoring & observability**.
- **Change management** processes.

**Tools**:

- **Jira, Bugzilla** (bug tracking).
- **Splunk, ELK Stack (Elasticsearch, Logstash, Kibana)** (log monitoring).
- **Prometheus + Grafana** (metrics & dashboards).
- **PagerDuty, Opsgenie** (incident management).

---

# 📊 Techniques Widely Used Across Companies

1. **Agile Techniques**: Scrum, Kanban, Extreme Programming (XP).
2. **DevOps Practices**: CI/CD, Infrastructure as Code, automated monitoring.
3. **Quality Practices**: Pair programming, code reviews, continuous testing.
4. **Requirement Practices**: Prototyping, User Stories, Wireframes.
5. **Project Tracking**: Burndown charts, velocity tracking, Kanban boards.

---

# 💡 Startup vs Enterprise Usage

- **Startups**:

  - Lightweight → Trello, Notion, GitHub, Figma.
  - Agile + DevOps heavy → CI/CD with GitHub Actions, Docker for deployment.
  - Rapid prototyping with Figma, Firebase, low-code tools.

- **Enterprises (banks, aerospace, healthcare)**:

  - Heavy formal tools → IBM DOORS (requirements), Rational Rose (design), Jenkins (CI/CD).
  - V-Model, Waterfall, Spiral models for compliance.
  - Strong QA, risk management, documentation.

- **Tech Giants (FAANG/AI firms)**:

  - Blend Agile + DevOps + CI/CD pipelines.
  - Heavy cloud infra (AWS, GCP, Azure).
  - A/B testing, feature flagging (LaunchDarkly).
  - Internal tools (Google’s Borg → precursor of Kubernetes).

---

✅ **So in short**:

- **Tools** = Jira, GitHub, Jenkins, Selenium, Docker, AWS, Figma, etc.
- **Techniques** = Agile Scrum/Kanban, TDD, CI/CD, prototyping, code reviews.
- **Adoption** varies by company size → Startups favor lightweight + fast, Enterprises favor process-heavy + compliant.

---
