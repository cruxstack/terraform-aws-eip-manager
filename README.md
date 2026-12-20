# terraform-aws-eip-manager

Terraform module to deploy a Lambda function that assigns Elastic IPs from
tagged pools to EC2 instances as they start and stop. It is based on
[binxio/ec2-elastic-ip-manager](https://github.com/binxio/ec2-elastic-ip-manager).

## Features

- Give instances, such as Auto Scaling group members, a known public IP
- Assign a free Elastic IP from the pool when an instance starts running
- Return the Elastic IP to the pool when its instance stops or terminates
- Pools defined by tags, with several pools in one deployment
- Nothing to install on the instances

## Usage

```hcl
module "eip_manager" {
  source = "github.com/cruxstack/terraform-aws-eip-manager?ref=v1.x.x"

  pool_tag_key    = "eip-manager-pool"
  pool_tag_values = ["web-servers"]
}
```

Tag each Elastic IP and each instance in a pool with `pool_tag_key` set to the
pool's value. The machine running Terraform needs Docker, which builds the
function. See [`examples/complete`](examples/complete) for two pools used by
Auto Scaling groups.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `pool_tag_key` | Tag key used to identify the Elastic IPs (EIPs) that the EIP manager service can assign to EC2 instances. EIPs with this tag are considered part of the EIP pool. | `string` | `"eip-manager-pool"` | no |
| `pool_tag_values` | List of tag values that, when paired with the pool_tag_key, identify the Elastic IPs that the EIP manager can assign. Each tag value defines a separate EIP pool. Leave empty to manage every pool. | `list(string)` | `[]` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/eip-manager/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `iam_role_arn` | The ARN of the IAM role used by the EIP manager Lambda function |
| `lambda_function_arn` | The ARN of the EIP manager Lambda function |

## How it works

An EventBridge rule sends every EC2 instance state change to the function.
When an instance in a pool reaches `running`, the function associates a free
Elastic IP from that pool with the instance's primary network interface. When
an instance stops or terminates, the function disassociates its Elastic IPs,
which returns them to the pool, and then gives free addresses to any instances
in the pool without one. If a pool runs out of addresses, the function logs an
error and leaves the instance without one.

A second rule runs the function every 5 minutes. It gives free addresses to
running instances in each pool that lack one, which catches missed events.

When `pool_tag_values` is set, the function manages only those pools and
ignores instances tagged with any other value. Otherwise it manages every pool.

## Upgrading

### From v0 to v1

- The module needs AWS provider 6.58.0 or newer, the first to accept the
  `python3.15` runtime it now uses.
- `pool_tag_values` defaults to `[]`, which manages every pool. If you set it,
  instance state changes now honor it too, so only instances in those pools
  get addresses.

## License

Apache-2.0. See [LICENSE](LICENSE).
