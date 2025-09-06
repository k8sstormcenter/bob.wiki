# Proposal SBoB aaS
<img width="562" height="405" alt="image" src="https://github.com/user-attachments/assets/4fe0ff77-10fb-43db-96b3-db15edd42cc8" />

Build up infrastructure that allows a large matrix test.

OpenSource projects can submit an issue, listing which tests they have (both negative and positive), and we can run the tracers across all the matrix, then generalize the results, superset them into a SBoB . And retest that both anomaly-detection as well as (future) enforcement, actually work (or which parts of the matrix, they dont work)

# Draft: Client side usage:


# Current Roadmap
<img width="1539" height="862" alt="Screenshot 2025-09-06 at 11 33 42" src="https://github.com/user-attachments/assets/19383a09-daaa-4d89-84a9-0b6760f1c2ba" />

bobctl <cmd> --flag <flag_value||flag_default>

| cmd      | flag             | flag_value                         | flag_default 
| -------- | -------          |-------                             |------- |
| verify   | --namespace, -n  |kubernetes namespace for application| default|
|          | --agent          |which agent (kubescape, neuvector, apparmour, seccomp)         | kubescape   |
|          | --agentvalues|use supplied kubescape helm values  |        |
|          | --remove, -rm    |remove everything you did afterwards| false  |
|          | --help, -h       |print help dialogue                 |        |
|||||
|configure||||
|||||
|alert ||||
|||||
|enforce||||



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