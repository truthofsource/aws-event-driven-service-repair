# Event-Driven Service Recovery with CloudWatch and Systems Manager

[![Event-Driven Service Recovery with CloudWatch and Systems Manager](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

Duplicate alerts can restart a service twice, while a successful dispatch can be mistaken for a successful repair.

## What Was Built

Lambda probe → CloudWatch alarm → DynamoDB → Systems Manager. The diagram follows the implementation and verification sequence.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| Lambda probe | Check the expected application body. |
| CloudWatch alarm | Signal the unhealthy transition. |
| DynamoDB | Claim one incident conditionally. |
| Systems Manager | Run the bounded repair command. |

## Step by Step

### Step 1 — Prepare the test

Deploy a private test endpoint and probe it on a fixed interval. Require the expected HTTP status and body before emitting a healthy metric.

### Step 2 — Implement the control

Route an alarm transition to the repair handler and claim the event conditionally in DynamoDB. Limit the command to the intended test host and document.

### Step 3 — Verify the outcome

Trigger the known fault and verify the service after dispatch. Replay the same alarm envelope and compare the command count.

## Verification Command

Use the journaled command ID, target instance and test region. Compare its status with the independent HTTP probe before marking repair verified.

```bash
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" --region "$AWS_REGION" --query Status
```

## Proof It Works

Replaying the real alarm envelope suppressed a second restart. The recorded incident reached verified status after the check.

The final readback reported service health OK and both dedicated CloudFormation stacks reached DELETE_COMPLETE.

## Troubleshooting Lessons

Command dispatch and journaling are separate writes. The ambiguous-dispatch recovery path was designed but not fault-injected.

## Scope and Closeout

EventBridge routed the matching alarm transition to a repair Lambda. A scheduled verifier checked the SSM result and ran the independent probe again. A failure or exhausted repair budget routed the incident to an operator queue.

## Scaling and Tradeoffs

Automatic restart can shorten an outage, but retrying after an uncertain dispatch can interrupt a service twice. Escalate uncertain cases to an owner who can inspect command history.

Budget concurrent repairs per service and account. Test independent incidents arriving together, duplicate events and operator-queue backlog before widening the target set.

## Before Production

Interrupt a test run between command dispatch and saving the command ID. Demonstrate how the operator reconciles that case and require an independent health probe before closing the incident.

## Cost and Cleanup

Disable the alarm route before dismantling the test host. Remove dedicated metrics infrastructure, event targets and incident storage as appropriate.
