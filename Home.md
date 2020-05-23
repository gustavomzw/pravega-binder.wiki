# Welcome to the pravega-binder wiki!

## Testing using AWS ECS

```shell script
ecs-cli configure --cluster pravega --default-launch-type FARGATE --config-name pravega --region us-west-2
```

ecs-cli configure profile --access-key XXX --secret-key XXX --profile-name pravega-profile