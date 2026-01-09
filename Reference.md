aws cloudformation delete-stack --stack-name dil-julyTPMPipeline --region us-west-2
 aws cloudformation describe-stack-events --stack-name dil-julyTPMPipeline --region us-west-2
 


[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dil-julyTPMNotification

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dil-julyTPM

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dill-NageshTPMNotification

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dill-NageshTPM

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name JhaNageshTPM

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name tpm-svTPM

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name tpm-shagunTPM

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dil-julyTPMNotification

[cloudshell-user@ip-10-136-106-192 ~]$ aws cloudformation delete-stack --stack-name dil-julyTPM

[cloudshell-user@ip-10-136-106-192 ~]$
 
 aws ecs execute-command --cluster arn:aws:ecs:us-west-2:633068585324:cluster/TPM-EcsCluster97242B84-CSGH1pAS8RSz --task arn:aws:ecs:us-west-2:633068585324:task/TPM-EcsCluster97242B84-CSGH1pAS8RSz/0c0bc5416fb8471d98376ec4cf822d92 --container tpmWebContainer --command bash --interactive

 sudo lsof -i :7071
 
sudo kill -9 <PID>
 
npm run start -- --port 7072
 

 aws ecs execute-command --cluster arn:aws:ecs:us-west-2:633068585324:cluster/TPM-EcsCluster97242B84-CSGH1pAS8RSz --task arn:aws:ecs:us-west-2:633068585324:task/TPM-EcsCluster97242B84-CSGH1pAS8RSz/0f99027bd73847fea6601853bc5d4720 --container tpmWebContainer --command bash --interactive


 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

grep "php_sync_process" /var/log/syslog.1

grep "php_sync_process" /var/log/syslog.1

[profile dil-3pm-dev]                                                                                                   output=json                                                                                                             region=us-east-1                                                                                                        sso_start_url=https://dil-aws.awsapps.com/start                                                                         sso_region=us-west-2                                                                                                    sso_account_id=633068585324                                                                                             sso_role_name=AWSAdministratorAccess                                                                                                                                                                                                            [default]                                                                                                               region=us-east-1                                                                                                        output=json                                                                                                                                                                                                                                     [profile svaish]

aws ecs execute-command --cluster arn:aws:ecs:us-west-2:633068585324:cluster/FwAppInfra-EcsCluster97242B84-0TVGkbWFZ44U --task arn:aws:ecs:us-west-2:633068585324:task/FwAppInfra-EcsCluster97242B84-0TVGkbWFZ44U/5aea6aab94d54d7c8de0d15ffc564685 --container tpmWebContainer --command bash --interactive


aws cloudwatch get-metric-statistics \
  --namespace "AWS/ECS" \
  --metric-name "MemoryUtilization" \
  --dimensions Name=ServiceName,Value=mjuneCronService Name=ClusterName,Value=mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm \
  --start-time $(date -u -d '6 hours ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average
 
# Just get average CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace "AWS/ECS" \
  --metric-name "CPUUtilization" \
  --dimensions Name=ServiceName,Value=mjuneCronService Name=ClusterName,Value=mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm \
  --start-time $(date -u -d '6 hours ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average
 
# Get all available statistics
aws cloudwatch get-metric-statistics \
  --namespace "AWS/ECS" \
  --metric-name "CPUUtilization" \
  --dimensions Name=ServiceName,Value=mjuneCronService Name=ClusterName,Value=mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm \
  --start-time $(date -u -d '6 hours ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average Maximum Minimum SampleCount
 
aws cloudwatch get-metric-statistics \
  --namespace "AWS/ECS" \
  --metric-name "CPUUtilization" \
  --dimensions Name=ServiceName,Value=mjuneCronService Name=ClusterName,Value=mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm \
  --start-time $(date -u -d '6 hours ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average Maximum
 
aws ecs execute-command --cluster arn:aws:ecs:us-west-2:633068585324:cluster/mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm --task arn:aws:ecs:us-west-2:633068585324:task/mjuneTPM-EcsCluster97242B84-EyJ8nT88yPAm/f39afdbc4e8d4090be73d19fda6b7e40 --container tpmWebContainer --command bash --interactive
 
document
subdomain
sftphost
 cd /home/svaish/projects/ste-eng-securimate-next/client && npm install @diligentcorp/atlas-theme-mui --legacy-peer-deps
 
npm add @mui/material @emotion/react @emotion/styled --legacy-peer-deps
 
npm install @diligentcorp/atlas-theme-mui @diligentcorp/atlas-theme-mui-data-grid @diligentcorp/atlas-theme-mui-date-pickers --legacy-peer-deps
 
cd /home/svaish/projects/ste-eng-securimate-next/client && npm install @diligentcorp/atlas-theme-mui @diligentcorp/atlas-theme-mui-data-grid @diligentcorp/atlas-theme-mui-date-pickers --legacy-peer-deps
 AWS_PROFILE=dil-3pm-dev DIL_CDK_SCOPE=test GIT_BRANCH=cron-fix npx cdk deploy PipelineDev

 
https://github.com/DiligentCorp/ste-eng-securimate/settings/environments
 




 const https = require('https');
 
exports.handler = async (event) => {
  console.log('Received event:', JSON.stringify(event, null, 2));
 
  try {
    const detail = event.detail;
    const pipelineExecutionId = detail['execution-id'];
    const pipelineState = detail.state;
    const pipelineName = detail.pipeline;
   
    console.log('Processing ' + pipelineState + ' event for pipeline: ' + pipelineName);
   
    if (pipelineState === 'FAILED') {
      await sendFailureNotification({
        pipelineName: pipelineName,
        pipelineState: pipelineState,
        executionId: pipelineExecutionId,
        account: detail['account-id'] || process.env.AWS_ACCOUNT_ID,
        region: detail.region || process.env.AWS_REGION
      });
    } else if (pipelineState === 'SUCCEEDED') {
      await sendSuccessNotification({
        pipelineName: pipelineName,
        pipelineState: pipelineState,
        executionId: pipelineExecutionId,
        account: detail['account-id'] || process.env.AWS_ACCOUNT_ID,
        region: detail.region || process.env.AWS_REGION
      });
    }
   
    console.log('Notification sent successfully');
    return { statusCode: 200, body: 'Notification sent successfully' };
  } catch (error) {
    console.error('Error:', error);
    return { statusCode: 500, body: 'Error sending notification' };
  }
};
 
async function sendFailureNotification(notificationData) {
  const summary = 'Pipeline FAILED: ' + notificationData.pipelineName;
  const title = 'Pipeline Failed: ' + notificationData.pipelineName;
  const subtitle = 'Execution ID: ' + notificationData.executionId;
  const statusValue = 'FAILED';
  const accountValue = notificationData.account + ' (Region: ' + notificationData.region + ')';
 
  const teamsMessage = {
    "@type": "MessageCard",
    "@context": "http://schema.org/extensions",
    "themeColor": "FF0000",
    "summary": summary,
    "sections": [
      {
        "activityTitle": title,
        "activitySubtitle": subtitle,
        "facts": [
          {
            "name": "Pipeline Name",
            "value": notificationData.pipelineName
          },
          {
            "name": "Status",
            "value": statusValue
          },
          {
            "name": "Account",
            "value": accountValue
          },
          {
            "name": "Execution ID",
            "value": notificationData.executionId
          },
          {
            "name": "Time",
            "value": new Date().toISOString()
          }
        ]
      }
    ]
  };
 
  return sendToTeams(teamsMessage);
}
 
async function sendSuccessNotification(notificationData) {
  const pipelineUrl = 'https://console.aws.amazon.com/codesuite/codepipeline/pipelines/' + notificationData.pipelineName + '/view';
  const summary = 'Pipeline SUCCESS: ' + notificationData.pipelineName;
  const title = '✅ Pipeline Succeeded: ' + notificationData.pipelineName;
  const subtitle = 'Execution ID: ' + notificationData.executionId;
  const statusValue = '✅ ' + notificationData.pipelineState;
  const accountValue = notificationData.account + ' (Region: ' + notificationData.region + ')';
 
  const teamsMessage = {
    "@type": "MessageCard",
    "@context": "http://schema.org/extensions",
    "themeColor": "00FF00",
    "summary": summary,
    "sections": [
      {
        "activityTitle": title,
        "activitySubtitle": subtitle,
        "facts": [
          {
            "name": "Pipeline Name",
            "value": notificationData.pipelineName
          },
          {
            "name": "Status",
            "value": statusValue
          },
          {
            "name": "Account",
            "value": accountValue
          },
          {
            "name": "Execution ID",
            "value": notificationData.executionId
          },
          {
            "name": "Time",
            "value": new Date().toISOString()
          }
        ]
      }
    ],
    "potentialAction": [
      {
        "@type": "OpenUri",
        "name": "View Pipeline",
        "targets": [
          {
            "os": "default",
            "uri": pipelineUrl
          }
        ]
      }
    ]
  };
 
  return sendToTeams(teamsMessage);
}
 
async function sendToTeams(message) {
  return new Promise((resolve, reject) => {
    const data = JSON.stringify(message);
    const webhookUrl = new URL(process.env.TEAMS_WEBHOOK_URL);
   
    console.log('Sending to Teams: ' + message.summary);
    console.log('Message size: ' + data.length + ' characters');
   
    const options = {
      hostname: webhookUrl.hostname,
      port: 443,
      path: webhookUrl.pathname + webhookUrl.search,
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Content-Length': data.length
      }
    };
 
    const req = https.request(options, (res) => {
      let responseData = '';
      res.on('data', (chunk) => responseData += chunk);
      res.on('end', () => {
        console.log('Teams webhook response: ' + res.statusCode + ' - ' + responseData);
        if (res.statusCode === 200 || res.statusCode === 202) {
          resolve(responseData);
        } else {
          reject(new Error('Teams webhook failed: ' + res.statusCode + ' - ' + responseData));
        }
      });
    });
 
    req.on('error', (error) => {
      console.error('Teams webhook error:', error);
      reject(error);
    });
    req.write(data);
    req.end();
  });
}
 






 import { Function, Runtime, Code } from 'aws-cdk-lib/aws-lambda';
import { Rule } from 'aws-cdk-lib/aws-events';
import { LambdaFunction } from 'aws-cdk-lib/aws-events-targets';
import { PolicyStatement } from 'aws-cdk-lib/aws-iam';
import { Construct } from 'constructs';
import { Duration } from 'aws-cdk-lib';
 
export interface CustomTeamsNotifierProps {
  teamsWebhookUrl: string;
  pipelineName: string;
  openAiApiKey?: string;
}
 
export class CustomTeamsNotifier extends Construct {
  constructor(scope: Construct, id: string, props: CustomTeamsNotifierProps) {
    super(scope, id);
 
    // Lambda function for professional pipeline notifications with real commit details
    const notificationFunction = new Function(this, 'CustomNotificationFunction', {
      runtime: Runtime.NODEJS_18_X,
      handler: 'index.handler',
      timeout: Duration.minutes(5),
      code: Code.fromInline(`
const https = require('https');
 
exports.handler = async (event) => {
  console.log('Professional pipeline notification handler started');
  console.log('Event received:', JSON.stringify(event, null, 2));
 
  try {
    const detail = event.detail;
    const pipelineState = detail.state;
    const pipelineName = detail.pipeline;
    const executionId = detail['execution-id'];
    const region = event.region || process.env.AWS_REGION;
    const accountId = event.account || process.env.AWS_ACCOUNT_ID;
   
    // Extract real commit details from the event
    const executionTrigger = detail['execution-trigger'] || {};
   
    console.log('Processing ' + pipelineState + ' for pipeline: ' + pipelineName);
    console.log('Commit details found:', JSON.stringify(executionTrigger, null, 2));
   
    // Get detailed pipeline failure information if it failed
    let pipelineFailureDetails = null;
    if (pipelineState === 'FAILED') {
      console.log('Pipeline failed - fetching detailed error information...');
      try {
        pipelineFailureDetails = await getPipelineFailureDetails(pipelineName, executionId, region);
        console.log('Pipeline failure details:', JSON.stringify(pipelineFailureDetails, null, 2));
      } catch (errorFetchError) {
        console.error('Failed to fetch pipeline error details:', errorFetchError.message);
        pipelineFailureDetails = {
          fetchError: errorFetchError.message,
          pipelineStatus: 'FAILED',
          failedActions: [],
          totalActions: 0,
          failureCount: 0
        };
      }
    }
   
    // Create professional Teams message with real data
    const message = createProfessionalTeamsMessage(pipelineState, {
      pipelineName: pipelineName,
      executionId: executionId,
      region: region,
      accountId: accountId,
      startTime: detail['start-time'],
      executionTrigger: executionTrigger,
      eventTime: event.time,
      failureDetails: pipelineFailureDetails
    });
   
    await sendToTeams(message);
    console.log('Professional Teams notification sent successfully');
   
    return { statusCode: 200, body: 'Professional notification sent successfully' };
  } catch (error) {
    console.error('Professional notification error:', error);
   
    // Send basic notification if detailed one fails
    try {
      const basicMessage = createBasicErrorMessage(error.message, event.detail);
      await sendToTeams(basicMessage);
      console.log('Basic error notification sent');
    } catch (basicError) {
      console.error('Failed to send basic notification:', basicError);
    }
   
    return { statusCode: 500, body: 'Error: ' + error.message };
  }
};
 
async function getPipelineFailureDetails(pipelineName, executionId, region) {
  const { CodePipelineClient, GetPipelineExecutionCommand, ListActionExecutionsCommand } = await import('@aws-sdk/client-codepipeline');
 
  try {
    console.log('Fetching pipeline execution details for:', pipelineName, executionId);
   
    // Initialize AWS SDK v3 client
    const client = new CodePipelineClient({ region: region });
   
    // Get pipeline execution details
    const executionCommand = new GetPipelineExecutionCommand({
      pipelineName: pipelineName,
      pipelineExecutionId: executionId
    });
   
    const executionResult = await client.send(executionCommand);
    console.log('Pipeline execution status:', executionResult.pipelineExecution.status);
   
    // Get action executions to find the failed actions
    const actionCommand = new ListActionExecutionsCommand({
      pipelineName: pipelineName,
      filter: {
        pipelineExecutionId: executionId
      }
    });
   
    const actionResult = await client.send(actionCommand);
    console.log('Action executions found:', actionResult.actionExecutionDetails.length);
   
    // Find failed actions and get detailed information
    const failedActions = actionResult.actionExecutionDetails.filter(action =>
      action.status === 'Failed'
    );
   
    console.log('Failed actions found:', failedActions.length);
   
    if (failedActions.length > 0) {
      const failureDetails = [];
     
      for (const action of failedActions) {
        const actionDetail = {
          stageName: action.stageName,
          actionName: action.actionName,
          actionType: action.actionTypeId?.provider || 'Unknown',
          status: action.status,
          startTime: action.startTime,
          lastUpdateTime: action.lastUpdateTime,
          actionExecutionId: action.actionExecutionId,
          errorCode: 'Unknown',
          errorMessage: 'No detailed error message available'
        };
       
        // Try to get more detailed error information
        if (action.output) {
          if (action.output.executionResult) {
            actionDetail.errorMessage = action.output.executionResult.externalExecutionSummary ||
                                      action.output.executionResult.externalExecutionUrl ||
                                      'Check AWS Console for detailed logs';
            actionDetail.errorCode = action.output.executionResult.externalExecutionId || 'Unknown';
          }
        }
       
        // For CodeBuild actions, try to get build logs
        if (action.actionTypeId?.provider === 'CodeBuild' && action.output?.executionResult?.externalExecutionId) {
          actionDetail.buildLogUrl = 'https://console.aws.amazon.com/codesuite/codebuild/projects/' +
                                   action.actionName + '/build/' +
                                   action.output.executionResult.externalExecutionId + '/log';
        }
       
        failureDetails.push(actionDetail);
      }
     
      return {
        pipelineStatus: executionResult.pipelineExecution.status,
        failedActions: failureDetails,
        totalActions: actionResult.actionExecutionDetails.length,
        failureCount: failedActions.length,
        executionArn: executionResult.pipelineExecution.pipelineExecutionArn
      };
    } else {
      return {
        pipelineStatus: executionResult.pipelineExecution.status,
        failedActions: [],
        totalActions: actionResult.actionExecutionDetails.length,
        failureCount: 0,
        generalError: 'Pipeline failed but no specific action failures found',
        executionArn: executionResult.pipelineExecution.pipelineExecutionArn
      };
    }
   
  } catch (error) {
    console.error('Error fetching pipeline failure details:', error);
    throw error;
  }
}
 
function createProfessionalTeamsMessage(state, data) {
  const isFailure = state === 'FAILED';
  const emoji = isFailure ? '🚨' : '✅';
  const color = isFailure ? 'FF4444' : '00AA44';
  const statusText = isFailure ? 'FAILED' : 'SUCCEEDED';
 
  const trigger = data.executionTrigger;
  const commitId = trigger['commit-id'] || 'Unknown';
  const shortCommitId = commitId.substring(0, 8);
 
  // Build URLs
  const pipelineUrl = 'https://console.aws.amazon.com/codesuite/codepipeline/pipelines/' + data.pipelineName + '/view?region=' + data.region;
  const repoName = trigger['full-repository-name'] || 'Unknown';
  const commitUrl = 'https://github.com/' + repoName + '/commit/' + commitId;
 
  // Professional card structure with real data
  const card = {
    "@type": "MessageCard",
    "@context": "http://schema.org/extensions",
    "summary": "Pipeline " + statusText + ": " + data.pipelineName,
    "themeColor": color,
    "sections": [
      {
        "activityTitle": emoji + " **AWS CodePipeline " + statusText + "**",
        "activitySubtitle": "**" + data.pipelineName + "**",
        "facts": [
          {
            "name": "**Pipeline Name:**",
            "value": data.pipelineName
          },
          {
            "name": "**Pipeline State:**",
            "value": statusText
          },
          {
            "name": "**Execution ID:**",
            "value": data.executionId
          },
          {
            "name": "**Account:**",
            "value": data.accountId
          },
          {
            "name": "**Region:**",
            "value": data.region
          },
          {
            "name": "**Commit ID:**",
            "value": shortCommitId + "..."
          },
          {
            "name": "**Event Time:**",
            "value": data.eventTime
          }
        ]
      }
    ]
  };
 
  // Add commit details section with real data
  card.sections.push({
    "activityTitle": "📝 **Commit Information**",
    "facts": [
      {
        "name": "**Author Email:**",
        "value": trigger['author-email'] || 'Unknown'
      },
      {
        "name": "**Author Name:**",
        "value": trigger['author-display-name'] || 'Unknown'
      },
      {
        "name": "**Commit Message:**",
        "value": trigger['commit-message'] || 'No message'
      },
      {
        "name": "**Branch:**",
        "value": trigger['branch-name'] || 'Unknown'
      },
      {
        "name": "**Repository:**",
        "value": trigger['full-repository-name'] || 'Unknown'
      },
      {
        "name": "**Author Date:**",
        "value": trigger['author-date'] || 'Unknown'
      },
      {
        "name": "**Pipeline Start Time:**",
        "value": data.startTime || 'Unknown'
      }
    ]
  });
 
  // Add failure details if pipeline failed - ENHANCED WITH DYNAMIC ERROR FETCHING
  if (isFailure) {
    const failureSection = {
      "activityTitle": "❌ **Detailed Failure Information**",
      "facts": []
    };
   
    if (data.failureDetails && data.failureDetails.failedActions && data.failureDetails.failedActions.length > 0) {
      // Add summary
      failureSection.facts.push({
        "name": "**Failed Actions Summary:**",
        "value": data.failureDetails.failureCount + " out of " + data.failureDetails.totalActions + " actions failed"
      });
     
      // Add each failed action details
      data.failureDetails.failedActions.forEach((action, index) => {
        const actionNum = index + 1;
       
        failureSection.facts.push({
          "name": "**Failed Stage " + actionNum + ":**",
          "value": action.stageName + " → " + action.actionName + " (" + action.actionType + ")"
        });
       
        failureSection.facts.push({
          "name": "**Error Message " + actionNum + ":**",
          "value": action.errorMessage
        });
       
        if (action.errorCode && action.errorCode !== 'Unknown') {
          failureSection.facts.push({
            "name": "**Error Code " + actionNum + ":**",
            "value": action.errorCode
          });
        }
       
        failureSection.facts.push({
          "name": "**Failure Time " + actionNum + ":**",
          "value": action.lastUpdateTime || 'Unknown'
        });
       
        // Add separator for multiple failures
        if (actionNum < data.failureDetails.failedActions.length) {
          failureSection.facts.push({
            "name": "**---**",
            "value": "---"
          });
        }
      });
     
    } else if (data.failureDetails && data.failureDetails.fetchError) {
      failureSection.facts.push({
        "name": "**Status:**",
        "value": "Pipeline execution failed"
      });
      failureSection.facts.push({
        "name": "**Error Fetch Issue:**",
        "value": data.failureDetails.fetchError
      });
      failureSection.facts.push({
        "name": "**Recommendation:**",
        "value": "Check AWS Console for detailed error information"
      });
    } else {
      // Fallback to original simple failure message
      failureSection.facts.push({
        "name": "**Status:**",
        "value": "Pipeline execution failed - check AWS Console for detailed error information"
      });
    }
   
    failureSection.facts.push({
      "name": "**Action Required:**",
      "value": "Review the failed stage and fix the issues in the code or configuration"
    });
   
    card.sections.push(failureSection);
  }
 
  // Add action buttons
  const actions = [
    {
      "@type": "OpenUri",
      "name": "🔍 View Pipeline",
      "targets": [
        {
          "os": "default",
          "uri": pipelineUrl
        }
      ]
    }
  ];
 
  // Add commit URL if we have repository info
  if (trigger['full-repository-name'] && commitId !== 'Unknown') {
    actions.push({
      "@type": "OpenUri",
      "name": "📋 View Commit",
      "targets": [
        {
          "os": "default",
          "uri": commitUrl
        }
      ]
    });
  }
 
  if (isFailure) {
    actions.push({
      "@type": "OpenUri",
      "name": "📊 View Logs",
      "targets": [
        {
          "os": "default",
          "uri": "https://console.aws.amazon.com/cloudwatch/home?region=" + data.region + "#logsV2:log-groups"
        }
      ]
    });
   
    // Add specific build logs if available
    if (data.failureDetails && data.failureDetails.failedActions) {
      data.failureDetails.failedActions.forEach(action => {
        if (action.buildLogUrl) {
          actions.push({
            "@type": "OpenUri",
            "name": "🔧 View " + action.actionName + " Logs",
            "targets": [
              {
                "os": "default",
                "uri": action.buildLogUrl
              }
            ]
          });
        }
      });
    }
  }
 
  card.potentialAction = actions;
 
  return card;
}
 
function createBasicErrorMessage(errorMsg, eventDetail) {
  return {
    "@type": "MessageCard",
    "@context": "http://schema.org/extensions",
    "summary": "Pipeline Notification Error",
    "themeColor": "FFAA00",
    "sections": [
      {
        "activityTitle": "⚠️ **Pipeline Notification System Error**",
        "facts": [
          {
            "name": "**Pipeline:**",
            "value": eventDetail.pipeline || 'Unknown'
          },
          {
            "name": "**State:**",
            "value": eventDetail.state || 'Unknown'
          },
          {
            "name": "**Error:**",
            "value": errorMsg
          },
          {
            "name": "**Time:**",
            "value": new Date().toISOString()
          }
        ]
      }
    ]
  };
}
 
async function sendToTeams(message) {
  return new Promise((resolve, reject) => {
    const data = JSON.stringify(message);
    const webhookUrl = new URL(process.env.TEAMS_WEBHOOK_URL);
   
    console.log('Sending professional Teams notification:');
    console.log('  Host:', webhookUrl.hostname);
    console.log('  Message summary:', message.summary);
    console.log('  Payload size:', data.length + ' bytes');
   
    const options = {
      hostname: webhookUrl.hostname,
      port: 443,
      path: webhookUrl.pathname + webhookUrl.search,
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Content-Length': Buffer.byteLength(data, 'utf8'),
        'User-Agent': 'AWS-Professional-Pipeline-Notifier/1.0'
      }
    };
 
    const req = https.request(options, (res) => {
      let responseData = '';
     
      res.on('data', (chunk) => {
        responseData += chunk;
      });
     
      res.on('end', () => {
        console.log('Teams professional notification response:');
        console.log('  Status:', res.statusCode);
        console.log('  Body:', responseData);
       
        if (res.statusCode >= 200 && res.statusCode < 300) {
          console.log('✅ Professional Teams notification sent successfully');
          resolve(responseData);
        } else {
          const error = 'Teams webhook failed: ' + res.statusCode + ' - ' + responseData;
          console.error('❌ ' + error);
          reject(new Error(error));
        }
      });
    });
 
    req.on('error', (error) => {
      console.error('❌ Professional notification request error:', error);
      reject(error);
    });
 
    req.write(data);
    req.end();
  });
}
      `),
      environment: {
        TEAMS_WEBHOOK_URL: props.teamsWebhookUrl,
        OPENAI_API_KEY: props.openAiApiKey || '',
      },
    });
 
    // Enhanced permissions for CodePipeline API access and logging
    notificationFunction.addToRolePolicy(
      new PolicyStatement({
        actions: [
          'logs:CreateLogGroup',
          'logs:CreateLogStream',
          'logs:PutLogEvents',
          'codepipeline:GetPipelineExecution',
          'codepipeline:GetPipelineState',
          'codepipeline:ListActionExecutions',
          'codepipeline:GetActionExecution',
        ],
        resources: ['*'],
      }),
    );
 
    // CloudWatch Event Rule for pipeline state changes
    const pipelineRule = new Rule(this, 'PipelineStateChangeRule', {
      eventPattern: {
        source: ['aws.codepipeline'],
        detailType: ['CodePipeline Pipeline Execution State Change'],
        detail: {
          pipeline: [props.pipelineName],
          state: ['FAILED', 'SUCCEEDED'],
        },
      },
    });
 
    pipelineRule.addTarget(new LambdaFunction(notificationFunction));
  }
}
 
 
code is freezing now  i am going to start work with genAI
 

 bash: aws: command not found

root@ip-10-29-4-5:/var/www/prod# ^C

root@ip-10-29-4-5:/var/www/prod# c -zv dev-info4c1proxysql.tcp.steeleglobal.net 16033

bash: c: command not found

root@ip-10-29-4-5:/var/www/prod# curl info4c1proxysql.tcp.steeleglobal.net:16033

curl: (6) Could not resolve host: info4c1proxysql.tcp.steeleglobal.net

root@ip-10-29-4-5:/var/www/prod# curl dev-info4c1proxysql.tcp.steeleglobal.net:16033

curl: (1) Received HTTP/0.9 when not allowed

root@ip-10-29-4-5:/var/www/prod# mysql -h dev-info4c1proxysql.steeleglobal.net -P16033 -u i4cread -p --ssl-mode=VERIFY_IDENTITY --ssl-ca=proxysql-ca.pem --ssl-cert=cert.pem --ssl-key=key.pem

Enter password: 

ERROR 2026 (HY000): SSL connection error: SSL_CTX_set_default_verify_paths failed

root@ip-10-29-4-5:/var/www/prod# mysql -h dev-info4c1proxysql.steeleglobal.net -P16033 -u i4cread -p

Enter password: 

ERROR 1045 (28000): ProxySQL Error: Access denied for user 'i4cread'@'10.0.0.241' (using password: YES)

root@ip-10-29-4-5:/var/www/prod# mysql -h dev-info4c1proxysql.steeleglobal.net -P16033 -u ic4awsread -p

Enter password: 

Welcome to the MySQL monitor.  Commands end with ; or \g.

Your MySQL connection id is 81

Server version: 8.0.42 (ProxySQL)
 
Copyright (c) 2000, 2025, Oracle and/or its affiliates.
 
Oracle is a registered trademark of Oracle Corporation and/or its

affiliates. Other names may be trademarks of their respective

owners.
 
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
 
mysql> show databases

    -> ^C

mysql> show databases;

+--------------------+

| Database           |

+--------------------+

| dev_info4c         |

| information_schema |

| performance_schema |

+--------------------+

3 rows in set (0.08 sec)
 
mysql>
 

 public function open($dbName = null)
    {
        if (!is_null($this->pdo)) {
            return true;
        }
        $this->currentHost = '';  // stays empty on failure to open
 
        if (0 && \Xtra::isCli()) {
            // what is opening the DB?
            $depth = 1;
            $bt = debug_backtrace(DEBUG_BACKTRACE_PROVIDE_OBJECT, 2);
            if (is_array($bt) && count($bt) > $depth && isset($bt[$depth]['file']) && isset($bt[$depth]['line'])) {
                $lead = strlen(realpath(__DIR__ . '/../../..')) + 1;
                fwrite(STDERR, substr($bt[$depth]['file'], $lead) . ':' . $bt[$depth]['line'] . PHP_EOL);
            }
        }
 
        try {
            // use supplied connection attributes or defaults
 
            $conn = $this->connection;
            $name = $port = '';
            if (!empty($dbName)) {
                $name = $dbName;
            }
        if ($this->hasXtraConf) {
                $host = \Xtra::arrayGet($conn, 'dbHost', \Xtra::conf('cms.dbHost'));
                $user = \Xtra::arrayGet($conn, 'dbUser', \Xtra::conf('cms.dbUser'));
                $pass = \Xtra::arrayGet($conn, 'dbPass', \Xtra::conf('cms.dbPass'));
                $port = \Xtra::arrayGet($conn, 'dbPort', \Xtra::conf('cms.dbPort'));
                if (empty($name)) {
                    $name = \Xtra::arrayGet($conn, 'dbName', $this->authDB); // default to base db
                }
                    } else {
                $host = \Xtra::arrayGet($conn, 'dbHost');
                $user = \Xtra::arrayGet($conn, 'dbUser');
                $pass = \Xtra::arrayGet($conn, 'dbPass');
                $port = \Xtra::arrayGet($conn, 'dbPort', '');
                if (empty($name)) {
                    $name = \Xtra::arrayGet($conn, 'dbName');
                }
            }
            $charset = \Xtra::arrayGet($conn, 'charset', 'utf8');
            $collate = \Xtra::arrayGet($conn, 'collate', 'utf8_general_ci');
            $options = \Xtra::arrayGet($conn, 'options', $this->options);
            $options[PDO::MYSQL_ATTR_USE_BUFFERED_QUERY]
                = (bool)\Xtra::arrayGet($conn, 'buffered', true);
 
            // Configure SSL for ProxySQL connection
            if ($host == 'dev-info4c1proxysql.steeleglobal.net') {
                $sslEnabled = getenv('DB_SSL_ENABLED');
               
                if ($sslEnabled === 'true' || filter_var($sslEnabled, FILTER_VALIDATE_BOOLEAN)) {
                    $sslCa = getenv('DB_SSL_CA');
                    $sslCert = getenv('DB_SSL_CERT');
                    $sslKey = getenv('DB_SSL_KEY');
                    $sslVerify = getenv('DB_SSL_VERIFY_SERVER_CERT');
                   
                    error_log("[MySqlPdo] SSL configuration for ProxySQL connection to {$host}:{$port}");
                    error_log("[MySqlPdo] DB_SSL_ENABLED: {$sslEnabled}");
                    error_log("[MySqlPdo] DB_SSL_CA: {$sslCa}");
                    error_log("[MySqlPdo] DB_SSL_CERT: {$sslCert}");
                    error_log("[MySqlPdo] DB_SSL_KEY: {$sslKey}");
                   
                    $sslFilesValid = true;
                   
                    // Validate and set SSL CA
                    if ($sslCa) {
                        if (file_exists($sslCa)) {
                            if (is_readable($sslCa)) {
                                $options[PDO::MYSQL_ATTR_SSL_CA] = $sslCa;
                                error_log("[MySqlPdo] ✓ SSL CA configured and readable: {$sslCa}");
                            } else {
                                error_log("[MySqlPdo] ✗ ERROR: SSL CA file exists but not readable: {$sslCa}");
                                $sslFilesValid = false;
                            }
                        } else {
                            error_log("[MySqlPdo] ✗ ERROR: SSL CA file does not exist: {$sslCa}");
                            $sslFilesValid = false;
                        }
                    } else {
                        error_log("[MySqlPdo] ✗ ERROR: DB_SSL_CA environment variable not set");
                        $sslFilesValid = false;
                    }
                   
                    // Validate and set SSL Certificate
                    if ($sslCert) {
                        if (file_exists($sslCert)) {
                            if (is_readable($sslCert)) {
                                $options[PDO::MYSQL_ATTR_SSL_CERT] = $sslCert;
                                error_log("[MySqlPdo] ✓ SSL Cert configured and readable: {$sslCert}");
                            } else {
                                error_log("[MySqlPdo] ✗ ERROR: SSL Cert file exists but not readable: {$sslCert}");
                                $sslFilesValid = false;
                            }
                        } else {
                            error_log("[MySqlPdo] ✗ ERROR: SSL Cert file does not exist: {$sslCert}");
                            $sslFilesValid = false;
                        }
                    } else {
                        error_log("[MySqlPdo] ✗ ERROR: DB_SSL_CERT environment variable not set");
                        $sslFilesValid = false;
                    }
                   
                    // Validate and set SSL Key
                    if ($sslKey) {
                        if (file_exists($sslKey)) {
                            if (is_readable($sslKey)) {
                                $options[PDO::MYSQL_ATTR_SSL_KEY] = $sslKey;
                                error_log("[MySqlPdo] ✓ SSL Key configured and readable: {$sslKey}");
                            } else {
                                error_log("[MySqlPdo] ✗ ERROR: SSL Key file exists but not readable: {$sslKey}");
                                $sslFilesValid = false;
                            }
            } else {
                            error_log("[MySqlPdo] ✗ ERROR: SSL Key file does not exist: {$sslKey}");
                            $sslFilesValid = false;
                        }
                    } else {
                        error_log("[MySqlPdo] ✗ ERROR: DB_SSL_KEY environment variable not set");
                        $sslFilesValid = false;
                    }
                   
                    // Set SSL verification mode
                    if ($sslVerify === 'false' || $sslVerify === '0') {
                        $options[PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT] = false;
                        error_log("[MySqlPdo] SSL server certificate verification: DISABLED");
                    } else {
                        $options[PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT] = true;
                        error_log("[MySqlPdo] SSL server certificate verification: ENABLED");
                    }
                   
                    if (!$sslFilesValid) {
                        error_log("[MySqlPdo] WARNING: SSL configuration incomplete - connection may fail");
                        error_log("[MySqlPdo] Please verify SSL certificate files exist at specified paths");
                    } else {
                        error_log("[MySqlPdo] ✓ All SSL certificates validated successfully");
                    }
            } else {
                    error_log("[MySqlPdo] WARNING: SSL NOT enabled for ProxySQL connection");
                    error_log("[MySqlPdo] ProxySQL may require SSL - connection might fail");
                }
            }
 
            $dsn = 'mysql:dbname=' . $name . ';host=' . $host;
            if ($port) {
                $dsn .= ';port=' . $port;
            }
           
            error_log("[MySqlPdo] Attempting connection...");
            error_log("[MySqlPdo]   DSN: {$dsn}");
            error_log("[MySqlPdo]   User: {$user}");
            error_log("[MySqlPdo]   Database: {$name}");
           
            $this->pdo = new PDO($dsn, $user, $pass, $options);
            $sql = "SET NAMES '$charset' collate '$collate'";
            $this->pdo->prepare($sql)->execute();
            $this->currentHost = $host;
            $this->activeDatabase = $name;
           
            error_log("[MySqlPdo] ✓✓✓ CONNECTION SUCCESS ✓✓✓");
            error_log("[MySqlPdo] Connected to: {$host}:{$port}");
            error_log("[MySqlPdo] Database: {$name}");
           
            return true;
        } catch (PDOException $e) {
            $info = [
                'hostname' => gethostname(),
                'ip' => gethostbyname(gethostname()),
                'server_addr' => $_SERVER['SERVER_ADDR'] ?? 'N/A',
                'server_name' => $_SERVER['SERVER_NAME'] ?? 'N/A',
            ];
           
            $errorDetails = [
                'host' => $host ?? 'unknown',
                'port' => $port ?? 'unknown',
                'database' => $name ?? 'unknown',
                'user' => $user ?? 'unknown',
                'error_code' => $e->getCode(),
                'error_message' => $e->getMessage(),
                'error_info' => $e->errorInfo ?? [],
            ];
           
            $msg = "Delta PDO Open() exception host is {$host} port is {$port} exception message "
                . json_encode($e->errorInfo ?? []) . " info " . json_encode($info) . " db name " . json_encode($name);
           
            error_log("[MySqlPdo] ✗✗✗ CONNECTION FAILED ✗✗✗");
            error_log("[MySqlPdo] Error: {$msg}");
            error_log("[MySqlPdo] DSN: {$dsn}");
            error_log("[MySqlPdo] Error details: " . json_encode($errorDetails, JSON_PRETTY_PRINT));
           
            // Check for specific SSL errors
            if (stripos($e->getMessage(), 'SSL') !== false) {
                error_log("[MySqlPdo] SSL-related error detected!");
                error_log("[MySqlPdo] Troubleshooting steps:");
                error_log("[MySqlPdo]   1. Verify DB_SSL_ENABLED=true in environment config");
                error_log("[MySqlPdo]   2. Check SSL certificate files exist in container");
                error_log("[MySqlPdo]   3. Verify file paths: /var/www/prod/ssl/");
                error_log("[MySqlPdo]   4. Check file permissions (readable by www-data)");
            }
           
            $errHelp = new ErrorHelper();
            $errHelp->processDbException($e, $this, $msg . $dsn);
            // close AFTER gathering the error information as the close resets pertinent info
            $this->close();
            throw new Exception($msg);
        }
    }
 
