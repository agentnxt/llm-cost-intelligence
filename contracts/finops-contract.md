# FinOps Contract

## Governing Principle

```text
Every objective should have a cost.
Every cost should have an owner.
Every paid workflow should have unit economics.
```

## Required Cost Attribution Fields

Every cost event should include where applicable:

```yaml
cost_event_id: string
occurred_at: datetime
environment: dev | test | staging | prod
tenant_id: string | null
workspace_id: string | null
objective_id: string | null
task_id: string | null
artifact_id: string | null
agent_id: string | null
model_id: string | null
provider_id: string | null
deployment_id: string | null
cost_category: model | infra | storage | telemetry | evaluation | benchmark | deployment | other
cost_usd: number
usage_quantity: number | null
usage_unit: tokens | seconds | requests | gb | gb_month | cpu_seconds | memory_gb_seconds | other
owner: string
metadata: object
```

## Required Metrics

- cost per objective
- cost per artifact
- cost per successful artifact
- cost per tenant
- cost per workspace
- cost per model/provider
- cost per evaluation
- cost per benchmark
- cost per deployment
- cost per trace/log volume
- gross margin by product/workflow where pricing exists

## Budget Controls

Agents and products should support:

- budget per objective
- budget per tenant/workspace
- budget per model route
- budget per evaluation run
- budget per deployment environment

## Routing Integration

Model-Router must consider FinOps constraints during model/provider selection:

```text
quality floor
  + cost budget
  + latency budget
  + policy constraints
  → compliant model route
```

## Dashboard Integration

Agent-Dashboard should display:

- current cost by objective
- current cost by tenant/workspace
- model spend
- infrastructure spend
- budget overruns
- cost trends
- unit economics

## Analytics Integration

Agent-Analytics should aggregate cost events and provide trends over time.

## Final Rule

If a workflow cannot be cost-attributed, it is not production-ready.
