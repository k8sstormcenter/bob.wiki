Welcome to the bobctl wiki!

This is the GO ctl, we want to provide for ppl to transparently use a Bill of Behavior in their D2D workflow.

```
kubectl wait --for=condition=available --timeout=120s deployment/webapp-mywebapp -n webapp
deployment.apps/webapp-mywebapp condition met
Deployment is ready. Running Helm tests...
helm test webapp -n webapp
NAME: webapp
LAST DEPLOYED: Wed Jun 11 17:26:06 2025
NAMESPACE: webapp
STATUS: deployed
REVISION: 2
TEST SUITE:     webapp-mywebapp-test-bob
Last Started:   Wed Jun 11 17:26:07 2025
Last Completed: Wed Jun 11 17:26:22 2025
Phase:          Succeeded
NOTES:
Your webapp-mywebapp application is now deployed.
```

### Diagram of vendor publication of a BoB 

```mermaid
sequenceDiagram
    actor vendor
    participant sc as BoB<br><br>source-controller 
    participant ks as BoB<br><br>Profiler
    participant kube as Server
    participant git as OCI<br><br>registry

    vendor->>sc: 1. provide application
    vendor->>sc: 2. provide test for benign behavior
    ks-->>ks: 3. install profiler
    me-->>kube: 4. deploy application
    me-->>kube: 5. deploy unit test
    ks->>kube: 6. profile application
    ks-->>me: 7. download applicationProfile
    vendor->>sc: 8. extract parametrization
    vendor->>sc: 9. supply parametrized templates
    sc-->>sc: 10. bundle 
    sc->>sc: 11. sign
    sc->>git: 12. push to registry
```

### Diagram of user BoB installation and verification 

```mermaid
sequenceDiagram
    actor me
    participant sc as BoB<br><br>source-controller
    participant git as OCI<br><br>registry
    participant dc as BoB<br><br>deployment-controller
    participant kube as Server


    me->>sc: 1. bobctl "install --values"
    sc->>git: 2. pull BoB artifact
    sc-->>sc: 3. verify signatures
    sc-->>sc: 4. unbundle
    sc->>sc: 5. apply values
    sc-->>me: 6. confirm generated artefacts
    me->>dc: 7. initiate deployment
    dc->>kube: 8. install profiler
    kube->>dc: 9. confirm tracing configuration
    dc->>kube: 10. apply original BoB
    dc-->>dc: 11. wait for BoB test
    kube->>dc: 12. collect test report
    dc->>me: 13. final test report
    me-->>dc: 14. adapt BoB
    dc-->>dc: 15. merge BoB
    dc->>kube: 16. update BoB for production
```
