Terraform for creating flowlogs for a VPC:

```
# flow_logs.tf

resource "aws_flow_log" "flow-logs" {
  log_destination   = "${aws_cloudwatch_log_group.flow-logs.arn}"
  iam_role_arn      = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:role/flow-logs-role"
  vpc_id            = "${aws_vpc.vpc.id}"
  traffic_type      = "ALL"
}

resource "aws_cloudwatch_log_group" "flow-logs" {
  name              = "flow-logs-${var.app}-${var.env}"
  retention_in_days = "60"
}
```