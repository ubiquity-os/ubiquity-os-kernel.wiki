This is a high level overview of how the bot's kernel is interacting with plugins.

<img width="2058" alt="Bot's kernel example" src="https://github.com/ubiquity/ubiquibot-kernel/assets/119500907/bfc3def4-d005-41f0-86a4-9793de768de0">


The [bot's kernel](https://github.com/ubiquity/ubiquibot-kernel) is a github app that listens on github events. On some github event the kernel runs "plugins" which are basically github actions ([example](https://github.com/ubiquibot/conversation-rewards)). Both [composite](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action) and [js](https://docs.github.com/en/actions/creating-actions/creating-a-javascript-action) actions are supported.

How it works:
1. The [kernel](https://github.com/ubiquity/ubiquibot-kernel) (github app) is listening for github events
2. On new incoming event the kernel calls a workflow dispatch event for some plugin ([API docs](https://docs.github.com/en/rest/actions/workflows?apiVersion=2022-11-28#create-a-workflow-dispatch-event)):
- [Example](https://github.com/ubiquity/ubiquibot-kernel/blob/7bd5ff8c081887dc372c74d62739a3345ed257b4/src/github/utils/workflow-dispatch.ts#L23-L33) call of plugin workflow (the bot's kernel calls the plugin's workflow)
- [Example](https://github.com/rndquu/ubiquibot-hello-world-plugin/blob/9fda7c90d1783c322255c7ff22688e26ee754f6c/.github/workflows/main.yml#L12-L13) plugin workflow which calls composite/js action in the plugin repository (the plugin's workflow calls plugin's github action with business logic)
- [Example](https://github.com/rndquu/ubiquibot-hello-world-plugin/blob/9fda7c90d1783c322255c7ff22688e26ee754f6c/action.yml) of the plugin's github action (i.e. plugin's main business logic)
3. Plugin finishes execution and calls [repository dispatch API](https://docs.github.com/en/rest/repos/repos?apiVersion=2022-11-28#create-a-repository-dispatch-event) on itself (the repo that hosts the plugin) with custom data that should be passed back to the bot's kernel ([example](https://github.com/ubiquibot-whilefoo-testing/plugin-A/blob/51b367af946d99ff29b68ee651aa96fac629e598/.github/workflows/compute.yml#L30-L42)). Don't forget to set [permissions](https://github.com/rndquu/ubiquibot-hello-world-plugin/blob/9fda7c90d1783c322255c7ff22688e26ee754f6c/.github/workflows/main.yml#L7).
4. The `repository_dispatch` event gets sent to the kernel which uses [client payload](https://github.com/rndquu/ubiquibot-hello-world-plugin/blob/9fda7c90d1783c322255c7ff22688e26ee754f6c/.github/workflows/main.yml#L28-L30) (i.e. plugin execution result) to call the next plugin in the chain.



