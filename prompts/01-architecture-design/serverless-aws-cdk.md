# Serverless Architecture with AWS CDK

## Objective

Design and deploy a production-grade serverless application on AWS using Infrastructure as Code (IaC) with AWS CDK. The architecture must be cost-optimized, scalable, and follow AWS Well-Architected Framework principles.

---

## Core Architecture Components

### Mandatory AWS Services

1. **AWS Lambda**: Serverless compute for business logic
2. **API Gateway**: HTTP API or REST API for request routing
3. **DynamoDB**: NoSQL database with on-demand or provisioned capacity
4. **S3**: Object storage for static assets and data lakes
5. **EventBridge**: Event bus for decoupled event-driven architecture
6. **Step Functions**: Orchestration for complex workflows
7. **CloudWatch**: Logging, metrics, and alarms
8. **X-Ray**: Distributed tracing for performance analysis

---

## Technology Stack

### Infrastructure as Code

- **AWS CDK**: TypeScript or Python for type-safe infrastructure definitions
- **CDK Constructs**: L3 constructs for common patterns (aws-lambda-nodejs, aws-apigatewayv2-integrations)
- **CDK Pipelines**: Self-mutating CI/CD pipelines for automated deployments

### Lambda Runtime Selection

- **Node.js 20.x**: Fast cold starts, excellent for API handlers
- **Python 3.12**: Rich ecosystem for data processing and ML
- **Go 1.x**: Ultra-fast execution, minimal cold start overhead
- **Custom Runtime**: Use for specialized requirements (Rust, .NET)

---

## CDK Project Structure

```
serverless-app/
├── bin/
│   └── app.ts                    # CDK app entry point
├── lib/
│   ├── stacks/
│   │   ├── api-stack.ts          # API Gateway + Lambda
│   │   ├── database-stack.ts     # DynamoDB tables
│   │   ├── storage-stack.ts      # S3 buckets
│   │   └── pipeline-stack.ts     # CI/CD pipeline
│   ├── constructs/
│   │   ├── lambda-function.ts    # Reusable Lambda construct
│   │   └── api-endpoint.ts       # API + Lambda integration
│   └── config/
│       ├── dev.ts                # Development environment config
│       └── prod.ts               # Production environment config
├── lambda/
│   ├── handlers/
│   │   ├── create-user/
│   │   │   ├── index.ts
│   │   │   └── package.json
│   │   └── get-user/
│   │       ├── index.ts
│   │       └── package.json
│   └── layers/
│       └── common/               # Shared dependencies
├── test/
│   ├── unit/
│   └── integration/
├── cdk.json
├── package.json
└── tsconfig.json
```

---

## Lambda Function Design

### Handler Pattern

```typescript
// lambda/handlers/create-user/index.ts
import { APIGatewayProxyEventV2, APIGatewayProxyResultV2 } from 'aws-lambda';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, PutCommand } from '@aws-sdk/lib-dynamodb';
import { v4 as uuidv4 } from 'uuid';

const client = new DynamoDBClient({});
const docClient = DynamoDBDocumentClient.from(client);

interface CreateUserRequest {
  email: string;
  name: string;
}

export const handler = async (
  event: APIGatewayProxyEventV2
): Promise<APIGatewayProxyResultV2> => {
  console.log('Event:', JSON.stringify(event, null, 2));
  
  try {
    // Parse and validate request
    const body: CreateUserRequest = JSON.parse(event.body || '{}');
    
    if (!body.email || !body.name) {
      return {
        statusCode: 400,
        body: JSON.stringify({ error: 'Missing required fields' })
      };
    }
    
    // Create user
    const userId = uuidv4();
    const timestamp = new Date().toISOString();
    
    await docClient.send(new PutCommand({
      TableName: process.env.TABLE_NAME!,
      Item: {
        PK: `USER#${userId}`,
        SK: `METADATA`,
        userId,
        email: body.email,
        name: body.name,
        createdAt: timestamp,
        updatedAt: timestamp
      },
      ConditionExpression: 'attribute_not_exists(PK)'
    }));
    
    return {
      statusCode: 201,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        userId,
        email: body.email,
        name: body.name,
        createdAt: timestamp
      })
    };
    
  } catch (error) {
    console.error('Error:', error);
    
    if (error.name === 'ConditionalCheckFailedException') {
      return {
        statusCode: 409,
        body: JSON.stringify({ error: 'User already exists' })
      };
    }
    
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Internal server error' })
    };
  }
};
```

### Lambda Optimization

```typescript
// Reuse SDK clients outside handler (connection pooling)
const client = new DynamoDBClient({
  maxAttempts: 3,
  requestHandler: {
    connectionTimeout: 3000,
    socketTimeout: 3000
  }
});

// Use environment variables for configuration
const TABLE_NAME = process.env.TABLE_NAME!;
const REGION = process.env.AWS_REGION!;

// Implement graceful error handling
const withErrorHandling = (handler: Function) => async (event: any) => {
  try {
    return await handler(event);
  } catch (error) {
    console.error('Unhandled error:', error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Internal server error' })
    };
  }
};
```

---

## CDK Stack Implementation

### API Stack

```typescript
// lib/stacks/api-stack.ts
import * as cdk from 'aws-cdk-lib';
import * as apigatewayv2 from 'aws-cdk-lib/aws-apigatewayv2';
import * as integrations from 'aws-cdk-lib/aws-apigatewayv2-integrations';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as nodejs from 'aws-cdk-lib/aws-lambda-nodejs';
import * as logs from 'aws-cdk-lib/aws-logs';
import { Construct } from 'constructs';

interface ApiStackProps extends cdk.StackProps {
  tableName: string;
  tableArn: string;
}

export class ApiStack extends cdk.Stack {
  public readonly api: apigatewayv2.HttpApi;
  
  constructor(scope: Construct, id: string, props: ApiStackProps) {
    super(scope, id, props);
    
    // Create Lambda functions
    const createUserFn = new nodejs.NodejsFunction(this, 'CreateUserFunction', {
      entry: 'lambda/handlers/create-user/index.ts',
      handler: 'handler',
      runtime: lambda.Runtime.NODEJS_20_X,
      architecture: lambda.Architecture.ARM_64,
      timeout: cdk.Duration.seconds(10),
      memorySize: 512,
      environment: {
        TABLE_NAME: props.tableName,
        NODE_OPTIONS: '--enable-source-maps'
      },
      bundling: {
        minify: true,
        sourceMap: true,
        target: 'es2022',
        externalModules: ['@aws-sdk/*']  // Use AWS SDK v3 from Lambda runtime
      },
      logRetention: logs.RetentionDays.ONE_WEEK,
      tracing: lambda.Tracing.ACTIVE
    });
    
    // Grant DynamoDB permissions
    createUserFn.addToRolePolicy(new cdk.aws_iam.PolicyStatement({
      actions: ['dynamodb:PutItem'],
      resources: [props.tableArn]
    }));
    
    // Create HTTP API
    this.api = new apigatewayv2.HttpApi(this, 'HttpApi', {
      apiName: `${cdk.Stack.of(this).stackName}-api`,
      description: 'Serverless API',
      corsPreflight: {
        allowOrigins: ['*'],
        allowMethods: [apigatewayv2.CorsHttpMethod.ANY],
        allowHeaders: ['*'],
        maxAge: cdk.Duration.days(1)
      }
    });
    
    // Add routes
    this.api.addRoutes({
      path: '/users',
      methods: [apigatewayv2.HttpMethod.POST],
      integration: new integrations.HttpLambdaIntegration(
        'CreateUserIntegration',
        createUserFn
      )
    });
    
    // Add custom domain (optional)
    // const domain = new apigatewayv2.DomainName(this, 'Domain', {
    //   domainName: 'api.example.com',
    //   certificate: certificate
    // });
    // new apigatewayv2.ApiMapping(this, 'ApiMapping', {
    //   api: this.api,
    //   domainName: domain
    // });
    
    // Outputs
    new cdk.CfnOutput(this, 'ApiUrl', {
      value: this.api.url!,
      description: 'API Gateway URL'
    });
  }
}
```

### Database Stack

```typescript
// lib/stacks/database-stack.ts
import * as cdk from 'aws-cdk-lib';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import { Construct } from 'constructs';

export class DatabaseStack extends cdk.Stack {
  public readonly table: dynamodb.Table;
  
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    // Create DynamoDB table with single-table design
    this.table = new dynamodb.Table(this, 'Table', {
      tableName: `${cdk.Stack.of(this).stackName}-table`,
      partitionKey: {
        name: 'PK',
        type: dynamodb.AttributeType.STRING
      },
      sortKey: {
        name: 'SK',
        type: dynamodb.AttributeType.STRING
      },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,  // On-demand pricing
      pointInTimeRecovery: true,
      removalPolicy: cdk.RemovalPolicy.RETAIN,  // Prevent accidental deletion
      encryption: dynamodb.TableEncryption.AWS_MANAGED,
      stream: dynamodb.StreamViewType.NEW_AND_OLD_IMAGES,  // Enable streams for CDC
      
      // Global Secondary Indexes
      globalSecondaryIndexes: [
        {
          indexName: 'GSI1',
          partitionKey: {
            name: 'GSI1PK',
            type: dynamodb.AttributeType.STRING
          },
          sortKey: {
            name: 'GSI1SK',
            type: dynamodb.AttributeType.STRING
          },
          projectionType: dynamodb.ProjectionType.ALL
        }
      ]
    });
    
    // Add auto-scaling for provisioned capacity (if using provisioned mode)
    // const readScaling = this.table.autoScaleReadCapacity({
    //   minCapacity: 5,
    //   maxCapacity: 100
    // });
    // readScaling.scaleOnUtilization({
    //   targetUtilizationPercent: 70
    // });
    
    // CloudWatch alarms
    this.table.metricConsumedReadCapacityUnits().createAlarm(this, 'ReadCapacityAlarm', {
      threshold: 80,
      evaluationPeriods: 2,
      alarmDescription: 'Read capacity exceeds 80%'
    });
    
    // Outputs
    new cdk.CfnOutput(this, 'TableName', {
      value: this.table.tableName,
      description: 'DynamoDB table name'
    });
    
    new cdk.CfnOutput(this, 'TableArn', {
      value: this.table.tableArn,
      description: 'DynamoDB table ARN'
    });
  }
}
```

---

## DynamoDB Single-Table Design

### Access Patterns

```typescript
// Single table design for multiple entities
interface TableItem {
  PK: string;      // Partition key
  SK: string;      // Sort key
  GSI1PK?: string; // GSI1 partition key
  GSI1SK?: string; // GSI1 sort key
  [key: string]: any;
}

// User entity
const userItem: TableItem = {
  PK: 'USER#123',
  SK: 'METADATA',
  GSI1PK: 'EMAIL#user@example.com',
  GSI1SK: 'USER#123',
  userId: '123',
  email: 'user@example.com',
  name: 'John Doe',
  createdAt: '2024-05-18T10:00:00Z'
};

// Order entity
const orderItem: TableItem = {
  PK: 'USER#123',
  SK: 'ORDER#456',
  GSI1PK: 'ORDER#456',
  GSI1SK: 'STATUS#PENDING',
  orderId: '456',
  userId: '123',
  status: 'PENDING',
  totalAmount: 99.99,
  createdAt: '2024-05-18T11:00:00Z'
};

// Query patterns
// 1. Get user by ID: Query PK='USER#123' AND SK='METADATA'
// 2. Get user by email: Query GSI1 where GSI1PK='EMAIL#user@example.com'
// 3. Get user's orders: Query PK='USER#123' AND SK begins_with 'ORDER#'
// 4. Get order by ID: Query GSI1 where GSI1PK='ORDER#456'
// 5. Get orders by status: Query GSI1 where GSI1SK begins_with 'STATUS#PENDING'
```

---

## Event-Driven Architecture

### EventBridge Integration

```typescript
// lib/stacks/event-stack.ts
import * as events from 'aws-cdk-lib/aws-events';
import * as targets from 'aws-cdk-lib/aws-events-targets';
import * as lambda from 'aws-cdk-lib/aws-lambda';

export class EventStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    // Create custom event bus
    const eventBus = new events.EventBus(this, 'EventBus', {
      eventBusName: `${cdk.Stack.of(this).stackName}-events`
    });
    
    // Create event handler Lambda
    const eventHandler = new nodejs.NodejsFunction(this, 'EventHandler', {
      entry: 'lambda/handlers/process-event/index.ts',
      handler: 'handler',
      runtime: lambda.Runtime.NODEJS_20_X
    });
    
    // Create EventBridge rule
    new events.Rule(this, 'UserCreatedRule', {
      eventBus,
      eventPattern: {
        source: ['user.service'],
        detailType: ['UserCreated']
      },
      targets: [new targets.LambdaFunction(eventHandler)]
    });
    
    // Publish events from Lambda
    eventBus.grantPutEventsTo(eventHandler);
  }
}
```

### Publishing Events

```typescript
// lambda/handlers/create-user/index.ts
import { EventBridgeClient, PutEventsCommand } from '@aws-sdk/client-eventbridge';

const eventBridge = new EventBridgeClient({});

async function publishUserCreatedEvent(userId: string, email: string) {
  await eventBridge.send(new PutEventsCommand({
    Entries: [
      {
        Source: 'user.service',
        DetailType: 'UserCreated',
        Detail: JSON.stringify({
          userId,
          email,
          timestamp: new Date().toISOString()
        }),
        EventBusName: process.env.EVENT_BUS_NAME
      }
    ]
  }));
}
```

---

## Step Functions Orchestration

### State Machine Definition

```typescript
// lib/stacks/workflow-stack.ts
import * as sfn from 'aws-cdk-lib/aws-stepfunctions';
import * as tasks from 'aws-cdk-lib/aws-stepfunctions-tasks';

export class WorkflowStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    // Define tasks
    const validateOrder = new tasks.LambdaInvoke(this, 'ValidateOrder', {
      lambdaFunction: validateOrderFn,
      outputPath: '$.Payload'
    });
    
    const processPayment = new tasks.LambdaInvoke(this, 'ProcessPayment', {
      lambdaFunction: processPaymentFn,
      outputPath: '$.Payload'
    });
    
    const fulfillOrder = new tasks.LambdaInvoke(this, 'FulfillOrder', {
      lambdaFunction: fulfillOrderFn,
      outputPath: '$.Payload'
    });
    
    const sendNotification = new tasks.LambdaInvoke(this, 'SendNotification', {
      lambdaFunction: sendNotificationFn,
      outputPath: '$.Payload'
    });
    
    // Define workflow
    const definition = validateOrder
      .next(new sfn.Choice(this, 'IsValid?')
        .when(sfn.Condition.booleanEquals('$.valid', true), processPayment
          .next(new sfn.Choice(this, 'PaymentSuccess?')
            .when(sfn.Condition.stringEquals('$.status', 'SUCCESS'), fulfillOrder
              .next(sendNotification)
              .next(new sfn.Succeed(this, 'OrderCompleted'))
            )
            .otherwise(new sfn.Fail(this, 'PaymentFailed', {
              error: 'PaymentError',
              cause: 'Payment processing failed'
            }))
          )
        )
        .otherwise(new sfn.Fail(this, 'ValidationFailed', {
          error: 'ValidationError',
          cause: 'Order validation failed'
        }))
      );
    
    // Create state machine
    const stateMachine = new sfn.StateMachine(this, 'OrderWorkflow', {
      definition,
      timeout: cdk.Duration.minutes(5),
      tracingEnabled: true
    });
    
    // Grant permissions
    stateMachine.grantStartExecution(apiLambda);
  }
}
```

---

## Security Best Practices

### IAM Least Privilege

```typescript
// Grant only required permissions
lambdaFunction.addToRolePolicy(new iam.PolicyStatement({
  actions: [
    'dynamodb:GetItem',
    'dynamodb:PutItem',
    'dynamodb:UpdateItem'
  ],
  resources: [table.tableArn],
  conditions: {
    'ForAllValues:StringEquals': {
      'dynamodb:LeadingKeys': ['USER#${aws:userid}']
    }
  }
}));
```

### Secrets Management

```typescript
import * as secretsmanager from 'aws-cdk-lib/aws-secretsmanager';

const apiKey = new secretsmanager.Secret(this, 'ApiKey', {
  secretName: `${cdk.Stack.of(this).stackName}/api-key`,
  generateSecretString: {
    secretStringTemplate: JSON.stringify({ username: 'admin' }),
    generateStringKey: 'password',
    excludePunctuation: true
  }
});

// Grant Lambda read access
apiKey.grantRead(lambdaFunction);

// Use in Lambda
const secret = await secretsManager.getSecretValue({
  SecretId: process.env.SECRET_ARN
}).promise();
```

### VPC Configuration (Optional)

```typescript
import * as ec2 from 'aws-cdk-lib/aws-ec2';

const vpc = new ec2.Vpc(this, 'Vpc', {
  maxAzs: 2,
  natGateways: 1
});

const lambdaFunction = new nodejs.NodejsFunction(this, 'Function', {
  vpc,
  vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
  securityGroups: [securityGroup]
});
```

---

## Monitoring and Observability

### CloudWatch Dashboards

```typescript
import * as cloudwatch from 'aws-cdk-lib/aws-cloudwatch';

const dashboard = new cloudwatch.Dashboard(this, 'Dashboard', {
  dashboardName: `${cdk.Stack.of(this).stackName}-dashboard`
});

dashboard.addWidgets(
  new cloudwatch.GraphWidget({
    title: 'Lambda Invocations',
    left: [lambdaFunction.metricInvocations()],
    right: [lambdaFunction.metricErrors()]
  }),
  new cloudwatch.GraphWidget({
    title: 'Lambda Duration',
    left: [lambdaFunction.metricDuration()]
  }),
  new cloudwatch.GraphWidget({
    title: 'API Gateway Requests',
    left: [api.metricCount()],
    right: [api.metric4XXError(), api.metric5XXError()]
  })
);
```

### X-Ray Tracing

```typescript
// Enable X-Ray in Lambda
const lambdaFunction = new nodejs.NodejsFunction(this, 'Function', {
  tracing: lambda.Tracing.ACTIVE
});

// Use X-Ray SDK in Lambda code
import AWSXRay from 'aws-xray-sdk-core';
const AWS = AWSXRay.captureAWS(require('aws-sdk'));

// Create subsegments for custom tracing
const segment = AWSXRay.getSegment();
const subsegment = segment.addNewSubsegment('CustomOperation');
try {
  await performOperation();
  subsegment.close();
} catch (error) {
  subsegment.addError(error);
  subsegment.close();
  throw error;
}
```

---

## CI/CD Pipeline

### CDK Pipelines

```typescript
// lib/stacks/pipeline-stack.ts
import * as pipelines from 'aws-cdk-lib/pipelines';
import * as codebuild from 'aws-cdk-lib/aws-codebuild';

export class PipelineStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    const pipeline = new pipelines.CodePipeline(this, 'Pipeline', {
      pipelineName: `${cdk.Stack.of(this).stackName}-pipeline`,
      synth: new pipelines.ShellStep('Synth', {
        input: pipelines.CodePipelineSource.gitHub('owner/repo', 'main'),
        commands: [
          'npm ci',
          'npm run build',
          'npm run test',
          'npx cdk synth'
        ]
      }),
      codeBuildDefaults: {
        buildEnvironment: {
          buildImage: codebuild.LinuxBuildImage.STANDARD_7_0,
          computeType: codebuild.ComputeType.SMALL
        }
      }
    });
    
    // Add stages
    pipeline.addStage(new ApplicationStage(this, 'Dev', {
      env: { account: '111111111111', region: 'us-east-1' }
    }));
    
    pipeline.addStage(new ApplicationStage(this, 'Prod', {
      env: { account: '222222222222', region: 'us-east-1' }
    }), {
      pre: [
        new pipelines.ManualApprovalStep('PromoteToProd')
      ]
    });
  }
}
```

---

## Cost Optimization

### Lambda Optimization

- Use ARM64 architecture (20% cost reduction)
- Right-size memory allocation (test 512MB, 1024MB, 1536MB)
- Minimize cold starts with provisioned concurrency (critical paths only)
- Use Lambda layers for shared dependencies
- Set appropriate timeout values (avoid default 3 seconds)

### DynamoDB Optimization

- Use on-demand billing for unpredictable workloads
- Use provisioned capacity with auto-scaling for predictable workloads
- Implement caching with DAX for read-heavy workloads
- Archive old data to S3 with DynamoDB exports

### API Gateway Optimization

- Use HTTP API instead of REST API (70% cost reduction)
- Enable caching for GET requests
- Implement request throttling to prevent abuse

---

## Critical Rules

- **Always use CDK constructs**: Never write raw CloudFormation
- **Always enable X-Ray tracing**: Required for debugging distributed systems
- **Always implement error handling**: Use try-catch and return proper status codes
- **Always use environment variables**: Never hardcode configuration
- **Always grant least privilege IAM**: Only required permissions
- **Always enable CloudWatch logs**: Set retention period to control costs
- **Always use ARM64 architecture**: 20% cost savings for Lambda
- **Always implement idempotency**: Use idempotency tokens for critical operations
- **Always version APIs**: Use API Gateway stages for versioning
- **Always test locally**: Use SAM CLI or LocalStack before deployment

---

## Expected Deliverables

1. CDK project with TypeScript/Python
2. Lambda functions with proper error handling
3. DynamoDB table with single-table design
4. API Gateway with CORS and authentication
5. EventBridge integration for event-driven flows
6. Step Functions for complex workflows
7. CloudWatch dashboards and alarms
8. X-Ray tracing configuration
9. CI/CD pipeline with CDK Pipelines
10. Cost optimization report

---

## Success Criteria

- CDK deployment completes without errors
- All Lambda functions execute successfully
- API Gateway returns correct responses
- DynamoDB queries execute under 10ms
- X-Ray traces show complete request flow
- CloudWatch alarms trigger on errors
- CI/CD pipeline deploys to multiple environments
- Cost under $50/month for development environment
- Load test handles 1000 requests/second
- Security scan passes with no critical issues
