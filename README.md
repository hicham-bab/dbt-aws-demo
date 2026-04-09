# dbt Platform on AWS -- Quickstart Repository

A complete, runnable dbt project demonstrating **dbt Cloud + Amazon Redshift + dbt Mesh**.
Built for AWS Solutions Architects who want to understand how dbt fits into the AWS data stack.

**Data model:** A SaaS e-commerce company selling cloud infrastructure products to customers
across AMER, EMEA, and APAC -- structured so every query maps naturally to AWS regions and
geographies your customers already understand.

---

## Repository structure

```
dbt-aws-sa-demo/
├── platform/                    # Data Platform team -- producer project
│   ├── dbt_project.yml          # project: aws_ecommerce
│   ├── models/
│   │   ├── staging/             # protected -- stg_* views
│   │   ├── intermediate/        # protected -- int_* business logic views
│   │   └── marts/               # PUBLIC -- contracted models consumed by other projects
│   │       ├── customers/       # dim_customers, fct_customer_lifetime_value
│   │       ├── orders/          # fct_orders, fct_revenue_by_region
│   │       └── products/        # dim_products, fct_product_performance
│   ├── seeds/                   # CSV seed data (replaces S3/Glue for quickstart setup)
│   ├── semantic_models/         # dbt Semantic Layer -- 11 metrics, 5 saved queries
│   └── setup/                   # Redshift setup SQL + IAM guide
│
├── marketing_aws/               # Marketing Analytics team -- consumer project
│   ├── dbt_project.yml          # project: marketing_aws
│   ├── dependencies.yml         # declares dependency on aws_ecommerce
│   └── models/
│       ├── mart_customer_segments.sql    # ref('aws_ecommerce', 'fct_customer_lifetime_value')
│       └── mart_region_performance.sql   # ref('aws_ecommerce', 'fct_revenue_by_region')
│
├── finance_aws/                 # Finance Analytics team -- consumer project
│   ├── dbt_project.yml          # project: finance_aws
│   ├── dependencies.yml         # declares dependency on aws_ecommerce
│   └── models/
│       ├── fct_revenue_recognised.sql    # ref('aws_ecommerce', 'fct_orders')
│       ├── fct_product_revenue.sql       # ref('aws_ecommerce', 'fct_product_performance')
│       └── fct_geography_pnl.sql         # ref('aws_ecommerce', 'fct_revenue_by_region')
│
├── kiro/                        # Kiro IDE / MCP / Fusion LSP setup guides
├── QUICKSTART.md                # Step-by-step: Redshift -> dbt Cloud -> Mesh running
└── README.md                    # This file
```

---

## Getting started

Follow [QUICKSTART.md](QUICKSTART.md) for the full step-by-step guide (takes ~30 minutes).

The short version:

```bash
# 1. Set up Redshift and run platform/setup/01_redshift_setup.sql
# 2. Create 3 dbt Cloud projects pointing at platform/, marketing_aws/, finance_aws/
# 3. Seed and build the platform project first:

dbt seed
dbt build

# 4. Then build each consumer project:
#    (switch project in dbt Cloud, then run dbt build)
```

---

## What is dbt Mesh?

dbt Mesh is how **multiple teams share data without coupling their pipelines**. Instead of one
monolithic dbt project where Marketing and Finance can accidentally break Platform models,
Mesh gives each team its own project with explicit, versioned, tested contracts at the boundary.

### The problem Mesh solves

Without Mesh, you have one giant dbt project where:
- Marketing adds a column to a staging model and breaks a Finance report
- Nobody knows who owns which model
- Deploying a small change requires running the entire project
- New teams copy-paste SQL instead of reusing governed models

### How it works in this repo

```
platform/ (aws_ecommerce)
   └── marts/fct_orders               access: public, contract: enforced
   └── marts/fct_revenue_by_region    access: public, contract: enforced
   └── marts/dim_customers            access: public, contract: enforced

marketing_aws/
   └── mart_customer_segments         {{ ref('aws_ecommerce', 'fct_customer_lifetime_value') }}

finance_aws/
   └── fct_revenue_recognised         {{ ref('aws_ecommerce', 'fct_orders') }}
```

The platform team **publishes** governed models. Marketing and finance teams **consume** them
via cross-project `ref()` without needing access to raw data or transformation logic.

### Three access levels

| Access level | Who can `ref()` it | Used for |
|---|---|---|
| `private` | Only models in the same directory group | Internal helpers |
| `protected` (default) | Only models in the same dbt project | `staging/`, `intermediate/` |
| `public` | Any project -- cross-project `ref()` allowed | All `marts/` models |

### Model contracts

When a mart model has `contract: enforced`, dbt will **fail the build** if anyone tries to
rename a column, change a data type, or drop a column. This protects every downstream project.

```yaml
models:
  - name: fct_orders
    access: public
    config:
      contract:
        enforced: true
    columns:
      - name: order_id
        data_type: varchar
        constraints:
          - type: not_null
      - name: order_revenue
        data_type: numeric
```

### Cross-project `ref()`

Consumer projects use a **two-argument `ref()`** -- project name + model name:

```sql
-- In the marketing_aws project:
select * from {{ ref('aws_ecommerce', 'fct_customer_lifetime_value') }}
```

dbt Cloud resolves this to the physical Redshift table path at compile time. No hardcoded
schema names, no credential sharing.

### Consumer project setup

Each consumer declares its upstream dependency in `dependencies.yml`:

```yaml
# marketing_aws/dependencies.yml
projects:
  - name: aws_ecommerce
```

In dbt Cloud, you also add the dependency in **Project settings -> Project dependencies**.
The platform project must be built first -- its marts must exist in Redshift before
consumers can compile.

### AWS analogy

Think of dbt Mesh like **AWS Lake Formation + cross-account data sharing**:
- The platform team publishes governed datasets (like Lake Formation-registered tables)
- Consumer teams access them without needing raw source access or transformation code
- Contracts act like schema registries -- breaking changes are caught at build time, not in production

---

## Data model

### Source data (raw schema)

Raw tables seeded from CSV. In production, these would be loaded by **AWS Glue** from **S3**.

| Table | Rows | Description |
|---|---|---|
| `raw_customers` | 25 | Customers across 15 AWS regions |
| `raw_orders` | 125 | Orders Jan 2024 -- Mar 2025 |
| `raw_order_items` | 173 | Line items (product x quantity x price) |
| `raw_products` | 18 | Cloud product catalog |
| `raw_product_categories` | 6 | Product categories |
| `aws_regions` | 18 | AWS region -> geography (AMER / EMEA / APAC) |

### Mart models (public, contracted)

| Model | Description |
|---|---|
| `dim_customers` | Customer dimension with AWS region metadata |
| `fct_customer_lifetime_value` | CLV per customer with ltv_score and ltv_segment |
| `fct_orders` | Order fact enriched with geography |
| `fct_revenue_by_region` | Monthly revenue by AWS geography |
| `dim_products` | Product dimension |
| `fct_product_performance` | Revenue and units sold per product |

### Consumer models

**Marketing:**
- `mart_customer_segments` -- Recency-based segmentation (champion, loyal, at_risk, etc.)
- `mart_region_performance` -- Regional activation rates

**Finance:**
- `fct_revenue_recognised` -- Revenue recognition with completed/returned split
- `fct_product_revenue` -- Product-level revenue with discount analysis
- `fct_geography_pnl` -- Geographic P&L with fiscal quarters and MoM growth

### Semantic Layer

Defined in `platform/semantic_models/metrics.yml`. 11 metrics queryable via dbt Semantic Layer:

- `total_revenue`, `order_count`, `avg_order_value`
- `revenue_per_customer`, `active_customers`, `avg_ltv`
- `product_revenue`, `units_sold`
- `revenue_ytd`, `revenue_trailing_3m`, `revenue_mom_growth`

5 saved queries for common analytical patterns (executive KPIs, revenue by geography,
customer segments, product categories, regional growth).

---

## dbt x AWS native integration

| dbt component | AWS service |
|---|---|
| Sources (raw data loading) | AWS Glue, Firehose, DMS -> S3 -> Redshift |
| dbt Cloud IDE | Kiro IDE with dbt MCP Server |
| Lineage graph | Amazon DataZone (complementary) |
| Semantic Layer | Amazon Bedrock Agents (text-to-SQL) |
| dbt tests | AWS Glue Data Quality (complementary) |
| dbt Explorer docs | AWS Glue Data Catalog (complementary) |
| dbt Marketplace listing | AWS Marketplace (billing via existing AWS spend) |

---

## Quick reference -- dbt commands

```bash
# Load CSV seed data into Redshift
dbt seed

# Build everything: models + tests
dbt build

# Build one model and all its upstream dependencies
dbt build --select +fct_customer_lifetime_value

# Run tests only
dbt test

# Compile SQL without hitting the warehouse (Fusion -- instant feedback)
dbt compile --select stg_orders

# Query a metric via the Semantic Layer
dbt sl query --metrics total_revenue --group-by geography

# Generate and serve docs locally
dbt docs generate && dbt docs serve
```

---

## Resources

| Resource | Link |
|---|---|
| dbt on AWS Marketplace | https://aws.amazon.com/marketplace/pp/prodview-tjpcf42nbnhko |
| dbt Cloud docs | https://docs.getdbt.com |
| dbt Mesh overview | https://docs.getdbt.com/docs/mesh/about-mesh |
| dbt + Redshift adapter | https://docs.getdbt.com/docs/core/connect-data-platform/redshift-setup |
| dbt Semantic Layer integrations | https://docs.getdbt.com/docs/use-dbt-semantic-layer/avail-sl-integrations |
| dbt MCP Server | https://github.com/dbt-labs/dbt-mcp |
| dbt Cloud IP ranges | https://docs.getdbt.com/docs/cloud/about-cloud/access-regions-ip-addresses |
| dbt Community Slack | https://getdbt.com/community |
| dbt Learn (free courses) | https://learn.getdbt.com |
