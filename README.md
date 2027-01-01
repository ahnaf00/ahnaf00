<h1 align="center">
  <img src="assets/header.svg" width="100%" alt="Ahnaf Anan — Full-stack developer · DevOps and cloud engineer">
</h1>

<p align="center">
  <a href="https://www.linkedin.com/in/ahnaf-anan-78073b1b3/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://www.behance.net/ahnaf_anan">Behance</a> &nbsp; · &nbsp;
  <a href="https://www.facebook.com/ahnafananabir/">Facebook</a> &nbsp; · &nbsp;
  <a href="https://www.instagram.com/ahnaf_anan_abir/">Instagram</a>
</p>

I build web and mobile applications and run the infrastructure behind them. I’m especially interested in how systems handle competing bookings, retried payments and unexpected downtime.

## Selected work

### [Seatly](https://github.com/ahnaf00/Seatly) · Event ticketing on Kubernetes

I built a ticketing system where a customer can hold a seat, check out and download a ticket. Retrying checkout won’t issue a second ticket. Jenkins scans each container image and promotes the same build from a local K3s cluster to AWS.

In a recovery drill, I rebuilt the environment from backups in **24 minutes 46 seconds** with **no data loss**. Event browsing was back online after 14 minutes.

[Booking flow](https://github.com/ahnaf00/Seatly#4-booking-flow) · [CI/CD pipeline](https://github.com/ahnaf00/Seatly#7-cicd-pipeline) · [Recovery drill](https://github.com/ahnaf00/Seatly#10-backup-and-recovery)

### [MediCon](https://github.com/ahnaf00/Medicon-Frontend-Flutter) · Telemedicine for Bangladesh

I built a Flutter app and Laravel API for patients, doctors and administrators. Patients can book appointments, join video visits and read follow-up notes once their doctor publishes them.

When two patients choose the same time, the API locks the doctor’s record and checks the slot again before saving. Only one booking goes through. The other patient can choose a new time.

[App screenshots](https://github.com/ahnaf00/Medicon-Frontend-Flutter#screenshots) · [Laravel API](https://github.com/ahnaf00/Medicon-Api) · [Booking logic](https://github.com/ahnaf00/Medicon-Api/blob/main/app/Http/Controllers/Api/AppointmentController.php#L91-L138)

### More projects

| Project | What I built and tested |
| :--- | :--- |
| **[E-commerce lakehouse](https://github.com/ahnaf00/Trustworthy-E-commerce-Lakehouse-Databricks-Medallion-Pipeline)** | Processed **2 million synthetic rows** in Databricks, automated 18 quality checks and reconciled revenue across SQL and Power BI. |
| **[Iron Core Gym](https://github.com/ahnaf00/iron-core-gym-aws)** | Deployed a Vue and Laravel app on AWS behind CloudFront and a load balancer. Both the EC2 instance and RDS database ran in private subnets. |
| **[Incident simulation](https://github.com/ahnaf00/Observability-And-Incident-Simulation)** | Instrumented a Flask API on Azure, collected Kubernetes logs with Loki and tested Grafana alerts against Prometheus metrics. |

## Tools I work with

- **Web & mobile** — PHP, Laravel, JavaScript, Vue, React, Flutter, Dart, MySQL
- **Infrastructure** — Linux, Bash, Docker, Kubernetes, AWS, Terraform, Ansible
- **Delivery & security** — Jenkins, GitHub Actions, Argo CD, Trivy, Gitleaks, Semgrep
- **Monitoring & data** — Prometheus, Grafana, Loki, Databricks, SQL, Power BI

## Competitive programming

I practice algorithms and data structures in **C, C++ and Java**. Competitive programming taught me to look for the smallest input that breaks a solution. I use that same habit when writing regression tests.

[Codeforces](https://codeforces.com/profile/ahnafanan) · [CodeChef](https://www.codechef.com/users/ahnaf01) · [LeetCode](https://leetcode.com/u/ahnafanan/) · [HackerRank](https://www.hackerrank.com/profile/ahnaf01)

---

<p align="center">
  Open to full-stack, DevOps and cloud engineering opportunities.<br>
  <a href="https://www.linkedin.com/in/ahnaf-anan-78073b1b3/"><strong>Get in touch on LinkedIn →</strong></a>
</p>
