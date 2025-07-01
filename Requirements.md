Client side usage:

bobctl <cmd> --flag <flag_value||flag_default>

| cmd      | flag             | flag_value                         | flag_default 
| -------- | -------          |-------                             |------- |
| verify   | --namespace, -n  |kubernetes namespace for application| default|
|          | --nodeagent      |install kubescape nodeagent         | true   |
|          | --nodeagentvalues|use supplied kubescape helm values  |        |
|          | --remove, -rm    |remove everything you did afterwards| false  |
|          | --help, -h       |print help dialogue                 |        |
|||||
|||||
|||||
|||||
|||||
|||||
