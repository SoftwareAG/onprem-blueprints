# On-Premises Blueprints for Adabas & Natural

**Reference architectures for running Adabas & Natural workloads in your own data center on Linux (Red Hat Enterprise Linux / SUSE Linux Enterprise Server).**

![Release](https://img.shields.io/badge/release-v3.0.0-blue)
![Linux](https://img.shields.io/badge/Linux-RHEL%20%7C%20SLES-FCC624?logo=linux&logoColor=black)
![Basic](https://img.shields.io/badge/Basic-single%20%7C%20distributed-3EC1B1)
![Resilient HA](https://img.shields.io/badge/Resilient%20HA-multi--site%20%7C%20single%20data%20center-8E3BF0)

Each blueprint gives you an annotated architecture diagram and tier-by-tier guidance for a target architecture. Use it to plan, standardize and de-risk running business-critical Adabas & Natural applications on premises: moving off the mainframe, consolidating data centers, or modernizing an existing Linux estate. The blueprints describe **what** to build and **why**. You provision the servers, storage and network, and install the Adabas (data) and Natural (application) components according to your organization's standards.

> Running on a public cloud instead? The companion [cloud-blueprints](https://github.com/SoftwareAG/cloud-blueprints) repository covers the same architecture on AWS, Microsoft Azure and Google Cloud.

---

## Contents

- [About Adabas & Natural](#-about-adabas--natural)
- [Use cases](#-use-cases)
- [Blueprint catalog](#️-blueprint-catalog)
- [Blueprint models](#-blueprint-models)
- [Common architecture principles](#-common-architecture-principles)
- [Infrastructure building blocks](#-infrastructure-building-blocks)
- [Who should use these blueprints](#-who-should-use-these-blueprints)
- [Getting started](#-getting-started)
- [Repository structure](#-repository-structure)
- [Versioning](#-versioning)
- [Feedback](#-feedback)
- [Disclaimer](#️-disclaimer)
- [License](#-license)

---

## 📘 About Adabas & Natural

**Adabas** is a high-performance, enterprise-grade database. **Natural** is its application development and runtime environment. Together they run core business systems in banking, insurance, government, healthcare and manufacturing, often for decades and at very high transaction volumes. These blueprints give those organizations a consistent, repeatable way to run the same trusted workloads on standard Linux servers in their own data centers, from a single development VM up to a three-site production cluster.

---

## 🎯 Use cases

| Use case | What the blueprints provide | Start with |
|---|---|---|
| **Mainframe exit / rehosting** | A proven target architecture on Linux for rehosted A&N applications | Basic → Resilient HA |
| **Production with high availability** | Redundant web, application and data tiers across three sites, with a 3-node Adabas cluster | Resilient HA |
| **API enablement of Natural logic** | REST/OpenAPI access to existing Natural subprograms, with no code changes | Any v3.0.0 blueprint |
| **Browser access to Natural online applications** | Natural Availability Server, with shared session state in the HA layout | Basic Distributed, Resilient HA |
| **Data residency / regulated workloads** | Data stays in your own data center, encrypted at rest with Adabas Encryption for Linux | Any blueprint |
| **Dev, test and QA stages** | Low-cost single-VM or two-VM environments | Basic |

---

## 🗂️ Blueprint catalog

Current release **v3.0.0**. Each link opens the blueprint's README. The `docs/` folder next to it holds the architecture diagrams.

| Blueprint | Variants | Link |
|---|---|---|
| **Basic** (Linux VMs) | Development (single VM) · Distributed (application VM + data VM) | [linux/adabas-natural/basic/v3.0.0](linux/adabas-natural/basic/v3.0.0/README.md) |
| **Resilient HA** (Linux VMs, redundant) | Multi-site (Sites A / B / C) · Single data center | [linux/adabas-natural/resilientHA/v3.0.0](linux/adabas-natural/resilientHA/v3.0.0/README.md) |

The previous release, **v2.0.0**, is still available in the `v2.0.0/` folder of each blueprint.

---

## 🏗️ Blueprint models

The two models form a maturity path from a single Linux VM to a fully redundant deployment. Choose the model per workload and stage. A customer often runs Basic for development and test, and Resilient HA for production.

| Blueprint | Model | Availability | Typical use case |
|---|---|---|---|
| **Basic** | Linux VMs | Single instance per layer | Development, prototyping, API pilots, test stages, small production without HA |
| **Resilient HA** | Linux VMs, load balanced | Three sites (or one data center); 3-node Adabas cluster | Production, business continuity, highly available APIs and online applications |

### Basic

Linux-based deployment for getting started quickly. Every layer, including the Natural OpenAPI Server and Natural Subprogram Server, runs on one or two VMs.

- **Development, single instance.** All layers on one VM, including the Natural Development Server (NDV) for NaturalONE. Developers connect with terminal emulation over SSH, NaturalONE / NJX over TLS, and browsers or API clients over HTTPS.
- **Distributed.** Two VMs, so each layer can be sized, secured and maintained on its own:
  - **Application VM:** the Natural OpenAPI Server with the Natural Subprogram Server behind it; the Natural Availability Server with Natural Web I/O behind it; Natural Security and Natural. There is no NDV; development happens in the Development variant.
  - **Data VM:** Adabas with Adabas Encryption for Linux (AEL), the Adabas REST Server, Adabas Manager and Natural Batch.

  The two VMs communicate over ADATCP/S. A single Natural Availability Server needs no shared session store.

### Resilient HA

Production-grade, highly available deployment across three **sites** (Site A, Site B and Site C). A site is a separate data center, or an isolated server room on low-latency links; it is the on-premises equivalent of a cloud availability zone. Each tier sits in its own VLAN.

- **DMZ.** An external HA load balancer with TLS termination and a WAF / reverse proxy. The DMZ also holds the perimeter firewall, the data center edge router, a PAM / bastion host for administration, DNS, PKI and an optional API gateway.
- **Web tier (Sites A and B).** In each site, one VM runs the Natural OpenAPI Server and one runs the Natural Availability Server. The Natural Availability Server instances share session state in a Redis Enterprise Cluster, so they run active-active.
- **Application tier (Sites A and B).** An internal HA load balancer distributes calls to a Natural Subprogram Server VM and a Natural Web I/O VM in each site. Both run Natural and Natural Security.
- **Data tier (Sites A, B and C).**
  - A 3-node, shared-nothing **Adabas Cluster for Linux**, one node per site: a primary in Site A and secondaries in Sites B and C.
  - Each node has its own encrypted SAN / block storage, with SYNC replication between the nodes.
  - Natural Batch runs on the primary node, with failover on the secondaries.
- **Management (Site C).** Adabas Manager and a jumphost, reached through the PAM / bastion host. They are not on the request path.
- **Single data center variant.** The same tiers (DMZ → Web → App → Data) in one data center, for organizations without a second or third site.

---

## 🧭 Common architecture principles

All v3.0.0 blueprints share these principles:

- **Separated layers.** A **web layer** (Natural OpenAPI Server, Natural Availability Server), an **application layer** (Natural, Natural Subprogram Server, Natural Web I/O, Natural Security) and a **data layer** (Adabas). The layers are isolated at the network level, with least-privilege access between them. Natural reaches Adabas over **ADATCP/S**.
- **Network segmentation.** A perimeter firewall bounds the customer network. In Resilient HA, a DMZ and an internal firewall separate the Web, App and Data VLANs. HTTPS reaches the web tier only from the DMZ, and the Adabas ports are reachable only from the Natural layer.
- **Controlled administrative access.** Administrators work through a PAM / bastion host (and a jumphost in Resilient HA). Management access is restricted to trusted ranges.
- **Encrypted end to end.** Clients use HTTPS, with TLS certificates from the corporate PKI and OIDC tokens from the customer's identity provider. Traffic between tiers uses TLS (ADATCP/S). Adabas data is encrypted at rest with **Adabas Encryption for Linux**.
- **No single point of failure** *(Resilient HA).* Every tier is redundant across sites. The shared-nothing Adabas cluster and the active-active Natural Availability Server allow rolling maintenance without planned downtime.

---

## 🧱 Infrastructure building blocks

The blueprints use standard data center components, so you can map them to the products you already run:

| Capability | Basic | Resilient HA |
|---|---|---|
| Compute | Linux VMs (RHEL / SLES), 1 or 2 | Linux VMs (RHEL / SLES) across Sites A / B / C |
| Storage | SAN / block storage for ASSO · DATA · WORK · PLOG | Dedicated SAN / block storage per Adabas node, no shared disk |
| Database availability | Single Adabas node; infrastructure backup and PLOG | 3-node Adabas Cluster for Linux (primary + 2 secondaries, SYNC replication) |
| Encryption at rest | Adabas Encryption for Linux; storage-level encryption | Adabas Encryption for Linux on every node |
| Load balancing | Not required | External HA load balancer (DMZ) and internal HA load balancer |
| Web protection | Firewall rules | WAF / reverse proxy; optional API gateway |
| Session state (Natural Availability Server) | In memory (single instance) | Redis Enterprise Cluster (shared, active-active) |
| Network security | Perimeter firewall | Perimeter and internal firewalls, VLAN segmentation (DMZ, Web, App, Data) |
| Administrative access | Restricted SSH from trusted ranges | PAM / bastion host and jumphost |
| Identity | OIDC, LDAP/S, Active Directory | OIDC, LDAP/S, Active Directory |
| Certificates | Corporate PKI | Corporate PKI |
| Connectivity | MPLS / SD-WAN / VPN to the data center edge router | MPLS / SD-WAN / VPN to the data center edge router |
| Operations | Git, infrastructure backup, file server, log server, monitoring & alerting | Git, infrastructure backup, file server, log server, monitoring & alerting |

---

## 👥 Who should use these blueprints

| Role | How the blueprints help |
|---|---|
| **Enterprise & infrastructure architects** | Select a target architecture and validate it against security, availability and compliance requirements |
| **Data center & platform engineers** | Provision the servers, storage, load balancers, firewalls and network for each tier |
| **Adabas & Natural administrators** | Install and operate the database and application components on the provisioned infrastructure |
| **Integration & API teams** | Expose Natural business logic as REST APIs through the Natural OpenAPI Server |
| **Migration & modernization teams** | Plan mainframe-to-Linux rehosting with a consistent, repeatable reference |
| **Security & compliance officers** | Review network segmentation, privileged access, identity and encryption |

Typical adopters are large, regulated organizations in **banking, insurance, government, healthcare and manufacturing** that run core systems on Adabas & Natural and keep them in their own data centers.

---

## 🚀 Getting started

1. **Choose a model.** Pick `basic/` or `resilientHA/` under `linux/adabas-natural/`, based on your availability needs. Use the [use cases](#-use-cases) table as a guide.
2. **Read the versioned README.** For example, [linux/adabas-natural/resilientHA/v3.0.0](linux/adabas-natural/resilientHA/v3.0.0/README.md) covers the sites, tiers, key products and security model.
3. **Review the diagrams.** The `docs/` folder holds the architecture diagram for each variant.
4. **Map to your data center.** Match each building block to the servers, storage, load balancers, firewalls and identity services you already operate.
5. **Provision and install.** Build the infrastructure with your organization's tooling. Then install Adabas and Natural following the product documentation.

---

## 📂 Repository structure

```text
onprem-blueprints/
└── linux/
    └── adabas-natural/
        ├── basic/          v2.0.0/  v3.0.0/
        └── resilientHA/    v2.0.0/  v3.0.0/
```

Each versioned blueprint folder contains:

| Item | Contents |
|---|---|
| `README.md` | Architecture overview: tiers, key products, infrastructure and security resources, intended use |
| `docs/` | Architecture diagrams (`.gif`) for each variant |

---

## 🔖 Versioning

Blueprints are versioned per model. Earlier releases stay in their version folders, so existing references keep working while the architectures evolve.

| Version | Scope | Highlights |
|---|---|---|
| **v3.0.0** | Basic, Resilient HA | Adds the **Natural OpenAPI Server** and **Natural Subprogram Server** to every blueprint. Existing Natural subprograms become REST endpoints described by OpenAPI, with no changes to the Natural code, and API calls run in their own server processes under Natural Security. |
| **v2.0.0** | Basic, Resilient HA | Basic (development and distributed) and Resilient HA blueprints on Linux, including the Natural Availability Server and Adabas Cluster for Linux |

---

## 💬 Feedback

Questions, corrections and suggestions for new blueprints are welcome. Please open a GitHub issue that names the model and version (for example `resilientHA / v3.0.0`).

---

## ⚠️ Disclaimer

These blueprints are reference architectures provided for guidance. They are a starting point for your own design, not a certified production configuration. Before you deploy to production, validate sizing, security, compliance, licensing and product support levels against your organization's requirements and the current Adabas & Natural product documentation.

---

## 📄 License

This repository is distributed under the terms of the [LICENSE](LICENSE) file included in this repository.
