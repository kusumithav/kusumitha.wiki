{
    "AWSTemplateFormatVersion": "2010-09-09",
    "Resources": {
        "Lambdafullaccess": {
            "Type": "AWS::IAM::Policy",
            "Properties": {
                "PolicyName": "Lambda-full-access",
                "PolicyDocument": {
                    "Statement": [
                        {
                            "Effect": "Allow",
                            "Action": [
                                "cloudformation:DescribeChangeSet",
                                "cloudformation:DescribeStackResources",
                                "cloudformation:DescribeStacks",
                                "cloudformation:GetTemplate",
                                "cloudformation:ListStackResources",
                                "cloudwatch:*",
                                "cognito-identity:ListIdentityPools",
                                "cognito-sync:GetCognitoEvents",
                                "cognito-sync:SetCognitoEvents",
                                "dynamodb:*",
                                "ec2:DescribeSecurityGroups",
                                "ec2:DescribeSubnets",
                                "ec2:DescribeVpcs",
                                "events:*",
                                "iam:GetPolicy",
                                "iam:GetPolicyVersion",
                                "iam:GetRole",
                                "iam:GetRolePolicy",
                                "iam:ListAttachedRolePolicies",
                                "iam:ListRolePolicies",
                                "iam:ListRoles",
                                "iam:PassRole",
                                "iot:AttachPrincipalPolicy",
                                "iot:AttachThingPrincipal",
                                "iot:CreateKeysAndCertificate",
                                "iot:CreatePolicy",
                                "iot:CreateThing",
                                "iot:CreateTopicRule",
                                "iot:DescribeEndpoint",
                                "iot:GetTopicRule",
                                "iot:ListPolicies",
                                "iot:ListThings",
                                "iot:ListTopicRules",
                                "iot:ReplaceTopicRule",
                                "kinesis:DescribeStream",
                                "kinesis:ListStreams",
                                "kinesis:PutRecord",
                                "kms:ListAliases",
                                "lambda:*",
                                "logs:*",
                                "s3:*",
                                "sns:ListSubscriptions",
                                "sns:ListSubscriptionsByTopic",
                                "sns:ListTopics",
                                "sns:Publish",
                                "sns:Subscribe",
                                "sns:Unsubscribe",
                                "sqs:ListQueues",
                                "sqs:SendMessage",
                                "tag:GetResources",
                                "xray:PutTelemetryRecords",
                                "xray:PutTraceSegments",
                                "cloudwatch:PutMetricData",
                                "ds:CreateComputer",
                                "ds:DescribeDirectories",
                                "ec2:DescribeInstanceStatus",
                                "logs:*",
                                "ssm:*",
                                "ec2messages:*"
                            ],
                            "Resource": "*"
                        }
                    ]
                },
                "Roles": [
                    {
                        "Ref": "Lambdafullaccessrole"
                    }
                ]
            }
        },
        "Lambdafullaccessrole": {
            "Type": "AWS::IAM::Role",
            "Properties": {
                "AssumeRolePolicyDocument": {
                    "Version": "2012-10-17",
                    "Statement": [
                        {
                            "Effect": "Allow",
                            "Principal": {
                                "Service": [
                                    "lambda.amazonaws.com"
                                ]
                            },
                            "Action": [
                                "sts:AssumeRole"
                            ]
                        }
                    ]
                },
                "Path": "/"
            }
        }
    },
  "Outputs" : {
  "iam" : {
    "Description" : "Lambda IAM Arn",
    "Value" : { "Fn::GetAtt" : ["Lambdafullaccessrole", "Arn"] },
    "Export" : { "Name" : {"Fn::Sub": "Lambdarole" }}
  }
  }
}