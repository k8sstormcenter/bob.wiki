Client side usage:

bobctl <cmd> --flag <flag_value||flag_default>

| cmd      | flag             | flag_value                         | flag_default 
| -------- | -------          |-------                             |------- |
| verify   | --namespace, -n  |kubernetes namespace for application| default|
|          | --nodeagent      |install kubescape nodeagent         | true   |
|          | --nodeagentvalues|use supplied kubescape helm values  |        |
|          | --remove, -rm    |remove everything you did afterwards| false  |
|          | --help, -h       |print help dialogue                 |        |
||--no-bob|none|false|
|||||
|||||
|||||
|||||
|||||



I drafting all of the functionality via Makefile, not cli. This is much faster and I can see where the UX would break.  

`make storage` : some clusters dont have any storageclasses, so thats patched in  
`make kubescape`: reads from ./kubescape/values.yaml and deploys that -> this can be overwritten by a user  
`make wipe`: remove everything that was installed  
`make helm-install --no-bob`: installs app without a bob



## If we package kubescape-nodeagent in dependency chart

need `make dependency-crd` -> we need to implemenet the otpions:
1) new kubecsape
2) modify existin kubescape
3) warn about missing crds , probably misconfig


Options:  
`helmfile` TBC  
`helm of helm` or `umbrella helm` -> Select as Default  

`Flux or Argo` -> implement once helm works