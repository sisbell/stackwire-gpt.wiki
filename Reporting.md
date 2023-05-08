# Project File
To generate an HTML report, add the _ReportingGptPlugin_ as the last block. Under the blockIds
add any previous block id that you want to add to the generated report.

```yaml
---
projectName: experiment-reporting
projectVersion: '1.7'
apiKeyFile: "../../api_key"
blocks:
  - blockId: chain-1
    pluginName: ExperimentGptPlugin
    blockRuns: 1
    configuration:
      requestParams:
        model: gpt-3.5-turbo
        temperature: 1.2
        top_p: 1
        max_tokens: 500
    executions:
      - id: exp-1
        chainRuns: 2
        promptChain:
          - structured-story.prompt
          - character-action.prompt
        excludesMessageHistory:
          - character-action.prompt
        fixJson: true
        responseFormat: json
        properties:
          rank: Commander in Starfleet
          show: Star Trek
          mainCharacterName: ''
          story: ''
          characterAction: ''
    # Generate HTML Report
  - blockId: report-1
    pluginName: ReportingGptPlugin
    executions:
      - id: report-execution
        blockIds:
          - chain-1
```
# Sample Report
The report will display the entire chat for the configured block executions.

<img width="1527" alt="report" src="https://user-images.githubusercontent.com/64116/236595603-aa37df83-0bd5-4997-b67a-e4357b912b6e.png">
